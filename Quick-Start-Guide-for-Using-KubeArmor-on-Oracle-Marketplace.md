
This guide will help you get started with KubeArmor from the Oracle Marketplace. Follow these steps to find, install, and start using our product. If you have any questions feel free to connect with [KubeArmor community on slack](https://join.slack.com/t/kubearmor/shared_invite/zt-2bhlgoxw1-WTLMm_ica8PIhhNBNr2GfA).


KubeArmor support OKE, bringing it’s functionality and integration capabilities. For a more detailed explanation of this support, check out [this post](https://github.com/kubearmor/KubeArmor/wiki/KubeArmor-support-for-Oracle-Container-Engine-for-Kubernetes-(OKE)). 

## Step 1: Find KubeArmor on Oracle Marketplace
1. Go to [Oracle Marketplace Applications](https://cloud.oracle.com/marketplace/application).
2. In the search bar, type “kubearmor” and press Enter.
3. Find KubeArmor in the search results and click on it to view the product details.

![Screenshot 2024-04-29 at 10-41-55 All Applications Oracle Cloud Infrastructure](https://github.com/kubearmor/KubeArmor/assets/81104646/3e97a471-afc6-4f5a-8392-93b993df78a1)


## Step 2: Get the Package 
1. Click the "Export Package" button on the product details page.
2. Export the package to an existing or new reposirtory.

![Screenshot 2024-04-29 at 11-30-52 Marketplace Oracle Cloud Infrastructure](https://github.com/kubearmor/KubeArmor/assets/81104646/f9c60b48-591c-426b-bb5b-a03b553daf32)


## Step 3: Configure and Install KubeArmor
1. After exporting, you'll need to configure the Helm chart to reference the images from the target repository where the package was exported.
2. lets take a look at helm configurations of the KubeArmor helm chart to understand how the images are referenced.
```
oci_meta:
  # oci registry "<host/namespace>"
  repo: <ocir host/ tenant namespace>
  # repositories
  images:
    #after rendering the image will be parsed as "repo/image:tag"
    kubearmor:
      image: kubearmor
      tag: v1.3.2
    kubearmorInit:
      image: kubearmor-init
      tag: v1.3.2
    kubearmorRelay:
      image: kubearmor-relay-server
      tag: v1.2.1
    kubearmorController:
      image: kubearmor-controller
      tag: v1.3.2
    kubearmorSnitch:
      image: kubearmor-snitch
      tag: v1.3.2
    kubearmorOperator:
      image: kubearmor-operator
      tag: v1.3.2
    kubeRbacProxy:
      image: kube-rbac-proxy
      tag: v0.15.0
```

3. To ensure you're referencing the correct image from the target repository, use the appropriate tag. For instance, if you imported the package into the “test-kubearmor” repository, the exported images will have a unique tag with a <image-name>-<version> suffix.

```
test-kubearmor (Private)
test-kubearmor:1.3.2
test-kubearmor:F47G5-pe2pq1ent5hi-xxx-kubearmor-operator-v1.3.2
test-kubearmor:IZZva-pe2pq1ent5hi-xxx-kubearmor-init-v1.3.2
test-kubearmor:JdCvI-pe2pq1ent5hi-xxx-kubearmor-controller-v1.3.2
test-kubearmor:RCpw8-pe2pq1ent5hi-xxx-kubearmor-v1.3.2
test-kubearmor:TrZxK-pe2pq1ent5hi-xxx-kubearmor-snitch-v1.3.2
test-kubearmor:WzucV-pe2pq1ent5hi-xxx-kubearmor-relay-server-v1.2.1
test-kubearmor:uXcpz-pe2pq1ent5hi-xxx-kube-rbac-proxy-v0.15.0
```
To reference the correct image for an application or microservice, match the tag with the suffix containing the application name and its tag. For example, to reference the image:

For example to reference the image:
```
kubearmorInit:
      image: kubearmor-init
      tag: v1.3.2
```
the complete image reference would be test-kubearmor:IZZva-pe2pq1ent5hi-xxx-kubearmor-init-v1.3.2.

Thus, the final Helm installation command will look like this:

```
helm install kubearmor oci://<ocir host>/test-kubearmor --version 1.3.2 \
--set oci_meta.repo="<ocir host>/<
--set oci_meta.images.kubearmor.
--set oci_meta.images.kubearmor.tag=
--set oci_meta.images.kubearmorInit.
  --set oci_meta.images.kubearmorInit.
  ....
```

After Installing KubeArmor using helm, ensure all the applications and containers are up and running.
```
Kubectl get pods -n <release-namespace> 
NAME                                        READY   STATUS    RESTARTS      AGE
kubearmor-operator-6b458f9779-764p6         1/1     Running   3 (46h ago)   12d
kubearmor-relay-5b5458dfd8-jvpq6            1/1     Running   3 (46h ago)   12d
kubearmor-controller-647bd659d4-rh594       2/2     Running   4 (46h ago)   2d
kubearmor-bpf-containerd-98c2c-glrff   1/1     Running   3 (46h ago)   12d
```
## Step 5: Start Using the Product
1. After Installing KubeArmor.
2. Explore the KubeArmor security policies and familiarize yourself with the features. 
Check out the sample policies provided here with [getting started guide](https://github.com/kubearmor/KubeArmor/blob/main/getting-started/deployment_guide.md)


## Step 6: Get Support and Troubleshooting
1. If you encounter issues or have questions, reach out to KubeArmor community at slack.
2. Review our [FAQs and Documentation](https://github.com/kubearmor/KubeArmor/tree/main?tab=readme-ov-file#documentation-notebook) for common questions and solutions.