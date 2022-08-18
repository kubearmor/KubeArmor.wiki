# Securing OpenHorizon Edge Workloads with KubeArmor 

## What is OpenHorizon?
[Open Horizon](https://www.lfedge.org/projects/openhorizon/) is a platform for managing the service software lifecycle of containerized workloads and related machine learning assets. It enables autonomous management of applications deployed to distributed webscale fleets of edge computing nodes and devices without requiring on-premise administrators.

## Threat Analysis for OpenHorizon


## How can KubeArmor help?
KubeArmor running on agent edge node is aware about all the processes, file or network operation in the containers as well as those running directly on the host.  

**Observability:** KubeArmor can provide container-aware observability information about the operations happening:
1) from Agent node to Management Hub (and vice-versa)  
2) between the containers and the agent edge node  
3) inside the containers running on the Agent node

**Enforcement:** KubeArmor can be used to apply security postures at the kernel-level (using LSMs like AppArmor, BPF-LSM). It can protect both the host and workloads running on it by enforcing either some predefined security policies or automatically generated least permissive security policies (using Discovery Engine).

KubeArmor already supports k8s-orchestrated workloads and provides[ KVMService](https://github.com/kubearmor/kvm-service) that allows orchestrating security policies to VMs for non-k8s environments.  
With v0.5.5 release, KubeArmor now supports standalone un-orchestrated containers. KubeArmor in this mode supports both enforcement and observability of the host and the containers running on it.

## KubeArmor on Open Horizon

> **Note**
> This guide assumes both the Open Horizon Management Hub and Agent VM are running Ubuntu 20.04.  
We will first need to install Open Horizon Management Hub and Agent node components. For that please follow the [Open Horizon setup](https://github.com/kubearmor/KubeArmor/wiki/Open-Horizon-setup) guide.

Now we will run KubeArmor as a systemd process on the Open Horizon Agent VM

## Installation KubeArmor, kArmor and Discovery Engine  

**KubeArmor Installation:**

1. Download the [latest release](https://github.com/kubearmor/KubeArmor/releases) of KubeArmor  

```
wget https://github.com/kubearmor/KubeArmor/releases/download/v0.5.5/kubearmor_0.5.5_linux-amd64.deb
```

2. Install KubeArmor 

```
sudo apt install ./kubearmor_0.5.5_linux-amd64.deb
```

3. Start KubeArmor

```
sudo systemctl start kubearmor
```

4. To check KubeArmor running status

```
sudo journalctl -u kubearmor -f
```



**kArmor Installation:**

> **Note** kArmor should already be installed by the above KubeArmor installation. Check installation using `karmor version`.  

If kArmor is not installed run:    

```
curl -sfL http://get.kubearmor.io/ | sudo sh -s -- -b /usr/local/bin
```

**Discovery Engine Installation:**

1. Download the [latest release](https://github.com/accuknox/discovery-engine/releases) of Discovery Engine  

```
wget https://github.com/accuknox/discovery-engine/releases/download/v0.6.3/knoxAutoPolicy_0.6.3_linux-amd64.deb
```

2. Install Discovery Engine 

```
sudo apt install ./knoxAutoPolicy_0.6.3_linux-amd64.deb
```

3. Start Discovery Engine  

```
sudo systemctl daemon-reload  
sudo systemctl start knoxAutoPolicy
```
4. To check Discovery Engine running status

```
sudo journalctl -u knoxAutopolicy -f
```

5. To see alerts on policy violation, run:

```
karmor log
```

5. Now, let’s apply a sample policy: *block-secrets-access.yaml* using:

```
karmor vm policy add block-secrets-access.yaml
```

<details>
<summary>block-secrets-access.yaml</summary>

```yaml
apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: block-certificates-access
spec:
  severity: 10
  message: "a critical file was accessed"
  tags:
  - WARNING
  selector:
    matchLabels:
      kubearmor.io/container.name: homeassistant
  process:
    matchPaths:
      - path: /usr/sbin/update-ca-certificates
  file:
    matchDirectories:
    - dir: /usr/share/ca-certificates/
      recursive: true
    - dir: /etc/ssl/
      recursive: true
  action:
    Block
```
</details>

Note: More predefined policies and auto-discovered policy can be found here: [https://github.com/kubearmor/openhorizon-demo/tree/main/Open-Horizon/policies](https://github.com/kubearmor/openhorizon-demo/tree/main/Open-Horizon/policies) 

Here notice the field `kubearmor.io/container.name: homeassistant` homeassistant is the container name to which we want to apply the policy.

<details>
<summary>`karmor log`</summary>

```yaml
HostName: knownymousagent-VirtualBox
NamespaceName: container_namespace
PodName: homeassistant
ContainerName: homeassistant
ContainerID: 77c3916a24f74915cd7d2eb51ff6a2425c3b4d6e72b805f735800d023d355338
Type: MatchedPolicy
PolicyName: block-certificates-access
Severity: 10
Message: a critical file was accessed
Source: /bin/bash
Resource: /usr/sbin/update-ca-certificates
Operation: Process
Action: Block
Data: syscall=SYS_EXECVE
Enforcer: AppArmor
Result: Permission denied
HostPID: 4922
HostPPID: 4912
PID: 116
PPID: 110
ParentProcessName: /bin/bash
ProcessName: /usr/sbin/update-ca-certificates
Tags: WARNING
```

<details>
<summary>Available filters</summary>

```
--logFilter <system|policy|all> - Filter to receive general system logs (system) or alerts on policy violation (policy) or both (all).
--logType <ContainerLog|HostLog> - Source of logs - ContainerLog: logs from containers or HostLog: logs from the host
--operation <Process|File|Network> - Type of logs based on process, file or network
--container - Specify container name to view container specific logs
```
</details>

</details>


This will create an apparmor profile at `/etc/apparmor.d/` with the name `kubearmor_<containername>` (kubearmor_homeassistant here) and will load the profile to apparmor.
 
### Apply the apparmor profile to the desired container
To run a container with KubeArmor enforcement using the apparmor profile kubearmor_homeassistant, pass `--security-opts apparmor=kubearmor_homeassistant` with the `docker run` command or if using docker-compose add:`security_opts: apparmor=kubearmor_homeassistant` under the container name in the docker-compose.yaml.

## Auto discover least permissive security policy
`karmor discover` tool can be used to automatically generate security policies. The output of the command can be redirected to a yaml file `karmor discover > discovered_policy.yaml`. This yaml file can then be applied to KubeArmor to provide least permissive security posture for both the Host and Containers running on it.  

To apply security policy `discovered_policy.yaml`  

```
karmor vm policy add discovered_policy.yaml
```
> **Note**: Host security policies are identified by `kind: KubeArmorHostPolicy` and Container security policies have `kind: KubeArmorPolicy`. 

## accuknox summary

To check the internal functioning of the containers and the Host, we have command line utility option 
```
accuknox summary
```  
It displays information about the processes running, file accesses and network connections made in both the containers and the Host. This information can then be used to apply predefined security policies.

