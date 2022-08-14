# Deploying KubeArmor to protect un-orchestrated containerized workloads

KubeArmor already supports k8s-orchestrated workloads and provides[ KVMService](https://github.com/kubearmor/kvm-service) that allows orchestrating security policies to VMs for non-k8s environments.
With [PR 709](https://github.com/kubearmor/KubeArmor/pull/709) merged, KubeArmor will support standalone un-orchestrated containers (currently docker is tested). KubeArmor in this mode will support enforcement and observability in both the host and the containers running on it.

### How to run KubeArmor to enforce security policies on a container?

Note: Make sure that the container runtime (docker) is already running

Compile and start KubeArmor in systemd mode  
` make run-container`

Create an Apparmor profile for a given policy:  

**_container_securitypolicy.yaml_**
```text
apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: block-secrets-access
spec:
  severity: 10
  message: "a critical file was accessed"
  tags:
  - WARNING
  selector:
    matchLabels:
      kubearmor.io/container.name: homeassistant
  file:
    matchPaths:
    - path: /etc/passwd
    - path: /secret.txt
    - path: /credentials/password
  action:
    Block

```

Here notice the field `kubearmor.io/container.name: homeassistant`, here homeassistant is the container name to which we want to apply the policy.
To apply the policy run:
`karmor vm policy add container_securitypolicy.yaml`

This will create an apparmor profile at `/etc/apparmor.d/` with the name `kubearmor_<containername>` (kubearmor_homeassistant here) and will load the profile to apparmor.
 
### Apply the apparmor profile to the desired container
To run a container with KubeArmor enforcement using the apparmor profile kubearmor_homeassistant, pass `--security-opts apparmor=kubearmor_homeassistant` with the `docker run` command or if using docker-compose add:`security_opts: apparmor=kubearmor_homeassistant` under the container name in the docker-compose.yaml.
