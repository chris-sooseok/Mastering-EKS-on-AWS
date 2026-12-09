# Understanding key K8s concepts

Kubernetes clsters have two categories of users: **service accounts** managed by K8s, and **normal users** (adminisrators, developers, etc). K8s is extensible by design and supports multiple authentication plugins. We will focus on the most common one, client certificates, while discussing generic user authentication/authorization in k8s.

Using the client certificates' plugin, users are considered authenticated when they furnish a valid certficate signed by the cluster's **certificate authority** (CA).

With a valid certificate , K8s determines the username from the common name field in the **Subject** while the group information is provided in the **Organization** field. From this point onwards, the role-based access control **(RBAC)** sub-system determines whether the user is authorized to perform a particular operation on a resource.

In order to generate the certificate for a normal user, you need to generate a PKI private key and CSR (CertificateSigningRequest) using a operating system tool such as OpenSSL and then export the CSR request in base64 encoding for signing by the cluster CA:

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
> [https://www.paloaltonetworks.com/cyberpedia/what-is-a-certificate-authority](https://www.paloaltonetworks.com/cyberpedia/what-is-a-certificate-authority)


# Understanding the default EKS authentication method

Managing users, groups, and certificates (like above) for one or more k8s clusters can be an operational challenge. Thankfully, EKS offloads this by default to the AWS IAM service. IAM is a globally distributed service that allows you to create users and groups, as well as assign AWS permissions including the AWS EKS API.

By default, when you create an EKS cluster, the IAM entity that creates that cluster is automatically granted `system:masters` permissions, effectively making it the system administrator role for the EKS cluster. This means that without additional configuration, the IAM identity used for cluster creation is the only identity that can perform any functions on the EKS cluster.

This is a typical error when starting out with EKS, as a CI/CD pipeline may be used to create your cluster, but its IAM identity is different to that of the regular users. Therefore, when they go to interact with the cluster, they have no k8s privileges. The following diagram illustrates how the user and the EKS cluster interact with the IAM service:

![](images/Screenshot-2026-12-08-at-10.23.01-PM.png)

0.  The starting point is for the client to retrieve the cluster configuration and update your **kubeconfig** file with the clusters' TLS certificate and context. The `update-kubeconfig` command is the simplest way to do this and will use the `DescribeCluster` API operation. Any user using this API call must have an IAM identity and the previlege to use this API to automatically update the config file:

```
aws eks update-kubeconfig --name mycluster
```

1.  A bearer token now needs to be generated and used in each EKS API (**kubectl**) request. This is based on the kubeconfig context and can be fetched manually using the `get-token` command or automatically using the AWS IAM Authenticator:

```
aws eks get-token --cluster-name mycluster
```

2.  The bearer token is added to the request either manually (on the `kubectl` command) or automatically by the IAM authenticator/`kubectl` command.
3.  This bearer token is now validated against the AWS IAM service using a `token-authentication-webhook` — which is being used by the IAM authenticator service in EKS. If it is valid, then a request is passed to the k9s RBAC sub-system.
4.  The set of permissions granted by IAM policies associated with an authenticated IAM identity has no bearing EKS cluster permissions. The bridge between the IAM and RBAC is the `aws-auth` ConfigMap that provides the mappings between IAM principles (roles/users/groups) and K8s subject (users/groups).
5.  The operation is returned to the client, or alternatively they receive a "not authorized) response.

<span class="question"></span><!--question 2026-12-08: Understand above list-->

# Configuring the `aws-auth` ConfigMap for authorization

It's impoartant to understand that ConfigMap manages the relationship between the AWS IAM identity, and the k8s identity and permissions. Without a corresponding entry in the `aws-auth` ConfigMap, IAM users or groups won't have any permissions to perform k8s operations, regardless of what permissions are assigned through the IAM role or policy.

EKS uses OpenID Connect (OIDC) identity providers as a method to authenticate/authorize users to your cluster. This means that each cluster is given a unique OIDC identity that can be used as a trusted entity in the AWS IAM policy. You can validate the identity of the cluster using:

```shell
$ aws eks describe-cluster --name my-cluster --query "cluster.identity.oidc.issuer" --output text

https://oidc.eks.us-east-2.amazonaws.com/id/43868289...
```


# Accessing the cluster endpoint