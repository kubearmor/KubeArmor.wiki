# Support for BPF-LSM for policy enforcement
KubeArmor today leverages LSMs such as AppArmor, SELinux for policy enforcement. With v0.5, Kubearmor now integrates with BPF-LSM for pod/container based policy enforcement as well. [BPF-LSM](https://docs.kernel.org/bpf/prog_lsm.html) is a new LSM ([Linux Security Modules](https://github.com/kubearmor/KubeArmor/wiki/Introduction-to-Linux-Security-Modules-(LSMs))) that is introduced in the newer kernels (kernel version > 5.7). BPF-LSM allows Kubearmor to attach bpf-bytecode at LSM hooks. This changes everything, since now with bpf-bytecode kubearmor has access to much richer information/kernel context and it does not have to work within the constraints of SELinux and AppArmor policy language.

### Is their any change in the KubeArmorPolicy construct for BPF-LSM?
No. The [existing constructs](https://github.com/kubearmor/KubeArmor/blob/main/getting-started/security_policy_specification.md) work as it is. This means for the user, there is no change in the way policies have to be specified.

### What platforms support BPF-LSM?
* Most the managed cloud platforms are already leveraging latest kernel images in their latest OS images. Detailed information could be found [here](https://github.com/nyrahul/linux-kernel-configs#lsm-support).
* Latest images of GKE COS (in [rapid release channel](https://cloud.google.com/kubernetes-engine/docs/concepts/release-channels#what_channel_should_i_use))
* [AWS Bottlerocket](https://aws.amazon.com/bottlerocket/)
* Latest images of [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/). _Note: The default Amazon Linux 2 is still at kernel version 5.4 and hence bpf-lsm cannot be used with it._

In fact in most of the latest kernels, the bpf-lsm config is enabled by default.

Relevant Issues/PRs: [#484](https://github.com/kubearmor/KubeArmor/issues/484), [#741](https://github.com/kubearmor/KubeArmor/pull/741)

### What happens if the OS image supports both AppArmor and BPF-LSM? What will be used for policy enforcement?
If BPF-LSM is available, that takes priority by default. Note that BPF-LSM is a [stackable LSM](https://github.com/kubearmor/KubeArmor/wiki/Introduction-to-Linux-Security-Modules-(LSMs)#stackable-vs-non-stackable-lsms) (unlike AppArmor, SELinux) which means it can be enabled with existing non-stackable LSMs such as AppArmor/SELinux. Thus if for some reason the bpf-lsm enforcer fails, the AppArmor enforcer will be automatically used underneath the hood.

# Support for AWS Bottlerocket 🚀 and AWS Amazon Linux 2 (latest image)

|   |   |
|---|---|
|![kubearmor-bottlerocket](https://user-images.githubusercontent.com/9133227/178934946-499cc536-f36a-4b8e-a9c8-cbc950f80b92.png)| Bottlerocket is a security focussed Linux based Open Source OS from Amazon that is purpose built for container based workloads. The intention with Bottlerocket is to avoid installation of maintenance packages directly as part of host OS and install only bare-minimum host packages that are required to run the containers. Maintenance tools could in turn be installed as containers if necessary.|

### How does Kubearmor improves on top of Bottlerocket security?
Bottlerocket uses SELinux in enforcing mode for host-based security and for inter-container isolation. KubeArmor uses BPF-LSM to protect bottlerocket containers from within. For e.g., a k8s security access token that is mounted within the pod is accessible by default across all the containers. Kubearmor can restrict access to such token only for certain processes. Similarly kubearmor can be used to protect other sensitive information e.g., k8s secrets, x509 certs, within the container. Moreover, Kubearmor can restrict execution of certain binaries within the containers. The container images could get shipped with maintainance binaries which could be used only once in while or within a specific time window. Using kubearmor one can restrict the containers from execution of such binaries.
<img src="https://user-images.githubusercontent.com/9133227/178935956-5d4ab2ea-a8db-472e-84ae-38048766d7e7.png" width="1024">

### Want to try out AWS Bottlerocket with KubeArmor?
Here is the [quick start guide](https://github.com/kubearmor/KubeArmor/wiki/KubeArmor-Bottlerocket-OS-deployment-guide).

# KubeArmor Annotation Controller

KubeArmor depends upon AppArmor, SELinux and the underlying LSMs for security policy enforcement. In the context of k8s, such policies could be specified as annotations. Before v0.5, Kubearmor used to apply deployment patch to inject such annotations. This resulted in the deployment to be restarted. Furthermore, one cannot apply annotations to pods that are not started as part of deployments.

In v0.5, Kubearmor has started making use of k8s admission controller feature to inject annotations in the pod. This resolves the deployment restart issue as well as the annotations can now be applied to pods as well.

<img src="https://user-images.githubusercontent.com/9133227/178907616-58d19959-dd5c-4de2-96c8-40980401f769.png" width="512">

The detailed design document can be found [here](https://github.com/kubearmor/KubeArmor/wiki/Annotation-controller).

Relevant issues/PRs: [#360](https://github.com/kubearmor/KubeArmor/issues/360), [#687](https://github.com/kubearmor/KubeArmor/pull/687), [#655](https://github.com/kubearmor/KubeArmor/pull/655)

# Support for CRIO
KubeArmor directly interfaces with container runtimes to get metadata like container’s namespaces, image and so on. This metadata is then used for generating rich telemetry data and policy enforcement.

In the past, KubeArmor has supported Containerd and Docker and now with v0.5, KubeArmor will also support the CRI-O runtime. This has been made possible by leveraging the [CRI-API](https://github.com/kubernetes/cri-api). Also, if you have multiple container runtimes, you can now use the CRI_SOCKET environment var or the -criSocket flag with kubearmor for specifying one to use.

<img src="https://user-images.githubusercontent.com/9133227/178956254-521e042a-9428-42b7-82db-57b07877902d.png" width="512">

Relevant Issues/PRs: [#697](https://github.com/kubearmor/KubeArmor/pull/697)

# Support for Microsoft AKS
<img src="https://user-images.githubusercontent.com/9133227/178958512-d70b57d2-eaa1-4701-a191-c835d82782c2.png" width="128">

KubeArmor now support Microsoft AKS. Microsoft AKS default OS images support AppArmor and thus KubeArmor could be readily supported.

Relevant PRs: [#721](https://github.com/kubearmor/KubeArmor/pull/721)

# Network rules support for SELinux

Kubearmor [network based rules](https://github.com/kubearmor/KubeArmor/blob/main/getting-started/security_policy_specification.md#network) allows one to limit network communication to only certain processes. It is possible to enable/disable TCP/UDP/ICMP communication for certain processes only.

SELinux support was added as part of v0.4.4 but could not handle the [network based rules]. v0.5 adds support for network based rules.

# Improvement to kubearmor cli tool
[Kubearmor client tool](https://github.com/kubearmor/kubearmor-client) can be used to install, uninstall, watch alerts/telemetry, observe and discover kubearmor security policies. The client tool automatically identifies the underlying k8s/container platform and appropriates handles the deployment. The same client tool can be used across any deployment mode (viz, k8s, pure-containerized and VM/Bare-metal).

Kubearmor client tool was extended to support different filtering options based on process name, resource type, namespace, labels etc. This filtering implementation was handled by a LFX mentee and is documented [here](https://sach1n.medium.com/lfx-mentorship-and-me-5bda26594f63).
