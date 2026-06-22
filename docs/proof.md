# Proof It Works

This file maps the assignment proof requirements to command output and captured
screenshots from the running cluster.

## Proof checklist

| Required proof | Evidence |
| --- | --- |
| All nodes ready | [`kubectl get nodes`](#1-all-nodes-ready) |
| Pods running across nodes | [`kubectl get pods -n demo -o wide`](#2-pods-running-across-nodes) |
| App reachable externally | NodePort `30081` proof below |
| Network policies enforced | L3/L4 and L7 policy proof below |
| Cilium and cluster health | `cilium status` screenshot and connectivity note |
| Operations/debugging approach | [operations runbook](operations.md) |

## 1. All nodes Ready

```text
$ kubectl get nodes
NAME       STATUS   ROLES           AGE    VERSION
cp-1       Ready    control-plane   150m   v1.31.14
cp-2       Ready    control-plane   148m   v1.31.14
cp-3       Ready    control-plane   144m   v1.31.14
worker-1   Ready    worker          144m   v1.31.14
worker-2   Ready    worker          144m   v1.31.14
```

The cluster runs Kubernetes `v1.31.14` across all 5 hosts.

Pre-CNI state for comparison, showing all 5 nodes joined but `NotReady` until
Cilium was installed. This is expected kubeadm behavior before a CNI provides pod
networking:

![nodes NotReady pre-CNI](../screenshots/Screenshot%20from%202026-06-22%2018-22-02.png)

## 2. Pods running across nodes

```text
$ kubectl get pods -n demo -o wide
NAME                           READY   STATUS    RESTARTS   AGE   IP             NODE
client-allowed                 1/1     Running   0          72m   10.244.4.146   worker-1
client-blocked                 1/1     Running   0          72m   10.244.4.62    worker-1
nginx-975b5d67d-mrt2v          1/1     Running   0          27m   10.244.3.61    worker-2
nginx-975b5d67d-psm6d          1/1     Running   0          27m   10.244.4.147   worker-1
nginx-public-65678885c-g5fjd   1/1     Running   0          10m   10.244.4.7     worker-1
nginx-public-65678885c-pr8vs   1/1     Running   0          7m    10.244.3.11    worker-2
```

Both nginx Deployments have two replicas spread one per worker. This is enforced
by hard pod anti-affinity in `k8s/01-nginx.yaml` and
`k8s/05-nginx-nodeport-demo.yaml`.

## 3. App reachable externally, no cloud load balancer

The `nginx-public` Service is exposed through NodePort `30081`. It can be reached
through any node public IP:

```text
$ curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://95.217.203.113:30081/
HTTP 200
```

Equivalent checks can be run against the other node IPs:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://37.27.56.19:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://65.108.227.23:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://65.108.227.22:30081/
curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://65.108.227.112:30081/
```

Traffic enters through the node's host network, is handled by Cilium's eBPF
kube-proxy replacement, and is DNAT'd to an `nginx-public` backend pod. If the pod
is on another node, the packet crosses the VXLAN/WireGuard datapath. There is no
managed load balancer and no cloud load balancer involved.

The separate `nginx-public` Service is used only to keep the external-access demo
easy to repeat. The policy-protected nginx Service on NodePort `30080` is used
for the network-policy demo; once those policies are active, outside traffic does
not match the allowed pod selector and may be blocked depending on the active
policy set.

## 4. Network policies enforced

Policy 1 is a standard Kubernetes L3/L4 `NetworkPolicy`. It default-denies ingress
to `app=nginx` and allows only pods labeled `role=client` on TCP port 80.

Before/after proof: `client-allowed` still reaches nginx, while `client-blocked`
starts timing out after the policy is applied.

![L3/L4 policy before/after](../screenshots/Screenshot%20from%202026-06-22%2019-36-53.png)

Policy 2 is a Cilium L7 `CiliumNetworkPolicy`. It permits the already-authorized
client to call only `GET /`. A `POST /` is rejected with HTTP `405` by Cilium's
Envoy-based L7 proxy before the request reaches nginx.

![L7 policy GET vs POST](../screenshots/Screenshot%20from%202026-06-22%2019-39-00.png)

Re-verified live with both policies applied:

```text
$ kubectl exec -n demo client-blocked -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 nginx
000
command terminated with exit code 28

$ kubectl exec -n demo client-allowed -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 nginx
200

$ kubectl exec -n demo client-allowed -- curl -s -o /dev/null -w '%{http_code}\n' --max-time 3 -X POST nginx
405
```

Interpretation:

- `000` plus curl exit code `28` means the untrusted client timed out, proving the
  L3/L4 policy is denying it.
- `200` from `client-allowed` proves the allowed pod selector works.
- `405` on `POST /` proves the Cilium L7 rule is active.

## 5. Cilium and connectivity health

Cluster-wide Cilium status was healthy: all Cilium components were available, all
5 nodes were seen by Cilium, and Cilium-managed DaemonSets/Deployments were at
their desired counts.

![cilium status healthy](../screenshots/Screenshot%20from%202026-06-22%2019-58-01.png)

`cilium connectivity test` was run as the functional connectivity check for
pod-to-pod and service traffic. The observed result was `64/65` because the
`check-log-errors` meta-test found an older log line from a planned `cp-1`
reboot. All actual connectivity tests passed.

The log line matched the known limitation of using `cp-1` as the static API
endpoint: during the reboot, Cilium agents that target `95.217.203.113:6443`
briefly logged an API server i/o timeout. The other control-plane nodes and etcd
quorum remained healthy, and there was no functional traffic failure in the
connectivity suite.

## 6. Operations evidence

The operational procedures required by the assignment are documented in
[operations.md](operations.md):

- Add a node by adding it to Ansible inventory and rerunning the existing
  playbooks with the new Ansible hostname.
- Handle worker or control-plane node failure, including expected impact and
  recovery checks.
- Verify cluster and Cilium health with `kubectl`, `cilium status`,
  `cilium connectivity test`, and node-level Linux load checks.
- Debug network issues using pod curl tests, Services/Endpoints, Cilium endpoints,
  Hubble flow logs, and UFW status.
