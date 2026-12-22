# Using IPv4 in your EKS cluster

IPv6 has some distinct advantages over IPv4, namely, it provides a much larger address space, reduces some latency by removing **NAT** hops, and can simplify the overall routing network configuration. It does have some limitations (not only for EKS but other AWS services as well) so care must be taken.

Once you have enabled IPv6 at the cluster level, you can't assign IPv4 addresses to your Pods; only IPv6 addresses can be assigned as EKS doesn't currently support Pods with both an IPv4 and IPv6 address (as they do with worker nodes).

## Pod to external IPv6 address

An IPv6 address is so large they are globally unique, so no NAT is performed. Any Pods running on worker nodes in public subnets, which are assigned an IP address from a prefix in the subnet, will be able to route directly to the internet through an **IGW** without any address translation. This also means that they are accessible from the internet (access is controlled through security groups). If the subnet is private, an **egres-only IGW (EIGW)** can be used to provide access to external IPv6 addresses but not allow any direct inbound IPv6 traffic (unlike the regular IGW).

> [!note] Address translation for IPv4
> 
> If translation ahppned for IPv4, it would be two steps:
> 
> 1.  **The node's SNAT (VPC CNI)**: pod IP -> the node's primary private IPv4.
> 2.  **The IGW**: that private IP -> the node's public IPv4, if the node is in a public subnet. In a private subnet, a NAT gateway translates it to the NAT gateway's EIP instead.

## VPC routing

As any IPv6 Pod always uses its IPv6 address as its source IP address, standard Kubernetes service discovery and routing mechanisms and VPC routing tables can be used to reach another Pod. Any intra VPC IPv6 traffic is not source NATed (unlike IPv4 by default), so the destination Pod always sees the source Pod's real VPC IPv6 address.

As a Pod only has an IPv6 stack, it can only communicate with other elements running an IPv6 stack that have entries in the VPC routing tables. This includes the following:

*   Other Pods with Ipv6 addresses
*   An EC2 host with an IPv6 address (single or dual stack)
*   AWS services that support IPv6 endpoints

To communicate with IPv4 endpoints, a translation service is required; this can be achieved in a number of ways:

*   [[#Using host-local CNI plugin]]
*   [[#Using DNS64 with AWS Route 53]]
*   [[#Using NAT64 with a NATGW]]

### Using host-local CNI plugin

The approach, still used today, is to extend the VPC CNI to support an internal IPv4 address range, `169.254.172.0/22`, allocated to every worker node and used to create a secondary IPv4 interface in each Pod. This configuration is included in the IPv6 cluster we created and can be viewed by SSHing into a worker node and running the `cat /etc/cni/net.d/10-aws.conflist` command.

> [!note] Secondary IPv4 interface in each Pod
> 
> It's a second interface inside the pod.
> 
> *   In an **IPv6** cluster, each pod's `eth0` gets an IPv6 address.
> *   To let pods reach IPv4-only destinations, the VPC CNI adds a second veth interface in the pod (named `v4if0`), with an IPv4 address from `169.254.172.0/22`.
> *   That range is **link-local** and only meaningful on that node, like the `169.254.1.1` fake gateway. On the way out, the node **SNATs** the traffic to its own primary IPv4 address.
> *   The plugin that does this is `egress-cni`, which gives pods egress to the other IP family.
> 
> ```
> Pod (IPv6 cluster)
>  ├─ eth0    2600:1f…::5            ← IPv6, the pod's real address (aws-cni)
>  └─ v4if0   169.254.172.10         ← IPv4 egress only, node-local (egress-cni)
>                  └─▶ node SNAT → node's primary IPv4 → IPv4 destination
> ```

As this IPv4 `169.254.172.0/22` range is not visible in the VPC and is reused by each worker node, all IPv4 egress traffic is source NATed (SNAT) to the IPv4 ENI allocated to the worker node; otherwise, there will be IP address conflicts.

When a Pod tries to communicate with an IPv4 address, it will use the `v4if0` interface, which will SNATed to the Host IPv4 ENI. We will not look at some enhancements that AWS has announced in 2021 that can simplify this configuration and remove the need for the **host** **SNAT**.

### Using DNS64 with AWS Route 53

Each VPC has its own DNS resolver built into the subnet (normally residing at the **second IP address of the subnet CIDR**). Normally this resolves on IPv4 DNS requests, but you can now add **DNS64** to the subnet, and it applies to all the AWS resources within that subnet.

With **DNS64**, the AWS Route 53 Resolver looks up the DNS entry based on the client request and, based on the response, does one of the two following things:

*   If the DNS response contains an IPv6 address, the resolver responds to the client with the IPv6 address, and then the client establishes an IPv6 networking session directly using the IPv6 address.
*   If there is no IPv6 address in the response, only an IPv4 address, then the Resolver responds to the client by adding the well-known `/96` prefix, defined in `RFC6052` (`64:ff9b::/96`), to the IPv4 address in the record to enable it to work with **NAT64**.


> [!note] well-known /96 prefix
> 
> The NAT64 well-known prefix, `64:ff9b::/96`, lets IPv6-only clients reach IPv4-only servers.
> 
> *   It's a standard, reserved prefix that everyone (operating systems, DNS64 servers, NAT64 gateways) agrees on in advance.

### Using NAT64 with a NATGW

We discussed how a **NAT Gateway** could be used to allow outbound network access from private subnets. It does this by mapping private addresses (IPv4) to a public IP address assigned to the NATGW.

**NAT64** is automatically available on **any existing or new NATGW**. Once you have enabled DNS64 for the subnet and added a route for the `64:ff9b::/96` prefix to the NATGW, the following steps happen:

1.  As described previously, if there is no matching IPv6 record, the VPC DNS resolver will respond with the IPv4 address and the `RFC6052` prefix, which is used by the client to establish an IPv6 session. The VPC routing table will send the traffic to the NAT64 gateway, which translates the IPv6 packets to IPv4 by replacing the IPv6 (Pod) address with the NATGW IPV4 address.
2.  The NAT64 gateway forwards the IPv4 packets to the destination using the route table associated with its subnet.
3.  The IPv4 destination sends back IPv4 response packets to the NATGW. The response IPv4 packets are translated back to IPv6 by the NATGW by replacing its IP (destination IPv4) with the Pod’s IPv6 address and prepending `64:ff9b::/96` to the source IPv4 address. The packet then flows to the Pod following the local route statement in the route table:

```
IPv6 client ──▶ 64:ff9b::c000:201 ──route──▶ NAT gateway (NAT64) ──IPv4──▶ 192.0.2.1
                  ▲ DNS64 built this from A 192.0.2.1
```

> [!note] DNS64 and NAT64
> 
> Since DNS64 creates an IPv6 address from an IPv4 which the client can use to establish IPv6 connection, the client's IPv4 address doesn't need to be SNATed to be able to communicate IPv4 servers anymore. Instead, NAT64 handles that translation from IPv6 to IPv4 to enable communication with IPv4 servers.


# Installing and using Calico network policies

By default, all Pods in all **namespaces** in a cluster can communicate with each other. This might be desirable, but, in many cases, you want to take a least privilege approach to network access. Fortunately, Kubernetes provides network policies to restrict access between Pods (west-to-east communication). A network policy operates at Layer 3 and 4 of the OSI model and, as such, is equivalent to a traditional on-premises firewall or AWS security group.

> [!note] Kubernetes network policies
> 
> |   | Kubernetes provides | A plugin provides |
> | --- | --- | --- |
> | NetworkPolicy | **The API object**: a standard YAML format (`kind: NetworkPolicy`) that says which pods may talk to which | **Enforcement**: the actual packet filtering on the nodes |
> 
> *   Without an enforcing plugin, you can create `NetworkPolicy` objects and the API server accepts them, but nothing happens. Traffic flows as before.
> *   Plugins that enforce them: Calico. Cilium, and on EKS the VPC CNI itself (see below).

The EKS VPC CNI dones't support network policies, so a network plugin or different CNI is required [[#^xlq441|↗]]. In this section, we use the **Calico** policy engine, which is the simplest way to add network policies while still using the AWS VPC CNI.

> [!bug] VPC CNI aws-eks-nodeagent container
> 
> Since VPC CNI v1.14, the VPC CNI can enforce standard Kubernetes NetworkPolicies itself, with no Calico needed. ^xlq441
> 
> **How it works:**
> 
> 1.  You create a `NetworkPolicy`, which is the Kubernetes API object.
> 2.  The network policy controller, running in the EKS controle plane, turns it into `PolicyEndpoints` objects (which pod IPs are allowed or denied).
> 3.  `aws-eks-nodeagent`, the third container in the `aws-node` pod, applies those rules as eBPF programs on each pod's `eniXXXX`.
> 
> **Limits compared with Calico or Cilium:**
> 
> *   Only standard `NetworkPolicy`. There are no Calico extras such as `GlobalNetworkPolicy`, and no L7 (HTTP) rules.
> *   Policies don't apply to `hostNetwork: true` pods.

An example of deploying a cluster with two namespaces and configuring Calico to enforce network policies between the pods deployed across the different namespaces.


# Choosing and using different CNIs in EKS

Skip