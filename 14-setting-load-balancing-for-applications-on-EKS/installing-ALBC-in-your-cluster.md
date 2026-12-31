# Installing the ALBC in your cluster

The following steps should be followed in order to successfully install the ALBC:

1.  The first thing you need to do is make sure your VPC is set up correctly so that, if you want to create an internal or external ELB, it is deployed into the right subnets. You do this by tagging `...elb` into your subnets and setting `Value` to `1`.

```shell
$ aws ec2 create-tags --resources "subnetid-12" --tags Key=kubernetes.io/role/elb, Value=1 # tagging public subnet into the subnet

$ aws ec2 describe-subnets --subnet-ids subnetid-12 --query 'Subnets[].Tags[]'
[{
  "Value": "myipv4cluster", 
  "Key": "eksctl.cluster.k8s.io/v1alpha1/cluster-name"
},
………
{
  "Value": "1",
  "Key": "kubernetes.io/role/elb"
]
```

> [!question] why do commands for tagging subnets belong to aws ec2?
> 
> **History**: EC2 came first. VPC was added later, in 2009, as a networking feature of EC2, so its API was built into EC2. That never changed, so almost every VPC networking resource is still managed through `aws ec2`.
> 
> | Resource | Example command |
> | --- | --- |
> | VPC | `aws ec2 create-vpc` |
> | Subnet | `aws ec2 create-subnet` |
> | Route table | `aws ec2 create-route-table` |
> | Internet gateway / NAT gateway | `aws ec2 create-internet-gateway` / `create-nat-gateway` |
> | Security group | `aws ec2 create-security-group` |
> | ENI | `aws ec2 create-network-interface` |
> | Transit Gateway | `aws ec2 create-transit-gateway` |
> 
> `aws ec2 create-tags` is the one command that tags any EC2-API resource: instances, volumnes, subnets, security groups and so on.

2.  Now you have tagged all your subnets, we can deploy the controller to your cluster. We will use `ekscal` and Helm. The next thing we need to do is create **a role** and **service account** for the controller to use:

```shell
## creating a policy file for the controller role
$ curl -o iam-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.4.5/docs/install/iam_policy.json

## creating the policy
$ aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam-policy.json
{ "Policy": {
  "PolicyName": "AWSLoadBalancerControllerIAMPolicy",
  "Arn": "arn:aws:iam::112233:policy/AWSLoadBalancerControllerIAMPolicy",
……….}}
```

3.  Now we have the policy, we can create the service account using the `Arn` that was provided in the previous command:

```shell
$ eksctl create iamserviceaccount --cluster myipv4cluster --namespace kube-system --name aws-load-balancer-controller --attach-policy-arn arn:aws:iam::112233:policy/AWSLoadBalancerControllerIAMPolicy --override-existing- serviceaccounts --approve
………
2022-12-12 18:46:51 [i] created serviceaccount "kube-
system/aws-load-balancer-controller"
```

> [!question] Where is the role being created?
> 
> eksctl creates the role for your in step 3.
> 
> `eksctl create iamserviceaccount` does:
> 
> 1.  It creates an IAM role, through a CloudFormation stack, with a turst policy for the cluster's OIDC provider. The trust policy only lets `system:serviceaccount:kube-system:aws-load-balancer-controller` assume the role.
> 2.  It attaches your policy to that role.
> 3.  It creates the Kubernetes service account with the annotation `eks.amazonaws.com/role-arn:<thew new role's ARN>`
> 
> So the chain is still **policy → role → service account**.
> 
> These are the same IRSA (IAM Roles for Service Accounts) steps you saw in [[Chapter13-Notes]].

4.  Now we have the service account created, we can deploy the controller and use the Kubernetes service account we just created. To do this, we use the following Helm commands with the service account created in the previous steps:

```shell
$ helm repo add eks https://aws.github.io/eks-charts
$ helm repo update
Hang tight while we grab the latest from your chart
repositories...
...Successfully got an update from the "eks" chart
repository
….
Update Complete.

$ helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
--set clusterName=myipv4cluster \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set image.repository=602401143452.dkr.ecr.eu-central-1.amazonaws.com/amazon/aws-load-balancer-controller \
--set region=eu-central-1 \
--set vpcId=vpc-6575786587
```

> [!question] image.repository
> 
> *   AWS publishes EKS add-on images in **ECR in every Region**, for example the VPC CNI (`amazon-k8s-cni`), CoreDNS and kube-proxy.
> *   AWS allows **any account** to pull from these repositories. Your node role only needs normal ECR read permissions (`AmazonEC2ContainerRegistryReadOnly`)
> *   Newer versions of the Helm chart **default to** `public.ecr.aws/eks/aws-load-balancer-controller` (ECR Public), so you often don't need `--set image.repository` anymore.

5.  Next, we verify the deployment and version

```shell
$ kubectl get deployment -n kube-system aws-load-balancer-controller
NAME READY UP-TO-DATE AVAILABLE AGE
aws-load-balancer-controller 2/2 2 2 37s

$ kubectl describe deployment -n kube-system aws-load-balancer-controller | grep Image
Image: 602401143452.dkr.ecr.eu-central-1.amazonaws.com/amazon/aws-load-balancer-controller:v2.4.5
```

Now we have the controller deployed.