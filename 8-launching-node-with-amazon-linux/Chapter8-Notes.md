# Launching a node with Amazon Linux

In this section, we will discuss what is needed to launch a single EC2 instance and connect it to a cluster. We will then build on this as we discuss managed node groups.

## Prerequisites for launching a node with Amazon Linux

A worker node is simply an EC2 instance that is used by EKS to actually host the Pods deployed on the cluster. Any EC2 instance will need the following:

*   An **IAM role** that allows it to talk to the AWS API (EKS API, ECR API, EC2 API, and so on)
*   A **security group** that, at a minimum, allows communication to the EKS control plane
    *   Every EC2 ENI needs to be associated with at least one security group.
*   An **operating system image** that has the Kubernetes agents (kubelet, and so on) installed
    *   **Amazon EKS-optimized Amazon Linux AMI** is built on top of Amazon Linux 2 and is configured to work with Amazon EKS including Docker, kubelet, and the AWS IAM authenticator.
    *   **Bottlerocket** is an open source Linux-based operating system that is purpose-built by AWS for running containers. As with a container, it only includes the bare-minimum packages required to run containers, reducing the attack surface of the node itself.
*   A bootstap script is needed to configure the various agents and EC2 metadata.

## Putting it all together and creating a standalone worker node

An example of launching a self-managed node.

# Launching self-managed Amazon Linux nodes with CloudFormation

An example of a self-managed node group with CloudFormation template and auto-scaling.

# Launching self-managed Bottlerocket nodes with eksctl

Bottlerocket is gaining momentum as a secure platform for running container workloads. One of the key benefits is that it runs **two operating system partitions**, which means that it is simpler to upgrade with minimal downtime. This is discussed in more detail in Chapter 10 <span class="comment"></span><!--comment 2026-12-21: map-->.

An example of a self-managed Bottlerocket nodes with eksctl:

```yaml
# cluster info
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: myclusterName
  region: eu-central-1
  version: '1.21'
vpc:
  id: "vpc-123454"
  subnets:
    private:
      private1:
        id: "subnet-11222"
      private2:
        id: "subnet-11333"
  securityGroup: "sg-4444444"
iam:
  withOIDC: true
# self managed bottlerocket nodes
nodeGroups:
  - name: ng-bottlerocket
    instanceType: m5.large
    privateNetworking: true
    desiredCapacity: 2
    amiFamily: Bottlerocket
    ami: auto-ssm
    iam:
      attachPolicyARNs:
        - arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
        - arn:aws:iam::aws:policy/
        AmazonEC2ContainerRegistryReadOnly
        - arn:aws:iam::aws:policy/
        AmazonSSMManagedInstanceCore
        - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
    ssh:
      allow: true
      publicKeyName: mykeypair
    subnets:
      - subnet-11222
      - subnet-11333
```

Run `eksctl create nodegroup --config-file=bottlerocket.yaml`.

Self-managed node groups are useful if you have a lot of custom operating system configurations or you need a specific AMI. If you need to do any node updates, you will be responsible for **draining nodes, moving Pods, adjusting scheduler logic, and replacing nodes**. Managed node groups allow you to do this at the click of a button (or with an API call) and so **generally should be preferred over self-managed nodes**.

# Understanding managed nodes with eksctl

A managed node group leverages auto scaling groups to provide the basic functionality used to do upgrades and modifications to worker nodes. Each auto scaling group specifies **a launch template**, which specifies the configuration options.

If you replace the launch configuration — changing the EKS AMI ID, for example — any new instances that are created use the new launch template and, therefore, new AMI. You can then therminate old instances, and the auto scaling group will automatically replace them using the new launch template. This process is automated for managed node groups, and the EKS control plane performs the following steps for a managed node group:

1.  It randomly selects a node and drains the Pods from the node.
2.  It cordons the node after every Pod is evited so that the Kubernetes scheduler doesn't send any new requests to this node and removes this node from its list of active nodes.
3.  It sends a termination request to the Auto Scaling group for the cordoned node. This in turn will trigger a new node deployment with new launch template/AMI.
4.  It repeats steps 1-3 until there are no nodes in the node group that are deployed with the earlier version of the launch template.

An example of a managed node group with eksctl:

```yaml
# cluster info same as above
---
# Managed node group
managedNodeGroups:
  - name: managed-ng
  labels: { role: workers } # k:v label
  instanceType: m5.large
  privateNetworking: true
  desiredCapacity: 2
  iam:
    attachPolicyARNs:
      - arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
      - arn:aws:iam::aws:policy/
      AmazonEC2ContainerRegistryReadOnly
      - arn:aws:iam::aws:policy/
      AmazonSSMManagedInstanceCore
      - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
  ssh:
    allow: true
    publicKeyName: mykeypair
  subnets:
    - subnet-11222
    - subnet-11333
```

This can now be automatically upgraded (with kubelet, containerd, and so on) by clicking the Update now link.

This process is discussed in more dettail in Chapter 10. <span class="comment"></span><!--comment 2026-12-22: map-->

# Building a custom AMI for EKS

There are a number of reasons why you may want to use a custom AMI — for example, security hardening, updates to Kubernetes agent binaries, and so on.

An example of creating a custom AMI using Packer from HashiCorp.

# Summary

In this chapter, we explored the basic requirements for any EC2-based worker node, including the need to configure an IAM role, the Kubernetes agents (kubelet, and so on), and security groups to allow communication with the EKS control plane endpoint.

We then learned how you can use Amazon Linux and Bottlerocket (a secure container operating system developed by AWS) AMIs to create self-managed node groups using the AWS Console/CLI, CloudFormation, and eksctl. It’s important to understand there are several options when it comes to choosing operating systems, from Amazon EKS-optimized Linux and Bottlerocket through to the completely customized operating systems you define. Amazon Linux is the easiest operating system choice as images are created and managed by AWS, and it will also allow access to the standard Linux kernel if you want to make changes. Bottlerocket is more secure but is quite a different architecture from standard Linux kernels, so requires a lot more investment in training and design. If you have some very specific hardening requirements or particular management tools you use, then you will need to use custom AMIs. We then talked about how managed node groups simplify the operation burden of updating worker node operating systems and Kubernetes agents and showed how, with some simple changes, we can use eksctl to deploy them.