A **controller** is a loop that watches objects in the API server and keeps changing the real world until it matches what the objects ask for (desired state vs actual state). Here are the ones that have come up in chapters 4–7, grouped by where they run.

**1. `kube-controller-manager` (control plane, run by AWS)**

| Controller | Watches | Does | Where you saw it |
| --- | --- | --- | --- |
| **Deployment controller** | Deployments | Creates or updates ReplicaSets, and runs rolling updates | Ch4 `simple-deployment`, `set image`, `rollout status` |
| **ReplicaSet controller** | ReplicaSets | Creates or deletes Pods to match `replicas` | Ch4 `scale --replicas=3` |
| **DaemonSet controller** | DaemonSets, Nodes | Creates one Pod per node | Ch7 `aws-node`, `kube-proxy` |
| **EndpointSlice controller** | Services, Pods | Lists the **ready** pod IPs for each Service | Ch4 `Endpoints:`; Ch7 kube-proxy and CoreDNS |
| **Node lifecycle controller** | Nodes (heartbeats, leases) | Marks nodes NotReady, adds taints, evicts pods | Ch7 the node is NotReady until the CNI is ready |
| **CSR signing controller** | Approved `CertificateSigningRequest`s | Signs the certificate with the cluster CA | Ch6 `myuser` CSR, `kube-apiserver-client` signer |

**2. `cloud-controller-manager` (control plane, AWS cloud provider)**

| Controller | Does | Where you saw it |
| --- | --- | --- |
| **Service controller** | `type: LoadBalancer` → creates the NLB, target group and health check, and keeps them in sync | Ch4 `EnsuringLoadBalancer` events |
| **Cloud node controller** | Fills in each Node's AWS details: `providerID`, addresses such as `InternalIP`, zone labels | Ch7 node IP = primary ENI's primary IP; `topology.kubernetes.io/zone` for `ENIConfig` |

**3. Add-on controllers (run as pods you install, or as EKS add-ons)**

| Controller | Watches | Does | Where you saw it |
| --- | --- | --- | --- |
| **ingress-nginx controller** | Ingress, Services, EndpointSlices | Writes NGINX config and routes requests to pod IPs | Ch4 Option B |
| **AWS Load Balancer Controller** | Ingress (`alb`), Services | Creates ALBs and NLBs, including IP mode | Ch4 Option A |
| **VPC CNI network policy controller** (runs in the EKS control plane) | NetworkPolicies | Turns them into `PolicyEndpoints` objects | Ch7 (`aws-eks-nodeagent` then enforces them) |

**4. Not controllers, but they work the same way (watch, then act on the node)**

| Component | Watches | Acts on |
| --- | --- | --- |
| **kubelet** | Pods assigned to its node | Runs them through CRI |
| **kube-proxy** | Services, EndpointSlices | Writes iptables rules |
| **CoreDNS** | Services, EndpointSlices | Serves DNS records |
| **`ipamd`** | `ENIConfig`, its node | Manages ENIs and IPs |
| **`aws-eks-nodeagent`** | `PolicyEndpoints` | Writes eBPF rules on `eniXXXX` |
| **kube-scheduler** | Unscheduled Pods | Sets `spec.nodeName`. It's a scheduler, not a controller, but it's the same watch-and-act pattern |

Together, the full chain for one Deployment looks like this:

```
Deployment ctrl → ReplicaSet ctrl → Pods → scheduler → kubelet (+ CNI) → EndpointSlice ctrl
→ kube-proxy / CoreDNS / ingress-nginx / service controller react
```

**References**

- [Kubernetes docs: controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Kubernetes docs: cloud-controller-manager](https://kubernetes.io/docs/concepts/architecture/cloud-controller/)
- [EKS docs: VPC CNI network policies](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html)
