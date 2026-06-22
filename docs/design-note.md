# Design Note: Bare-Metal Kubernetes Cluster with Cilium

## Architecture and tooling choices

This cluster runs on 5 Ubuntu 24.04 dedicated hosts:

| Node | Public IP | Role |
| --- | --- | --- |
| `cp-1` | `95.217.203.113` | control-plane, static API endpoint |
| `cp-2` | `37.27.56.19` | control-plane |
| `cp-3` | `65.108.227.23` | control-plane |
| `worker-1` | `65.108.227.22` | worker |
| `worker-2` | `65.108.227.112` | worker |

The topology is 3 control-plane nodes plus 2 workers. Three control-plane nodes
give etcd quorum and tolerate one control-plane node failure. The default kubeadm
`NoSchedule` taint remains on control-plane nodes so system components and
application workloads stay separated.

I chose **kubeadm + Ansible** because it keeps the bootstrap process transparent
and reproducible. kubeadm provides the standard Kubernetes lifecycle commands,
while Ansible captures the exact host preparation, cluster initialization, join,
CNI installation, and app deployment steps. This is easier to explain and audit
than a larger distribution abstraction, while still avoiding manual click-by-click
setup.

Cilium is installed with **Helm** rather than ad hoc CLI flags so the full CNI
configuration lives in version control at `cilium/values.yaml`. The important
settings are:

- `kubeProxyReplacement: true`: Cilium replaces kube-proxy with eBPF service
  handling.
- `routingMode: tunnel` and `tunnelProtocol: vxlan`: pod traffic works across
  the provider-routed host network without requiring native pod CIDR routing.
- `ipam.mode: kubernetes`: Cilium uses the per-node pod CIDRs allocated by
  kubeadm instead of running a separate IPAM source.
- `encryption.enabled: true` and `type: wireguard`: pod traffic between nodes is
  encrypted because it crosses public routed links.
- Hubble relay and UI are enabled for observability and network debugging.

There is also a host firewall layer. `ansible/playbooks/00-firewall.yml` enables
UFW, opens SSH and the Kubernetes NodePort range, and restricts cluster-internal
ports such as the API server, etcd, kubelet, Cilium VXLAN, Cilium health, Hubble,
and WireGuard to the other node IPs. This matters because these are public
dedicated hosts, not VMs protected by a cloud VPC firewall.

## Networking and external access

Each host has a public `/32` address and a provider-routed gateway. There is no
shared private subnet and no shared L2 broadcast domain. That network shape rules
out designs that depend on ARP or a floating L2 VIP, including kube-vip ARP mode,
keepalived/VRRP, MetalLB L2 mode, and Cilium L2 announcements. Native routing
would also require provider routing or BGP support for pod CIDRs, which cannot be
assumed for this assignment.

The chosen datapath is therefore Cilium VXLAN tunneling with WireGuard
encryption. A pod-to-pod packet can originate on one worker, be encapsulated by
Cilium, cross the public routed network between nodes, then be decapsulated on
the destination node. Kubernetes Services are handled by Cilium's eBPF
kube-proxy replacement rather than iptables rules from kube-proxy.

External access uses **NodePort**, not a cloud load balancer. The public demo
Service `nginx-public` listens on port `30081` on every node. A client can reach:

```text
client -> any-node-public-ip:30081 -> Cilium eBPF service handling
       -> nginx-public backend pod -> response over the Cilium datapath
```

The backend pod may be on the same node or a different worker. If it is remote,
Cilium forwards the packet through the same VXLAN/WireGuard datapath used for
pod-to-pod traffic. This keeps the external exposure simple and compatible with
the real host network: no managed load balancer, no provider VIP, and no L2
assumption.

## Application and policy model

The demo application is nginx. The policy-protected Deployment has two replicas
with hard pod anti-affinity on `kubernetes.io/hostname`, ensuring one replica per
worker. Its rollout strategy uses `maxSurge: 0` and `maxUnavailable: 1` so a
rollout does not deadlock while trying to schedule a third pod that anti-affinity
forbids.

There are two network policies:

1. `k8s/03-netpol-l3-l4.yaml`: a standard Kubernetes `NetworkPolicy` that allows
   ingress to `app=nginx` only from pods labeled `role=client` on TCP port 80.
2. `k8s/04-ciliumnetpol-l7.yaml`: a Cilium `CiliumNetworkPolicy` that allows the
   permitted client to issue only `GET /`; other HTTP methods are rejected by
   Cilium's L7 proxy before they reach nginx.

A separate `nginx-public` Deployment and NodePort Service exist only to keep the
external-access demo repeatable. The main `nginx` Deployment is used for the
network-policy demo. Keeping these separate makes the evidence easier to explain:
one Service proves NodePort exposure, while the other proves L3/L4 and L7 policy
enforcement. If the protected Service also needed public access, a deliberate
external allow rule could be added.

## Tradeoffs and limitations

- **Static control-plane endpoint:** `95.217.203.113:6443` is the kubeadm
  control-plane endpoint. It is simple and works with the routed public network,
  but it is not an HA VIP. If `cp-1` is unavailable, new joins and Cilium agents
  configured to contact that endpoint can be affected until it recovers. A future
  improvement would be a local HAProxy or nginx stream proxy on every node,
  health-checking all three API servers without needing L2.
- **No L2-dependent load balancing:** kube-vip ARP, MetalLB L2, Cilium L2
  announcements, and VRRP were intentionally not used because the hosts do not
  share L2.
- **No persistent storage:** the assignment does not require stateful workloads,
  and the demo app is stateless.
- **Worker capacity is two nodes:** anti-affinity gives clean spread, but losing a
  worker leaves one app replica until the worker returns or another worker is
  added.
- **Host-resident BPF state:** Cilium eBPF maps are pinned on the host under
  `/sys/fs/bpf`; a Helm uninstall does not clear all host datapath state. During
  testing, a reboot was the cleanest way to clear stale state after reinstalling.

The result is intentionally simple: a reproducible kubeadm cluster, Cilium as the
single datapath, encrypted cross-node pod networking, clear network policy
evidence, and NodePort external access that fits the actual bare-metal network.
