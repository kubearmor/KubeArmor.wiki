## Open Horizon

Open Horizon is a platform for managing the service software lifecycle of containerized workloads and related machine learning assets. It enables management of applications deployed to distributed webscale fleets of edge computing nodes and devices without requiring on-premise administrators. 

![image](https://github.com/kubearmor/KubeArmor/assets/23097199/91c855fd-5013-4667-abdd-96de163c8d89)


## KubeArmor
KubeArmor is a cloud-native runtime security enforcement system that restricts the behavior (such as process execution, file access, and networking operation) of containers and nodes (VMs) at the system level

KubeArmor cloud-native runtime security enforcement system 
KubeArmor operates on top of Linux Security Modules (LSMs) like AppArmor, BPF-LSM and SELinux which provides a kernel-level security enforcement. It uses eBPF based system monitoring for providing container aware logs for policy violations by monitoring the container’s processes operations.

KubeArmor (created and maintained by AccuKnox) can now protect these edge workloads. KubeArmor is a runtime security engine that can protect k8s-orchestrated, or pure containerized workloads as well as VM/Bare-Metal based workloads. 
LF Edge-led Open Horizon deploys the edge workloads in either containerized mode or k8s orchestrated mode. The Open Horizon Edge Agent operates directly on the host as a systemd process, or in a K8s cluster. 


# The biggest hurdle – Security
The most identified downside of edge computing is that it can increase attack vectors.

Data at the edge can be difficult to handle when it’s being collected from multiple sources that might not be as secure as a centralized systems. These devices often contains sensitive user data so it becomes more important to protect both the host edge node and the applications running on it.

Open Horizon addresses most of these security issues by following ways:

All participants are untrusted and must formally establish trust
Agents are autonomous and each of them has authority only for their node
Switchboards enable secure communication but can neither read nor write anything
Exchange relies on an external authn/authz mechanisms
All code and configuration is hashed and cryptographically signed
All participants are anonymous and known by the public keys and a node ID
Due to Open Horizon’s autonomous agents, a compromised node doesn’t affect the larger system. But even after all the above security measures, if a malevolent actor somehow gets control of an edge node, they will be able to access and execute anything they want on the node thus compromising the local agent.

Thus it becomes equally important to protect these independent agents too.

# KubeArmor x Open Horizon

KubeArmor running on the edge node provides visibility and protection for all the processes, files, or network operations in the containers as well as those running directly on the host. 
### Observability: KubeArmor can provide container-aware observability information about the operations happening: 
1) from Agent node to Management Hub (and vice-versa) 
2) between the containers and the agent edge node 
3) inside the containers running on the Agent node 
4) The nodes and containers in a K8s cluster 
### Enforcement: KubeArmor can be used to apply security postures at the kernel level (using LSMs like AppArmor, BPF-LSM). It can protect both the host and workloads running on it by enforcing either some predefined security policies or automatically generated least permissive security policies (using Discovery Engine). 
KubeArmor already supports k8s-orchestrated workloads and provides KVMService that allows orchestrating security policies to VMs for non-k8s environments. KubeArmor also supports standalone un-orchestrated containers. KubeArmor in this mode supports both enforcement and observability of the host and the containers running on it. 


# USE CASES

## Cryptojacking/Malware protection

## Edge application sandboxing (Zero Trust)

## File Integrity Monitoring/Protection

## noexec from /tmp/# 

