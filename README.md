# Bare-Metal Kubernetes Cluster with Cilium

Production-minded Kubernetes on 5 bare-metal Ubuntu 24.04 hosts, built with
kubeadm and Ansible, using Cilium as the CNI. The cluster uses no managed
Kubernetes service and no cloud load balancer.

Main deliverables:

- [Design note](docs/design-note.md): architecture, tooling choices, traffic flow, tradeoffs.
- [Proof it works](docs/proof.md): command output, screenshots, policy evidence.
- [Operations runbook](docs/operations.md): add-node, failure recovery, health checks, network debugging.

## Assignment checklist

| Requirement | Where it is addressed |
| --- | --- |
| Multi-node Kubernetes cluster across 5 hosts | `ansible/playbooks/02-kubeadm-init.yml`, [proof](docs/proof.md#1-all-nodes-ready) |
| Reproducible setup | Ansible playbooks in `ansible/`, setup steps below |
| Cilium installed and configured | `cilium/values.yaml`, [design note](docs/design-note.md#architecture-and-tooling-choices) |
| Pod-to-pod and service connectivity | [proof](docs/proof.md#2-pods-running-across-nodes), [connectivity note](docs/proof.md#5-cilium-and-connectivity-health) |
| At least 2 network policies | `k8s/03-netpol-l3-l4.yaml`, `k8s/04-ciliumnetpol-l7.yaml`, [policy proof](docs/proof.md#4-network-policies-enforced) |
| Simple app deployed | `k8s/01-nginx.yaml`, `k8s/05-nginx-nodeport-demo.yaml` |
| External exposure without cloud LB | NodePort `30081`, [external proof](docs/proof.md#3-app-reachable-externally-no-cloud-load-balancer) |
| Operations: add node, failure, health/load, debug networking | [operations runbook](docs/operations.md) |
| Design note and proof artifacts | `docs/design-note.md`, `docs/proof.md`, `screenshots/` |

## Architecture overview

The hosts are dedicated public servers. Each node has a public `/32` address and a
provider-routed gateway; there is no shared private subnet or L2 broadcast domain.
Cilium therefore runs in VXLAN tunnel mode with WireGuard encryption for inter-node
pod traffic.

```mermaid
flowchart TB
    user["External client"] --> nodeport["Any node public IP<br/>NodePort 30081"]

    subgraph hosts["Bare-metal Ubuntu 24.04 hosts"]
      cp1["cp-1<br/>95.217.203.113<br/>control-plane<br/>API endpoint"]
      cp2["cp-2<br/>37.27.56.19<br/>control-plane"]
      cp3["cp-3<br/>65.108.227.23<br/>control-plane"]
      etcd1[("etcd")]
      etcd2[("etcd")]
      etcd3[("etcd")]
      w1["worker-1<br/>65.108.227.22<br/>nginx pods"]
      w2["worker-2<br/>65.108.227.112<br/>nginx pods"]
    end

    cp1 --- etcd1
    cp2 --- etcd2
    cp3 --- etcd3

    nodeport --> ebpf["Cilium eBPF<br/>kube-proxy replacement"]
    ebpf --> svc["Kubernetes Service<br/>nginx-public:80"]
    svc --> w1
    svc --> w2

    w1 <-. "VXLAN + WireGuard" .-> w2
    cp1 <-. "Cilium datapath" .-> w1
    cp2 <-. "Cilium datapath" .-> w2

    classDef client fill:#f8fafc,stroke:#64748b,stroke-width:1px,color:#0f172a;
    classDef control fill:#eff6ff,stroke:#2563eb,stroke-width:1px,color:#172554;
    classDef worker fill:#ecfdf5,stroke:#16a34a,stroke-width:1px,color:#052e16;
    classDef data fill:#fff7ed,stroke:#f97316,stroke-width:1px,color:#431407;
    classDef network fill:#f5f3ff,stroke:#7c3aed,stroke-width:1px,color:#2e1065;

    class user,nodeport client;
    class cp1,cp2,cp3 control;
    class w1,w2 worker;
    class etcd1,etcd2,etcd3,svc data;
    class ebpf network;
```

Key points:

- **Topology:** 3 control-plane nodes and 2 workers. The control-plane nodes keep
  the default kubeadm `NoSchedule` taint; workloads run on the workers.
- **Control-plane endpoint:** `95.217.203.113:6443` (`cp-1`). This is a documented
  limitation: it is not a floating VIP because the hosts do not share L2.
- **Bootstrap:** kubeadm wrapped by Ansible for repeatable host preparation,
  cluster creation, Cilium install, and app deployment.
- **CNI:** Cilium 1.16.5 installed by Helm with full eBPF kube-proxy replacement,
  VXLAN tunneling, Kubernetes IPAM, WireGuard encryption, and Hubble enabled.
- **External access:** `nginx-public` is exposed with a NodePort on `30081`.
  Traffic can enter through any node public IP and is load-balanced by Cilium's
  eBPF service handling to a backend pod.
- **Network policy:** one standard Kubernetes L3/L4 `NetworkPolicy` plus one
  Cilium L7 HTTP policy.

## Repository layout

```text
ansible/               Ansible inventory, variables, and playbooks
cilium/values.yaml     Cilium Helm values
k8s/                   Demo app, clients, Services, and policies
docs/                  Design note, proof, and operations runbook
screenshots/           Evidence captured from the running cluster
```

## Setup

Run the playbooks from the `ansible/` directory against
`ansible/inventory.ini`.

```bash
cd ansible

ansible-playbook playbooks/00-firewall.yml
ansible-playbook playbooks/01-prereqs.yml
ansible-playbook playbooks/02-kubeadm-init.yml
ansible-playbook playbooks/03a-remove-kube-proxy.yml
ansible-playbook playbooks/03-cilium-install.yml
ansible-playbook playbooks/03b-cilium-cli.yml
ansible-playbook playbooks/04-deploy-app.yml
```

What each stage does:

- `00-firewall.yml`: enables UFW, opens SSH and NodePort range, restricts cluster
  ports to the other node IPs.
- `01-prereqs.yml`: disables swap, configures kernel modules/sysctls, installs
  containerd and Kubernetes packages, and holds Kubernetes package versions.
- `02-kubeadm-init.yml`: initializes `cp-1`, joins `cp-2` and `cp-3` as
  control-plane nodes, and joins `worker-1` and `worker-2`.
- `03a-remove-kube-proxy.yml`: removes kube-proxy before Cilium takes over
  service handling in eBPF mode.
- `03-cilium-install.yml`: installs Cilium 1.16.5 using Helm values from
  `cilium/values.yaml`.
- `03b-cilium-cli.yml`: installs the Cilium and Hubble CLIs on `cp-1`.
- `04-deploy-app.yml`: applies the demo namespace, nginx workloads, client pods,
  and the public NodePort demo Service.

Network policies are intentionally applied after the basic app proof so the
before/after behavior is easy to demonstrate:

```bash
ssh root@95.217.203.113
export KUBECONFIG=/root/.kube/config

kubectl apply -f /root/k8s/03-netpol-l3-l4.yaml
kubectl apply -f /root/k8s/04-ciliumnetpol-l7.yaml
```

## Validation

Run these from `cp-1` with `KUBECONFIG=/root/.kube/config`.

```bash
kubectl get nodes
kubectl get pods -n demo -o wide
kubectl get svc -n demo
cilium status
cilium connectivity test
```

External app access, using any node public IP:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://95.217.203.113:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://37.27.56.19:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://65.108.227.23:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://65.108.227.22:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://65.108.227.112:30081/
```

Network policy checks:

```bash
kubectl exec -n demo client-blocked -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 nginx
kubectl exec -n demo client-allowed -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 nginx
kubectl exec -n demo client-allowed -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 -X POST nginx
```

Expected results:

- `client-blocked` times out with curl exit code `28`.
- `client-allowed` receives `200` for `GET /`.
- `client-allowed` receives `405` for `POST /`, enforced by Cilium L7 policy.

Full command output and screenshots are in [docs/proof.md](docs/proof.md).

## Operations

Operational procedures are documented in [docs/operations.md](docs/operations.md):

- Add a new worker or control-plane node.
- Handle worker and control-plane node failure.
- Verify cluster, Cilium, and workload health.
- Debug network policy, service, Cilium, and host firewall issues.

## Assumptions and limitations

- The assignment hosts are already provisioned and reachable over SSH as root.
- There is no shared L2/private network between hosts; each host uses a public
  `/32` route. This drives the choice of VXLAN, WireGuard, and NodePort.
- The API endpoint is a static IP on `cp-1`, not an HA VIP.
- Persistent storage is out of scope for this stateless demo application.
- The app is replicated across two workers; losing a worker reduces app capacity
  until the worker returns or another worker is added.
