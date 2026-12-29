# Using IAM for granting access to applications

AWS has over 200 services. It's likely that at some point you will want to use one of these services from within your applications deployed on EKS.

This chapter looks at how you can grant IAM permissions to Pods, how you use the associated credentials in your application to connect to an AWS service, and how to troubleshoot issues with the overall process.

# Understanding IRSA (IAM Role for Service Accounts)

Firstly, let's look at how IAM role assignment works for standard EC2 instances. In AWS IAM, roles are used to allocate permissions (using one or more policies). A role can be assigned to an EC2 instance using an **instance profile**, which is simply a container for the IAM role to be attached to a specific EC2 instance.

![EC2 role assignment](images/Screenshot-2026-12-20-at-11.27.47-PM.png)

When an EC2 instance is created and assigned a role, the AWS platform will automatically create an instance profile [[#^nut397|↗]]. When that instance boots up, it will make a network call to the **instance metadata service (IMDS)**, which runs in the VPC [[#^mjt693|↗]] at the well-kown address, `169.254.169.254`, and query what (if any) instance profile (or role) is assigned to that instance. If one has been assigned, it can retrieve the access credentials, an example of which is shown next.  These credentials consist of the access and secret keys, which are used for all AWS API calls and identify the role and therefore the permissions granted to the role:

```json
{ "Code" : "Success",
  "LastUpdated" : "2022-04-26T16:39:16Z",
  "Type" : "AWS-HMAC",
  "AccessKeyId" : "ASIAIOSFODNN7EXAMPLE", // access key
  "SecretAccessKey" : "bPxRfiCYEXAMPLEKEY", // secret key
  "Token" : "token",
  "Expiration" : "2022-05-17T15:09:54Z"}
```

You can view the instance profile attached to a running instace with the following command:

```shell
$ aws sts get-caller-identity
{
  "UserId": "hdghd78898:i-014",
  "Account": "11223344,
  "Arn": "arn:aws:sts::11223344:assumed-role/<IPROFILE>/i-014"
}
```

> [!question] Definitions
> 
> <table><tbody><tr><td><strong>Term</strong></td><td><strong>Meaning</strong></td></tr><tr><td>Instance profile</td><td>An IAM object that holds <strong>one role</strong> so it can be attached to an EC2 instance</td></tr><tr><td>STS (Security Token Service)</td><td>The AWS service that issues <strong>temporary credentials for a role</strong>.</td></tr><tr><td>Host</td><td>The <strong>physical server</strong> your instance runs on. AWS builds it with its own hardware, called the Nitro system.</td></tr><tr><td>IMDS (Instance Metadata Service)</td><td>A service <strong>on the host</strong> that answers your instance at <code>169.254.169.254</code>.</td></tr></tbody></table>

> [!bug]IMDS runs on the host
> 
> **IMDS** runs on the host, not in the VPC: ^mjt693
> 
> *   All network traffic in and out of your instance passes through the host's networking hardware first;
> *   When your instance sends a request to `169.254.169.254`, the host's networking hardware answers it directly. Therefore, the request never goes out into your VPC;
> *   Things that run in a VPC (instances, load balancers, NAT gateways) sit in a **subnet**, have an **ENI**, and are reached through **route tables**;
> *   Therefore, only your own instance can reach its IMDS.

> [!note] The full workflow
> 
> ```
>  SETUP (you)               BEHIND THE SCENES (EC2)           RUNTIME (on the instance)
>  ───────────               ───────────────────────           ─────────────────────────
>  ① Create role             ④ EC2 calls STS AssumeRole
>    + trust policy (ec2)    (allowed by the trust policy)
>  ② Put role in an          ⑤ STS returns temporary
>    instance profile        credentials
>  ③ Launch instance with    ⑥ Host holds them so IMDS  ──▶  ⑦ Software asks IMDS
>    the profile attached    can hand them out                ⑧ Host returns them
>                            ⑩ Rotation: new credentials ──▶  ⑨ Software signs AWS API calls
>                            before expiry                    ⑪ Software re-fetches
> ```
> 
> 3.  An instance profile is not automatically created by EC2. Instead, you assign it to the instance when you create them. You can also attach the profile to an instance later. ^nut397
> 
> <!-- -->
> 
> 7.  Software on the instance asks IMDS for credentials (the CLI, an SDK or the kubelet):
> 
> *   `curl` [`http://169.254.169.254/latest/meta-data/iam/security-credentials/`](http://169.254.169.254/latest/meta-data/iam/security-credentials/) → my-role
> *   `curl` [`http://169.254.169.254/latest/meta-data/iam/security-credentials/my-role`](http://169.254.169.254/latest/meta-data/iam/security-credentials/my-role) → { credentials JSON }
> *   With **IMDSv2** there's a PUT request for a session token first. ^omm560

> [!note] Instance metadata service (IMDS)
> 
> IMDS mainly gives the instance information about itself. Credentials are only one part.

Then, AWS introduces IMDSv2 to provide some security controls on container platforms.

## Introducing IMDSv2

As discussed, the instance profile information is retrieved through the **EC2 IMDS**, which runs at address `169.254.169.254` in every host. This service is critical to the operation of EC2 instances and should not be blocked for the worker nodes, but it should be restricted for Pods. IMDSv1 doesn't allow any restrictions on who can use it.

**IMDSv2** is an enhancement to IMDSv1 that uses **session-oriented requests** to add security controls to the service (as described at [[#^omm560|↗]]). IMDSv2 returns a token, which is used to make requests for metadata and credentials. As the token is never stored in IMDSv2, when the process or application using the token ends, the token is lost. The metadata service uses the **TTL hop count** in the IPv4/IPv6 packet to allow requests. By default, it is set to 1, which means requests can only come directly from the EC2. Any Pods running on the host will increment the hop count to 2 (as they use the bridge network inside the hops), which prevents them from using the IMDSv2 service directly and retrieving host instance profile credentials.

To force the use of IMDSv2 and restrict the hop count, you can run the following command on all the worker nodes or add the configuration into your **IaC** definition for the launch template used for the worker nodes:

```shell
$ aws ec2 modify-instance-metadata-options --instance-id i-1122233 --http-tokens required --http-put-response-hop-limit 1
```

```json
{
  "InstanceId": "i-112233",
  "InstanceMetadataOptions": {
    "State": "pending",
    "HttpEndpoint": "enabled",
    "HttpTokens": "required", // This switches IMDSv1 off so that even if Pods happen to use IMDSv1, they can't reach it to retrieve the host credentials.
    "HttpPutResponseHopLimit": 1
  }
}
```

This only works, howerver, if the Pod also uses IMDSv2. In most cases, the Pod uses the AWS SDK to make AWS API calls, which defaults to IMDSv2 to retrieve the credentials. These will have the hop limit applied. However, if the Pod uses IMDSv1, it can still retrieve the host credentials. In this case, the best practice is only to give the worker nodes minimal permissions (to pull ECR containers, for example) or limit access to IMDSv1 using Calico network policies or `iptables` rules.

> [!bug] Corrections
> 
> | Book says | Problem |
> | --- | --- |
> | "if the Pod uses IMDSv1, it can still retrieve the host credentials" | **Wrong for the book's own command.** `--http-tokens required` **turns IMDSv1 off** completely, so IMDSv1 calls fail for pods and the node alike |
> | "only works if the Pod also uses IMDSv2" | With `--http-tokens required`, IMDSv2 is the **only** option, so this condition doesn't matter |
> | Hop limit protects pods | **Not for `hostNetwork` pods.** They use the node's network directly, so there's no extra hop and they can still reach IMDS |
> | Mitigate with "Calico network policies or iptables" | Still valid, but the **VPC CNI can now enforce NetworkPolicy itself** (v1.14+), so Calico isn't required |
> | Give nodes "minimal permissions (to pull ECR containers)" | Still good advice, but **the real fix** is to give pods their **own role** with **IRSA** or **EKS Pod Identity**, and block IMDS for pods |
> | (Implied) you must set this up yourself | Newer AMIs (**AL2023, Bottlerocket**) default to **IMDSv2 required**, and EKS sets hop limit 2. You still need hop limit **1** to block pods |

## How IRSA works

![How IRSA works](images/Screenshot-2026-12-21-at-12.40.33-AM.png)

IRSA allows you to assign specific privileges to a specific Pod by associating a K8s service account (SA) with an IAM role:

1.  **Link a service account to an IAM role**. You annotate a Kubernetes service account (SA) with an IAM role ARN, and the pod runs with that SA.
2.  **The pod uses the SA's credentials**. When the pod makes an AWS API call, the SDK uses the Kubernetes-issued SA token instead of looking for other credentials. The SA's annotation tells it which IAM role to use.
3.  **The token is exchanged at STS**. The SDK calls `AssumeRoleWithWebIdentity` on STS (Security Token Service), sending the Kubernetes token.
4.  **STS checks who issued the token**. It trusts the token because it was issued by the cluster's OIDC provider (OpenID Connect provider), which the IAM role trusts as its principal.
5.  **STS returns AWS credentials**. It sends back temporary IAM credentials for the role named in the SA annotation, and the pod uses those for its AWS API calls.

> [!note] The cluster's OIDC provider
> 
> We have seen this OIDC provider in [[Chapter6-Notes#Cluster's OIDC issuer for IRSA]].

Now we understand at a high level how IRSA works, next we look at what we need to configure so that a Pod can use IRSA.

# Using IRSA in your application

P. 199

# How to troubleshoot IAM issues on EKS

P. 203.