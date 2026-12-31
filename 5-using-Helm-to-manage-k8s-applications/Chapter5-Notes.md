# Understanding Helm <span class="tag"></span><!--tag: helm--> <span class="tag"></span><!--tag: kustomize-->

As you try and cope with complex applications where you have multiple components, several dependencies between those, and the need to deploy and update these components frequently, you need a package manager. Helm can be considered the package management tool for Kubernetes.

For example, you can install Prometheus with:

```
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
$ helm install stable/prometheus
```

There are some alternatives to Helm, namely `Kustomize`, which builds on layers of YAML while also creating a custom operator for your application to manage its life cycle.

The basic configuration item in Helm is the chart. It has a standard file and directory structure.

For example, you can create the structure with:

```shell
$ helm create mychart
mychart/
|- .helmignore
|- Chart.yaml # holds metadata about the chart you are packaging
|- values.yaml # stores any values used for the deployment
|- charts/ # store other charts your chart depends on
|- templates/ # holds actual manifest for the deployment of your application
```


# Deploying a sample app with Helm

Previously, we deployed the NGINX ingress controller using the `kubectl create -f` command.

If we want to install it using Helm, we perform the following tasks:

1.  Add the public stable repository to your Helm configuration

```
helm repo add nginx-stable https://helm.nginx.com/stable
```

2.  Refresh the repository information

```
helm repo update
```

3.  We can show the charts in the repository

```
helm search repo nginx-stable
```

4.  One of the charts will be `nginx-controller`, which can be installed with:

```
helm install my-release nginx-stable/nginx-ingress
```

5.  The chart release can be viewed using either of these commands

```
helm list
helm history my-release
```

6.  You can also view the resources using

```
kubectl api-resources --verbs=list -o name | xargs -n 1 kubectl get --show-kind -l app.kubernetes.io/instance=my-release --ignore-not-found -o name
```


# Creating, deploying, updating, and rolling back a Helm chart

p. 73

# Deleting  an application via the Helm command

p. 76