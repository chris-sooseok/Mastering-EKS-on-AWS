# Understanding key K8s concepts

Kubernetes clusters have two categories of users: **service accounts** managed by K8s, and **normal users** (adminisrators, developers, etc). K8s is extensible by design and supports multiple authentication plugins. We will focus on the most common one, client certificates, while discussing generic user authentication/authorization in k8s.

Using the client certificates' plugin, users are considered authenticated when they furnish a valid certficate signed by the cluster's **certificate authority (CA)**.

With a valid certificate , K8s determines the username from the common name field in the **Subject** of the certificate while the group information is provided in the **Organization** field. From this point onwards, the **role-based access control (RBAC)** sub-system determines whether the user is authorized to perform a particular operation on a resource.

The following diagram illustrates this concept. **Service Accounts** will be discussed in Chapter 13 <span class="comment"></span><!--comment 2026-12-20: Map this-->.

![Standard Kubernetes RBAC sub-system](images/Screenshot-2026-12-20-at-11.08.45-PM.png)

In order to generate the certificate for a normal user, you need to generate a PKI (Private Key Infrastructure) private key and CSR (CertificateSigningRequest) using a operating system tool such as OpenSSL and then export the CSR request in base64 encoding for signing by the cluster CA:

```sh
$ openssl genrsa -out myuser.key 2048 # generate PKI private key
$ openssl req -new -key myuser.key -out myuser.csr # generate CSR request
$ cat myuser.csr | base64 | tr -d "\n" # encoding
```

The resulting encoded string can be submitted to the k8s cluster for signing using the `CertificateSigningRequest` kind:

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
name: myuser
spec:
request: <BASE64.csr>
signerName: kubernetes.io/kube-apiserver-client
expirationSeconds: 86400 # one day
usages:
- client auth
```

This is how standard K8s authentication works.

> [!info] Certificate Authority
> 
> In this case, the new user is the one who needs to present that signed certificate to the API server so that it knows you are a trusted entity.
> 
> Since the cluster's CA is your self-managed CA. You know you can trust any entity, in this case the new user, whose certificate is signed by the cluster CA.
> 
> An example for a self-managed CA is also illustrated in [[Certificate-Authority#Self-signed certificate]].

# Understanding the default EKS authentication method <span class="tag"></span><!--tag: authenticate-->

Managing users, groups, and certificates (like above) for one or more k8s clusters can be an operational challenge. Thankfully, EKS offloads this by default to the AWS **Identity and Access Management (IAM)** service. IAM is a globally distributed service that allows you to create users and groups, as well as assign AWS permissions including the AWS EKS API.

By default, when you create an EKS cluster, the IAM entity that creates that cluster is **automatically granted** `system:masters` permissions, effectively making it the system administrator role for the EKS cluster. This means that without additional configuration, the IAM identity used for cluster creation is the only identity that can perform any functions on the EKS cluster.

> [!note] system:masters
> 
> This is the admin access which [[Chpater4-Notes#^wxn636|↗]] talked about.

This is a typical error when starting out with EKS, as a CI/CD pipeline may be used to create your cluster, but its IAM identity is different to that of the regular users. Therefore, when they go to interact with the cluster, they have no k8s privileges. The following diagram illustrates **how the user and the EKS cluster interact with the IAM service**:

![EKS authentication flow](images/Screenshot-2026-12-08-at-10.23.01-PM.png)

0.  The starting point is for the client to retrieve the cluster configuration and update your **kubeconfig** file with the cluster's TLS certificate and context. The `update-kubeconfig` command is the simplest way to do this and will use the `DescribeCluster` API operation. Any user using this API call must have an IAM identity and the previlege to use this API to automatically update the config file:

```
aws eks update-kubeconfig --name mycluster
```

> [!note] Cluster's TLS certificate
> 
> That is what the `certificate-authority-data` field is about in [[Chpater4-Notes#Introducing kubectl configuration.]]

1.  A bearer token now needs to be generated and used in each EKS API (**kubectl**) request. This is based on the kubeconfig context and can be fetched manually using the `get-token` command or automatically using the AWS IAM Authenticator:

```
aws eks get-token --cluster-name mycluster
```

2.  The bearer token is added to the request either manually (on the `kubectl` command) or automatically by the IAM authenticator/`kubectl` command.
3.  This bearer token is now validated against the AWS IAM service using a `token-authentication-webhook` — which is being used by the IAM authenticator service in EKS. If it is valid, then a request is passed to the k8s RBAC sub-system.
4.  The set of permissions granted by IAM policies associated with an authenticated IAM identity has no bearing EKS cluster permissions. The bridge between the IAM and RBAC is the `aws-auth` ConfigMap that provides the mappings between IAM principles (roles/users/groups) and K8s subject (users/groups).
5.  The operation is returned to the client, or alternatively they receive a "not authorized) response.

So far, we've discussed how user identities are authenticated in EKS. The next section describes how the request from an authenticated user is authorized.

# Configuring the `aws-auth` ConfigMap for authorization <span class="tag"></span><!--tag: authorization-->

It's impoartant to understand that ConfigMap manages the relationship between the AWS IAM identity, and the k8s identity and permissions. Without a corresponding entry in the `aws-auth` ConfigMap, IAM users or groups won't have any permissions to perform k8s operations, regardless of what permissions are assigned through the IAM role or policy.

EKS uses **OpenID Connect (OIDC)** identity providers as a method to authenticate/authorize users to your cluster ([[#OIDC as a method to authenticate/authorize users to your cluster]]). This means that each cluster is given a unique OIDC identity that can be used as a trusted entity in the AWS IAM policy. You can validate the identity of the cluster using the following command:

```shell
$ aws eks describe-cluster --name my-cluster --query "cluster.identity.oidc.issuer" --output text

https://oidc.eks.us-east-2.amazonaws.com/id/43868289...
```

> [!important] OIDC
> 
> This chapter's user flow (`kubectl` -> bearer token -> STS `GetCallerIdentity` -> `aws-auth` -> RBAC) **never** touches OIDC.
> 
> ## OIDC as a method to authenticate/authorize users to your cluster
> 
> *   This is about an **external** OIDC identity provider, such as GitHub, that lets **human users** log in to the cluster.
> 
> ## Cluster's OIDC issuer for IRSA
> 
> *   Every EKS cluster has its own OIDC issuer. It's what `describe-cluster --query "cluster.identity.oidc.issuer"` prints.
> *   The cluster signs service account tokens (**JWTs**). The issuer URL publishes the public keys, so others can verify those tokens.
> *   This is what happens in [[Chapter13-Notes#How IRSA works]].
> 
> ## Both can exist together
> 
> |   | Cluster's own issuer | External OIDC provider |
> | --- | --- | --- |
> | Present | Always | Optional, **one per cluster** |
> | Used for | IRSA: pods → AWS | Human users → cluster |
> | AWS's name | OIDC issuer URL | Identity provider config |
> 
> IAM authentication (this chapter's flow) keeps working alongside both.

# Configuring EKS cluster access

## Configuring `.kube/config`

This is already covered in [[Chpater4-Notes#Introducing kubectl configuration]].

## Configuring the aws-auth Config Map

A correctly configured client's `kubeconfig` file provides the bearer token that allows EKS to identify and validate the user. Once their identity has been validated, the RBAC subsytem and `aws-auth` ConfigMap will then validate whether they have the correct permissions. We add users' permissions via role details in the ConfigMap, under the `data` section. Each entiry supports the following parameters:

*   `groups`: A list of K8s groups to which the role is mapped
*   `rolearn`: The ARN of the IAM role associated with the user bearer token
*   `username`: A username within K8s to map to the IAM role.

In the following example, the `myIAMRole` IAM role in account `111999` is mapped to the `system: masters` group and assigned the K8s username fo `creator-account`. This is an example of the default configuration you will see in the `aws-auth` ConfigMap:

```yaml
- groups:
  - system:masters
  rolearn: arn:aws:iam::111999:role/myIAMrole
  username: creatorAccount
```

You can modify the ConfigMap directly using either `kubectl`, or an IAC tool such asa `eksctl` as follows:

```shell
$ kubectl edit cm aws-auth -n kube-system
eksctl create iamidentitymapping --cluster mycluster
--region=eu-central-1 --arn arn:aws:iam::111999:role/myIAMrole
--group system:masters --username creatorAccount
```

This approach is not advised as there is no version/change control. A better approach is to place the ConfigMap manifest into a Git respository and then use a CI/CD pipeline to push/pull changes. You can still use `kubectl` or `eksctl` to make the changes, but it’s done using a file under version control and managed through an audited pipeline that could have any number of build checks or tests.

> [!note]
> 
> For more details of how to manage `aws-auth` ConfigMap, look at p.90 of the book.

# Accessing the cluster endpoint

So far, we have talked about the ability to authenticate and authorize operations on an EKS cluster; however, to do so you will need to be able to communicate with the cluster's endpoint over HTTPS. Once you've updated your `kubeconfig` file for a given cluster/context, you will have the DNS name (server) and TLS certificate (`certificate-authority-data`). How you access that endpoint will depend on how you have configured your EKS endpoint, either as public only, private only, or both.

EKS is a managed service, so the control plane (API/etcd) servers run in a VPC managed by AWS. The worker nodes (typically EC2) run in the customer's VPC and communicate with the control plane using whatever IP address is returned through the DNS lookup of the server. The following diagram illustrates how the user accesses public or private EKS endpoints:

![EKS endpoint access](images/Screenshot-2026-12-10-at-2.11.56-PM.png)

The steps needed to access EKS endpoint are as follows:

1.  The initial requirement is to obtain the EKS cluster's DNS name. In most user access scenarios, this step has already been done using the `update-kubeconfig` command, but when worker nodes are created, they will make a call to the AWS EKS API (e.g. `eks.<region>.amazonaws.com`) to get the cluster configuration and DNS information. (This has changed now; look at [[#^kli747|↗]]). At time of writing, the AWS EKS API is a public API only (no private endpoint) so all worker nodes need access to the public API through a NAT internet, and/or transit gateway. (This has changed now; look at [[#^hxt973|↗]]).
2.  For public endpoints, the DNS name resolves to a **public NLB** hosted in the AWS-managed VPC. This means all user and worker node communication goes through this public endpoint (although worker node traffic doesn't leave the backbone).
3.  For a private endpoint, the DNS name resolves to the private endpoint attached to the customer's VPC (this uses a privately hosted **Route 53** zone managed by AWS). More specifically, it resolves to a VPC private IP address, meaning it is only accessible in the VPC or through a private connection using a transit gateway, a VPC, and/or Direct Connect. In this case, the private connection between the customer's VPC and the VPC managed by AWS is bidirectional, being used by the control plane and the users/worker nodes.

It is possible to enable both public and private endpoints, in which case users can access the K8s API through the public NLB, and also through the private endpoint.

> [!bug]Managed node bootstrap
> 
> Managed node groups and the current EKS AMIs (Amazon Machine Images) usually receive the cluster endpoint, DNS information, and CA **in their bootstrap user data**, so they don't call `DescribeCluster` API at all. ^kli747

> [!bug]AWS EKS API private endpoint
> 
> AWS EKS API can now be private too. AWS offers an AWS PrivateLink interface VPC endpoint for the EKS API (`com.amazonaws.<region>.eks`), so it is no longer public-only. ^hxt973

# Protecting EKS endpoints

On the whole, it is generally better to use private EKS endpoints. While accessing any EKS endpoint requires a valid TLS certificate (if using client certificates) and the appropriate IAM/RBAC permissions, if these were compromised and you had a public endpoint, then your cluster would be accessible from anywhere in the world. If you need to use a public endpoint, then make sure to configure public access CIDR ranges to restrict which public IP addresses have access. In the following example, access to `mycluster` public cluster has been restricted to a single `/32` IP address:

```sh
$ aws eks describe-cluster --name mycluster
{ 
    "cluster": {
    …….
        "endpointPublicAccess": true,
        "publicAccessCidrs": ["203.0.113.5/32 "]}}
```

The EKS API network interfaces are protected by a separate security group that provides stateful IP ingress protection. So, while EKS private endpoints can only be accessed from the VPC or connected private networks, the security groups associated with the API endpoint (shown as `securityGroupIds` below) can be used as an additional control to restrict access to any specific IP addresses:

```shell
$ aws eks describe-cluster --name mycluster
{"cluster": {
  ………..
    "securityGroupIds": ["sg-5656576d"],
    "clusterSecurityGroupId": "sg-5657657s"}}
```

Please note that the API security groups are different from the `clusterSecurityGroupId` security group, which is used to protect worker nodes.

With that, you have now understood or have at least gained familiarity with how EKS performs authentication and authorization and how to protect your API endpoints.