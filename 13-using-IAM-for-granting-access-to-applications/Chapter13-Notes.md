# Understanding IRSA (IAM Role for Service Accounts)

Firstly, let's look at how IAM role assignment works for standard EC2 instances. In AWS IAM, roles are used to allocate permissions (using one or more policies). A role can be assigned to an EC2 instance using an **instance profile**, which is simply a container for the IAM role that's attached to a specific EC2 instance.

![EC2 role assignment](images/Screenshot-2026-12-20-at-11.27.47-PM.png)

When an EC2 instance is created and assigned a role, the AWS platform will automatically create an instance profile. When that instance boots up, it will make a network call to the **instance medadat service (IMDS)**, which runs in the VPC at the well-kown address, `169.254.169.254`, and query what (if any) instance profile (or role) is assigned to that instance. If one has been assigned, it can retrieve the access credentials, an example of which is shown next.  These credentials consist of the access and secret keys, which are used for all AWS API calls and identify the role and therefore the permissions granted to the role:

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

## Introducing IMDSv2

As discussed, the instance profile information is retrieved through **the EC2 IMDS**, which runs at address `169.254.169.254` in every VPC. This service is critical to the operation of EC2 instances and should not be blocked for the worker nodes, but it should be restricted for Pods. IMDSv1 doesn't allow any restrictions on who can use it.

The IMDSv2 metadata service uses the TTL hop count in the IPv4/IPv6 packet to allow requests. By default, it is set to 1, which means requests can only come directly from the EC2. Any Pods running on the host will increment the hop count to 2 (as they use the bridge network inside the hops), which prevents them from using the IMDSv2 service directly and retrieving host instance profile credentials.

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

> [!note] IMDS and Pods
> 
> By default, a pod can call IMDS and get the node's credentials. That's exactly the security problem this section points out.
> 
> If a pod has no **IRSA** or **Pod Identity**, and IMDS is reachable from it, the AWS SDK in the pod eventually fallsaback to IMDS and gets the node's IAM role crendentials. The pod then has every permissions the node has.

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


# Using IRSA in your application

Refer to the book from page 199.