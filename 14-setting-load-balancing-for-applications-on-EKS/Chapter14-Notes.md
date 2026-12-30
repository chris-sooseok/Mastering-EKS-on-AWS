# Setting Load Balancing for Applications on EKS

In most modern web or cloud-native applications, you want to ensure that the application is available to its client (resilient) and copes as the Kubernetes scheduler scales your application by replacing, removing, and adding Pods when necessary. Placing an LB in front fo your application allows these Kubernetes actions to be hidden from the client, which has a consistent endpoint to access the application regardless of the location or number of Pods.

# AWS load balancers: ALB and NLB

One of the key characteristics of a modern, cloud-based application is to be able to scale horizontally. In [[Chapter4-Notes]], we looked at how you can use deployments to create and manage multiple Pods, but you also need to distribute user traffic over those Pods. This is what an LB does, and we will work with two main types in EKS: the **ALB** and the **NLB**.

An ELB can be either external or internal, but not both. External means that it is accessible from the internet, and internal means it can only be accessed from the **VPC** or internal addresses that have a route to the VPC hosting the ELB. The following diagram illustrates both ELB options:

![AWS ELB](images/Screenshot-2026-12-21-at-3.28.33-PM.png)Both LBs are configured using three key concepts:

*   You create an instance of an NLB or ALB and connect it to a VPC.
*   You configure a listener, defining the protocol and either a port (NLB) or a URL path (ALB) that the LB will accept traffic on.
*   You configure a target group, which defines the targets for the traffic sent to it from the LB listener. It also defines the health checks needed to ensure that the targets are healthy and can respond to traffic.

## ALB

The ALB works as an **Layer 7 proxy**, so it can handle HTTP/HTTPS and HTTPv2. So if your application uses RESTful or gRPC-based APIs, an ALB will be able to support the traffic. The ALB can send traffic to targets based on _registered_ IP addresses (both VPC addresses and on-premises, in the RFC1918 address range, as long as there is a VPC route), EC2 instances, and Lambda functions. The ALB attaches to the VPC's availability zones and scales to meet demands. So AWS provides a DNS **Canonical Name (CNAME)** record as its reference, as it may have multiple network interfaces in a VPC, and the IP addresses associated with the ALB can change. An ALB has an associated security group, meaning you can control access to either its public or private interfaces.

## NLB

The NLB lives in the AWS **software-defined networking (SDN)** fabric and so it works quite differently from the ALB. The NLB works as an Layer 4 LB, supporting both a proxy and DSR mode, depending on the type of backend servers and protocols configured. The following are examples of these:

*   If the backend services are specified by **the EC2 instance ID** they reside on, the client IP is preserved and visible to your backend service.
*   If the backend services are specified by **IP address**, then we see the following:
    *   If the target group protocol is TPC/TLS, client IP preservation is disabled, and the backend service sees the LB as the source of the traffic (the client IP address can be accessed through the proxy protocol header)
    *   If the target group protocol is UDP/TCP\_UDP, the client IP is preserved and is visible to your backend service.

Even if the backend sees the client IP address, as the NLB is an SDN construct, return traffic is sent back through the NLB without any additional configuration. This means that the client only sees the NLB addresses, and you don't have asymmetrical routing where the response goes to one IP and the response comes back from another.

This _return traffic magic_ is not explaind by AWS but ensures that any traffic that is in the VPC will be routed back to the NLB even if the client IP address is the source IP.

The NLB can send traffic to targets based on _registered_ IP addresses (both VPC addresses and on-premises in the RFC 1918 address range, as long as there is a VPC route), EC2 instances, and ALBs. The NLB attaches to VPCs through fixed ENIs, so AWS provides these IP addresses (public or private), so once allocated, the IP addresses remain the same and don't change. The NLB has no associated security group, so external NLBs are open to the internet.

## Choosing the right ELB