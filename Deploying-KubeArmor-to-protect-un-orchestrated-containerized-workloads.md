# Deploying KubeArmor to protect un-orchestrated containerized workloads

KubeArmor already supports k8s-orchestrated workloads and provides[ KVMService](https://github.com/kubearmor/kvm-service) that allows orchestrating security policies to VMs for non-k8s environments.  
With v0.5.5 release, KubeArmor now supports standalone un-orchestrated containers. KubeArmor in this mode supports both enforcement and observability of the host and the containers running on it.

## KubeArmor on Open Horizon

> **Note**
> This guide assumes both the Open Horizon Management Hub and Agent VM are running Ubuntu 20.04.  
We will first need to install Open Horizon Management Hub and Agent node components. For that please follow the [Open Horizon setup](https://github.com/kubearmor/KubeArmor/wiki/Open-Horizon-setup) guide.


Now we will run KubeArmor as a systemd process on the Open Horizon Agent VM

## Download and Install KubeArmor and kArmor  

**KubeArmor Installation:**

1. Download the [latest release](https://github.com/kubearmor/KubeArmor/releases) of KubeArmor  

`wget https://github.com/kubearmor/KubeArmor/releases/download/v0.5.5/kubearmor_0.5.5_linux-amd64.deb`  

2. Install KubeArmor 

`sudo apt install ./kubearmor_0.5.5_linux-amd64.deb`

1. Start KubeArmor

`sudo systemctl start kubearmor`

1. To check KubeArmor running status

`sudo journalctl -u kubearmor -f`



**kArmor Installation:**

> **Note** kArmor should already be installed by the above KubeArmor installation. Check installation using `karmor version`.  

If kArmor is not installed run:    

`curl -sfL http://get.kubearmor.io/ | sudo sh -s -- -b /usr/local/bin`

Let’s apply a sample policy

```jsx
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

****block-secrets-access.yaml****

Note: More predefined policies and auto-discovered policy can be found here: [https://github.com/kubearmor/openhorizon-demo/tree/main/Open-Horizon/policies](https://github.com/kubearmor/openhorizon-demo/tree/main/Open-Horizon/policies) 

Here notice the field `kubearmor.io/container.name: homeassistant` homeassistant is the container name to which we want to apply the policy.
To apply the policy run:  
`karmor vm policy add block-secrets-access.yaml`

To check all the logs:

`karmor log —logFilter all`

Filters: 

```
--logFilter <system|policy|all> - Filter to receive general system logs (system) or alerts on policy violation (policy) or both (all).
--logType <ContainerLog|HostLog> - Source of logs - ContainerLog: logs from containers or HostLog: logs from the host
--operation <Process|File|Network> - Type of logs based on process, file or network
--container - Specify container name to view container specific logs
```

This will create an apparmor profile at `/etc/apparmor.d/` with the name `kubearmor_<containername>` (kubearmor_homeassistant here) and will load the profile to apparmor.
 
### Apply the apparmor profile to the desired container
To run a container with KubeArmor enforcement using the apparmor profile kubearmor_homeassistant, pass `--security-opts apparmor=kubearmor_homeassistant` with the `docker run` command or if using docker-compose add:`security_opts: apparmor=kubearmor_homeassistant` under the container name in the docker-compose.yaml.
