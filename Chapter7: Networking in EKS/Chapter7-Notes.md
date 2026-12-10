# Understanding networking in Kubernetes

Any K8s network implementation must be built to support the **Container Network Interface (CNI)** specification. The CNI specification consists of guides and libraries for writing plugins to configure network interfaces in containers. There are many types and providers of CNI plugins, but they all allow Pods to connect to an external network and/or the allocation of Pod IP addresses.

Most CNI implementations follow below network implementation pattern.


# Network implementation in Kubernetes

Containers in a Pod share a **network namespace**, which means they share the same IP address, network port space, and Ethernet inferface. The following diagram illustrates Pod-to-Pod connectivity within a code and across nodes in the same cluster.

![](images/Screenshot-2026-12-05-at-5.41.43-PM.png)

*   Each Pod has a corresponding interface (veth) in the root network namespace of the host, as well as its own interface in its network namespace. This is known as a veth pair, which acts as a virtual network cable between the Pod network namespace and the host networking, which has the actual Ethernet interface. **Pods that want to talk to each other use the cluster DNS to resolve a service name to an IP address[^1], and the ARP protocol to map the IP address to a Pod Ethernet address**.
*   If the Pod is on another node, the cluster DNS resolves the IP address. In cases where the ARP request fails, the packet is routed out of the host to the network where it hoefully finds a route to the target IP address.

?How this exactly happens?

> [^1]: Using the cluster DNS to resolve a service name to an IP address
> 
> ```
> app calls "orders" → CoreDNS → ClusterIP → kube-proxy rules → one healthy pod IP
> ```
> 
> 1.  Client pod calls "orders" (DNS lookup happens).
> 2.  DNS gives the client the ClusterIP.
> 3.  The client sends traffic to the ClusterIP.
> 4.  kube-proxy rules on the node swap the ClusterIP for one real pod IP.
> 5.  The traffic reaches that pod.


The CNI ingregrates with kubelet, which is the primary K8s agent that runs on all worker nodes. When a new Pod is created, it doesn't have a network interface. The kubelet will send an ADD command to the CNI, which is then responsible for the following:

1.  Inserting a network interface into the container network namespace (`eth0`)
2.  Making any necessary changes on the host such as creating the `veth` interface and attaching it to the `Birdge0` and the `eth0` interfaces
3.  Assigning an IP address to the interface and setting up the relevant routes

Kubernetes adds further abstraction on top of the basic Pod networking. A Kubernetes cluster allows multiple replicas of the same Pod to be deployed across multiple hosts and allows ingress traffic to be routed to any one of those hosts. There are different types of service; we will focus on a NodePort service for this example. When a service is created, it will select (typically) Pods based on a label. It creates a new DNS name, virtual IP, assigns a dynamic port on each node, and keeps a map of which nodes are hosting which Pods with the label defined in the service specifcation. This is shown in the following diagram:

![](images/Screenshot-2026-12-06-at-6.00.30-PM.png)

As traffic arrives at the service (using the service DNS name or host:dynamic port combination), iptables or IP Virtual Server (IPVS) are used to rewrite the request service address to a relevant Pod address (under the control of kube-proxy)[^2] and then the basic Pod networking rules are applied as described previously. In the case of service 1, traffic can be sent to each node and the destination will be rewritten to the Pod running on that node. In the case of service 2, traffic arriving at node 3 has no local Pod, so traffic will be sent to either node 1 or node 2.

By default, traffic will be source NAT’d from node 3, so traffic always flows in and out of node 3 irrespective of where the Pods are located. The Kubernetes network proxy (kube-proxy) runs on each node and is responsible for managing services and the requests (including SNAT) and load balancing for the Pods.[^2]


[^2]: These are shown in the below example.


![](images/Screenshot-2026-12-06-at-5.42.29-PM.png)

**Step 1: The client sends a request to node 3**

|   | Source | Destination |
| --- | --- | --- |
| IP | 10.2.3.4 (the client) | 10.1.1.3 (node 3) |
| Port | 49152 | 3124 (the NodePort) |

The client sends its request to node's NodePort, but the pod this Service points to is on node 1, not node 3.

**Step 2: kube-proxy rewrites both addresses (NAT)**

Look at the blue Kube-Proxy box, the white box above it (49456 \<-> 49152 | 10.2.3.4), and the yellow box in the middle.

kube-proxy changes two things in the packet:

*   DNAT: the destination changes from node 3 Ethernet address (`10.1.1.3`) to the pod (`10.1.1.4`). It picks the pod from the Service's endpoint list.
*   SNAT: the source changes from the client (`10.2.3.4:49152`) to node 3 itself (`10.1.1.3:49456`).

The white box is kube-proxy's memory of that change: "my port 49456 belongs to client 10.2.3.4:49152." It needs this for the reply in step 4.

**Step 3: The packet goes to node 1 and into the pod**

The packet travels over the network to node1, which owns the pod's IP, and node 1 delivers it to the pod. The "endpoint" is the Service's list of matching pod IPs.

**Step 4: The reply goes back the same way**

1.  The pod sees the request as coming from node 3, because of the SNAT, so it replies to node 3.
2.  Node 3's kube-proxy checks its memory: 49456 means client `10.2.3.4:49152`.
3.  It reverses both rewrites and sends the reply to the client.

> Why the SNAT is needed
> 
> Without SNAT, the pod would reply directly to the client from `10.1.1.4`. But the client sent its request to `10.1.1.3`, so it would ignore a reply from an address it never contacted. SNAT forces the reply back through node 3, which can undo the address changes.

> Why above scenario would happen
> 
> It happens when the Service uses `External Traffic Policy: Cluster`[^3], which is the default.
> 
> With that settings:
> 
> *   Every node accepts traffic on the NodePort, whether or not it runs a matching pod.
> *   Traffic can arrive at a node without one, like node 3 in the figure. That happens when a client hits that node's IP directly, or a load balancer sends traffic there. With `Cluster`, every node passes the health check, so the load balancer uses all of them.
> *   Node 3 has to forward it to a node that does have the pod. That forwarding needs both DNAT and SNAT.



[^3]: You can see an example of this field being used in Chapter 4's notes.

However, the ingress controller example in Chatper 4 doesn't describe the above figure's scenario.