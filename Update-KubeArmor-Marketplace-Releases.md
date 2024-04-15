# Table of Contents:
1. [RedHat](#redhat)

*   [Update Operator Bundle](#update-operator-bundle)
*   [Test Operator](#test-the-operator)
*   [Publish Operator](#publish-the-operator)

2. [AWS](#aws)

*   [Update The Listing](#update-the-listing)

3. [Oracle](#oracle) [TBD]

4. [Digital Ocean](#digital-ocean) [TBD]

## Redhat

### Update Operator Bundle

**key parts of the bundle spec:**

[alm examples](https://github.com/redhat-openshift-ecosystem/certified-operators/blob/bdfb0f8b40a7ef717d620fd883d6cc9d6b86abe3/operators/kubearmor-operator-certified/1.3.2/manifests/kubearmor-operator-certified.clusterserviceversion.yaml#L5):
provide an example of the CR (`kubearmorconfig`) expected to be created by the user to configure the KubeArmor deployment.

[crdSpec](https://github.com/redhat-openshift-ecosystem/certified-operators/blob/bdfb0f8b40a7ef717d620fd883d6cc9d6b86abe3/operators/kubearmor-operator-certified/1.3.2/manifests/kubearmor-operator-certified.clusterserviceversion.yaml#L59): specification of the Custom Resource that operator provides, use `specDescriptors` field to provide the short description of the fields supported by the CR for user's understanding.

[description](https://github.com/redhat-openshift-ecosystem/certified-operators/blob/bdfb0f8b40a7ef717d620fd883d6cc9d6b86abe3/operators/kubearmor-operator-certified/1.3.2/manifests/kubearmor-operator-certified.clusterserviceversion.yaml#L93): self explanatory field that is used for long description of the operator.

[permissions](https://github.com/redhat-openshift-ecosystem/certified-operators/blob/bdfb0f8b40a7ef717d620fd883d6cc9d6b86abe3/operators/kubearmor-operator-certified/1.3.2/manifests/kubearmor-operator-certified.clusterserviceversion.yaml#L193): rbac permissions required by the operator and the operands that are being deployed by the operator itself.

[related images](https://github.com/redhat-openshift-ecosystem/certified-operators/blob/bdfb0f8b40a7ef717d620fd883d6cc9d6b86abe3/operators/kubearmor-operator-certified/1.3.2/manifests/kubearmor-operator-certified.clusterserviceversion.yaml#L462-L473): container images that operator deploys as part of KubeArmor application.

[version](https://github.com/redhat-openshift-ecosystem/certified-operators/blob/bdfb0f8b40a7ef717d620fd883d6cc9d6b86abe3/operators/kubearmor-operator-certified/1.3.2/manifests/kubearmor-operator-certified.clusterserviceversion.yaml#L488): operator version.

**Note**: Update the sha digest of all the images referenced in the operator.

### Test the Operator

test and validate operator preferably using an OpenShift environment, apart from functionality test integration test can be performed to test the operator bundle, please check [integration testing using OLM](https://developers.redhat.com/blog/2021/01/18/operator-integration-testing-for-operator-lifecycle-manager)

### Publish the operator

Create a new version (directory) with updated operator bundle and raise a PR to the upstream repo https://github.com/kubearmor/certified-operators/tree/main/operators/kubearmor-operator-certified.

## AWS

**Prerequisites:**

Access to the AWS marketplace portal https://aws.amazon.com/marketplace/login
Setup and configure AWS CLI https://aws.amazon.com/cli/


### Update the Listing

On aws marketplace management portal, select KubeArmor under the server category of products. And add a new version of the KubeArmor.
Once chosen this option, follow the instructions in the subsequent window. Update Listing with Helm and EKS add-on delivery method added and update the image or Helm chart references wherever prompted to create a new listing.

![image1](https://github.com/kubearmor/KubeArmor/assets/81104646/ceeb88d0-f084-4517-b541-b83ad0079539)

## Oracle [TBD]
## Digital Ocean [TBD]