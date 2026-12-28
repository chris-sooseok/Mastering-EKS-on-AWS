# Building applications and pushing them to Amazon ECR

A Kubernetes Pod consists of at least one container. These containers are stored in a public or private repository and pulled by a worker node when it receives a Pod specification and needs to deploy a container. This chapter looks at how you can use AWS **Elastic Container Registry (ECR)** to securely store container images using multiple repositories and allow EKS to use them when it deploys Pods.

# Introducing Amazon ECR

In Chapter 1, we talked about the general structure of a container and how it uses a union filesystem to create a layered image. This image format has become the **Open Container Initiative (OCI)** image specification, and various open sources build tools such as Podman or BuildKit support this format.

ECR hosts multiple repositories that in turn host multiple versions of a container image (as well as other OCI-compliant artifacts) in the same way Docker Hub does, but **access is controlled through IAM** and repository controls that you control and are often used to host containers that contain private code or configurations.

```terraform
resource "aws_ecr_repository" "myapp" {
  name = "myapp"
  image_tag_mutability = "MUTABLE" # allows an image with an existing tag to upload, replacing the existing one
  image_scanning_configuration {
    scan_on_push = true # scan the image for basic vulnerabilities after it is uploaded
  }
}

output "repo-url" {
  value = aws_ecr_repository.myapp.repository_url
}
```

# Understanding repository authentication

## Accessing ECR private repositories

Access to private repositories is controlled through AWS IAM and repository permissions. If you are using the native AWS API, then you can use the standard Signature Version 4 signing process used by API clients such as the AWS CLI or the Python `boto3` library.

In this chapter, we will use **Docker commands to interact with the ECR repository**, so we **need to convert the AWS access and secret keys into something Docker will understand**:

```console
$ aws ecr get-login-password --region eu-central-1 | docker login --username AWS --password-stdin 1122334.dkr.ecr.eu-central-1.amazonaws.com/myapp
WARNING! Your password will be stored unencrypted in /home/ec2-user/.docker/config.json.
……
Login Succeeded
```

This now means Docker commands such as `docker pull` or `docker push` will have an authentication token that will allow them to interact with the ECR.

The following IAM policy is the default one used by EKS worker nodes to both access and pull images, as well as retrieve an authorization token (`GetAuthorizationToken` is the underlying API call the `get-login-password` command calls:

```yaml
{"Version": "2012-10-17",
 "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer",
        "ecr:GetAuthorizationToken"
      ],
      "Resource": "*"
    }
  ]
}
```

As well as the IAM permissions, every registry has the ability to apply individual policies. Typically, an IAM role such as the one shown previously is used to give broad access to the ECR service, and repository policies are used to restrict access to specific repositories. For example, the following Terraform resource adds a policy that would allow account `22334455` to push images to our repository:

```terraform
resource "aws_ecr_repository_policy" "apppolicy" {
  repository = aws_ecr_repository.myapp.name
  policy = <<EOF 
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowCrossAccountPush",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::22334455:root"
        },
        "Action": [
          "ecr:BatchCheckLayerAvailability",
          "ecr:CompleteLayerUpload",
          "ecr:InitiateLayerUpload",
          "ecr:PutImage",
          "ecr:UploadLayerPart"
        ]
      }
    ]
  } EOF
}
```

# Building and pushing a container image to ECR

We will use a simple Dockerfile that creates an image using a non-root user, installs the necessary libraries `pip` (in this case, FastAPI and Uvicorn), and then runs the server using the Docker `CMD` key:

```dockerfile
# Dockerfile
FROM python:3.9
RUN pip install --upgrade pip
RUN adduser worker
USER worker
WORKDIR /home/worker
ENV PATH="/home/worker/.local/bin:${PATH}"
COPY ./requirements.txt /home/worker/requirements.txt
RUN pip install --no-cache-dir --upgrade -r /home/worker/requirements.txt
COPY ./main.py /home/worker/main.py
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080", "--reload"]
```

We can then build and run the container using the following Docker commands:

```console
$ docker build -t myapi:0.0.1 .
$ docker run -p 8080:8080 --rm myapi:0.0.1
……
INFO: Uvicorn running on http://0.0.0.0:8080
INFO: Application startup complete.
```

Now that we have a working application, we can use the following commands to log in, tag, and push the image to our ECR repository:

```console
$ aws ecr get-login-password --region eu-central-1 | docker login --username AWS --password-stdin 1122334.dkr.ecr.eu-central-1.amazonaws.com/myapp
WARNING! Your password will be stored unencrypted in /home/ec2-user/.
docker/config.json.
……
$ docker tag myapi:0.0.1 1122334.dkr.ecr.eu-central-1.amazonaws.com/myapp:0.0.1
$ docker images
REPOSITORY TAG IMAGE ID CREATED SIZE
1122334.dkr.ecr.eu-central-1.amazonaws.com/
myapp 0.0.1 c163cea7a037 9 hours ago 1.01GB
$ docker push 1122334.dkr.ecr.eu-central-1.amazonaws.com/myapp:0.0.1
The push refers to repository [1122334.dkr.ecr.eu-central-1.amazonaws.com/myapp]
e6aadc5ffa3e: Pushed
……
54b354c15c5a: Pushed
0.0.1: digest: sha256:193687f5606a46e61634b1020edaea6e347281ea
ba8ff41d328371982a533efc size: 3264
```

If we go into the AWS console, we will be able to view the image in our repository. As we enabled `scan_on_push`, we will also get a view of any vulnerabilities that the basic scanning has detected. 

# Using advanced ECR features

## Pull-through-cache

## Cross-region replication

# Using an ECR image in your EKS cluster

EKS worker nodes can pull images from ECR as they should have the `AmazonEC2ContainerRegistryReadOnly` managed role applied to the worker nodes.

So, the only thing that needs to be done is to specify the full `<aws_account_id>.dkr.ecr.aws_region.amazonaws.com/<image-name>:<tag>` ECR path in your Kubernetes manifest or Helm chart.

In [[Chpater4-Notes#Deploying a Pod using a K8s Deployment]], we create a deployment that uses our `myapp` container and a `NodePort` service that exposes that service outside the cluster. The only real difference is in the Pod `spec`, we reference the fully qualified image name. For this, we create the deployment `ECR-image-deployment.yaml` file and the service `service.yaml` file.

As this is a NodePort service, we can get the IP address of the host the Pod is running on by running the following command:

```console
$ kubectl get pod <podname> -o jsonpath={.status.hostIP}
```