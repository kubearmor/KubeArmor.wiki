## 1. Prerequisite for the deployment

- Set up AWS credentials on your system

  Follow the [Getting started with Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html "Getting started with Amazon EKS") guide

- Install `eksctl`

  Install eksctl on your local system
  ```
  curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
  sudo mv /tmp/eksctl /usr/local/bin
  eksctl version
  ```

# 2. Create EKS Cluster with BottleRocket

Follow the quickstart guide at [Using a Bottlerocket AMI with Amazon EKS](https://github.com/bottlerocket-os/bottlerocket/blob/develop/QUICKSTART-EKS.md)

```sh
eksctl create cluster -f ./bottlerocket.yaml
```

## 3. Deploying KubeArmor

- Follow the [deployment guide](../../getting-started/deployment_guide.md) to install KubeArmor in the cluster.

## Misc

- EKS Node
![image](https://user-images.githubusercontent.com/47106543/178899494-2154f959-8123-48b8-aa9e-27c5960a7764.png)
```sh
~$ kubectl get nodes -owide
NAME                             STATUS   ROLES    AGE     VERSION               INTERNAL-IP      EXTERNAL-IP    OS-IMAGE                               KERNEL-VERSION   CONTAINER-RUNTIME
ip-192-168-18-137.ec2.internal   Ready    <none>   9m57s   v1.22.9-eks-0857b39   192.168.18.137   3.238.78.182   Bottlerocket OS 1.8.0 (aws-k8s-1.22)   5.10.118         containerd://1.6.6+bottlerocket
```

- `karmor install`
![image](https://user-images.githubusercontent.com/47106543/178899960-972e08ef-50ce-459f-9ebe-7c07759b1efd.png)
![image](https://user-images.githubusercontent.com/47106543/178900181-7f5f787e-102f-45bb-98d2-6891e2d508ce.png)



