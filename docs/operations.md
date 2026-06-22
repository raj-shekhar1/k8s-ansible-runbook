# Operations Runbook

This runbook covers the operational scenarios requested in the assignment:
adding a node, handling node failure, checking health/load, and debugging
networking issues.

Run Kubernetes commands from `cp-1` unless noted otherwise:

```bash
ssh root@95.217.203.113
export KUBECONFIG=/root/.kube/config
```

## Add a new node

The cluster is bootstrapped by Ansible and kubeadm, so adding a node is handled
by the existing playbooks. The input is the Ansible hostname from
`ansible/inventory.ini`, for example `worker-3` or `cp-4`.

1. Add the new host to `ansible/inventory.ini`.
   - Add it under `[workers]` for a worker.
   - Add it under `[control_plane]` for an additional control-plane node.
2. Run the firewall play for the cluster. This updates peer allow-rules on the
   existing nodes as well as the new node.

```bash
cd ansible
ansible-playbook playbooks/00-firewall.yml
```

3. Run prerequisites only on the new node.

```bash
ansible-playbook playbooks/01-prereqs.yml --limit <new-ansible-hostname>
```

4. Run the kubeadm play with `cp-1` and the new node in the limit. `cp-1`
   generates a fresh join command; the same play then joins the limited worker or
   control-plane host with the correct `--node-name`.

```bash
ansible-playbook playbooks/02-kubeadm-init.yml --limit "cp-1,<new-ansible-hostname>"
```

5. Verify the node joins and Cilium creates an agent pod for it.

```bash
kubectl get nodes -o wide
kubectl -n kube-system get pods -o wide | grep cilium
cilium status
```

Expected result: the new node becomes `Ready`, has a Cilium agent, and appears in
Cilium status.

## Handle node failure

### Worker failure

Expected behavior:

- The failed worker eventually becomes `NotReady`.
- Pods on that worker become unavailable and are removed from Service endpoints.
- Services continue routing only to healthy endpoints. Cilium follows the
  Kubernetes endpoint changes and updates its eBPF service maps, so failed
  backends stop receiving traffic.
- In a larger worker pool, replacement pods would be scheduled on other healthy
  workers. In this demo there are only 2 workers and the nginx Deployments use
  hard anti-affinity, so Kubernetes cannot place both nginx replicas on the one
  remaining worker. Capacity is reduced until the failed worker returns or a new
  worker is added.
- NodePort remains available through healthy nodes for backends that still exist.

Checks:

```bash
kubectl get nodes -o wide
kubectl get pods -n demo -o wide
kubectl describe node <failed-worker>
cilium status
```

Recovery:

1. Restore host/network/power access.
2. Ensure containerd and kubelet are running.

```bash
systemctl status containerd kubelet
systemctl restart containerd kubelet
```

3. Confirm the node becomes healthy again.

```bash
kubectl get nodes -o wide
kubectl get pods -n demo -o wide
cilium status
```

If the host is permanently lost, remove the old Kubernetes node object after
confirming it will not return, replace the machine, add the replacement to
`ansible/inventory.ini`, and run the add-node process above.

### Control-plane failure

Expected behavior:

- With 3 control-plane nodes, the cluster can tolerate the loss of a single
  control-plane node without losing etcd quorum.
- Losing `cp-2` or `cp-3` should not remove management access through the static
  endpoint on `cp-1`.
- Losing `cp-1` is more impactful because `95.217.203.113:6443` is the configured
  control-plane endpoint. Existing workloads continue, but new joins and clients
  targeting that endpoint are affected until `cp-1` returns.

Checks:

```bash
kubectl get nodes -o wide
kubectl -n kube-system get pods -o wide
kubectl get --raw='/readyz?verbose'
cilium status
```

Recovery:

1. Restore the failed host.
2. Check kubelet, containerd, and static control-plane pods.

```bash
systemctl status containerd kubelet
crictl ps | grep kube
```

3. Confirm the API server, scheduler, controller-manager, and etcd members are
   healthy.

```bash
kubectl -n kube-system get pods -o wide
kubectl get nodes
```

If the control-plane host is permanently lost, replace it and rejoin it with the
same Ansible add-node flow. If an etcd member is gone permanently, remove the old
member from etcd before relying on the replacement as a healthy voting member.

Future improvement: run a local HAProxy or nginx stream proxy on every node and
point kubelet/Cilium at `localhost:6443`, with the proxy health-checking all
three API servers. That would improve API endpoint availability without requiring
L2 or a provider VIP.

## Verify cluster and Cilium health

Basic cluster state:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc -A
kubectl get events -A --sort-by=.lastTimestamp
```

Cilium state:

```bash
cilium status
cilium connectivity test
kubectl -n kube-system get pods -l k8s-app=cilium -o wide
kubectl -n kube-system logs -l k8s-app=cilium --tail=100
```

Load checks use node-level Linux commands because metrics-server is not installed
in this cluster:

```bash
uptime
free -h
df -h
systemctl status kubelet containerd
```

## Debug networking issues

Start with the failing path and move layer by layer.

### Pod-to-pod or policy issue

```bash
kubectl get pods -n demo -o wide --show-labels
kubectl get netpol -n demo
kubectl get ciliumnetworkpolicy -n demo
kubectl describe netpol -n demo nginx-allow-from-client
kubectl describe ciliumnetworkpolicy -n demo nginx-allow-http-get-root
```

Run controlled curl tests:

```bash
kubectl exec -n demo client-allowed -- curl -v --max-time 3 nginx
kubectl exec -n demo client-blocked -- curl -v --max-time 3 nginx
kubectl exec -n demo client-allowed -- curl -v --max-time 3 -X POST nginx
```

Check Cilium endpoint identity and policy state:

```bash
kubectl -n kube-system exec ds/cilium -- cilium endpoint list
kubectl -n kube-system exec ds/cilium -- cilium policy get
```

Use Hubble for flow-level evidence:

```bash
hubble observe --namespace demo
hubble observe --namespace demo --verdict DROPPED
```

### Service or NodePort issue

Check Service, Endpoints, and backend pods:

```bash
kubectl get svc -n demo -o wide
kubectl get endpoints -n demo
kubectl get pods -n demo -o wide
```

Test from outside through each node:

```bash
curl -v --max-time 5 http://95.217.203.113:30081/
curl -v --max-time 5 http://37.27.56.19:30081/
curl -v --max-time 5 http://65.108.227.23:30081/
curl -v --max-time 5 http://65.108.227.22:30081/
curl -v --max-time 5 http://65.108.227.112:30081/
```

Confirm Cilium service handling:

```bash
kubectl -n kube-system exec ds/cilium -- cilium service list
cilium status
```

### Host firewall or tunnel issue

Check UFW rules on the affected host:

```bash
ufw status verbose
```

Ports expected between cluster nodes include:

- TCP `6443` for Kubernetes API.
- TCP `2379:2380` for etcd.
- TCP `10250` for kubelet.
- UDP `8472` for Cilium VXLAN.
- UDP `51871` for Cilium WireGuard.
- TCP `4240`, `4244`, and `4245` for Cilium health and Hubble.
- TCP `30000:32767` for NodePort exposure.

Check Cilium and kubelet logs:

```bash
journalctl -u kubelet -n 200 --no-pager
kubectl -n kube-system logs -l k8s-app=cilium --tail=200
```

Expected debugging outcome: identify whether the failure is caused by labels or
policy selection, missing Service endpoints, Cilium datapath health, host
firewall rules, or the known static API endpoint limitation.
