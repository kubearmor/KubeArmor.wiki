# Deploying KubeArmor to protect un-orchestrated containerized workloads

KubeArmor already supports k8s-orchestrated workloads and provides[ KVMService](https://github.com/kubearmor/kvm-service) that allows orchestrating security policies to VMs for non-k8s environments.
With [PR 709](https://github.com/kubearmor/KubeArmor/pull/709) merged, KubeArmor will support standalone un-orchestrated containers (currently docker is tested). KubeArmor in this mode will support enforcement and observability in both the host and the containers running on it.

### How to run KubeArmor to enforce security policies on a container?

Note: Make sure that the container runtime (docker) is already running

Compile and start KubeArmor
` make; sudo -E ./kubearmor -enableKubeArmorHostPolicy -enableKubeArmorPolicy -k8s=false -criSocket=unix:///var/run/docker.sock `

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
      container: mongo
  file:
    matchPaths:
    - path: /etc/passwd
    - path: /secret.txt
    - path: /credentials/password
  action:
    Block

```

Here notice the field `container: mongo`, here mongo is the container name to which we want to apply the policy.
To apply the policy run:
`karmor vm policy add container_securitypolicy.yaml`

This will create an apparmor profile at `/etc/apparmor.d/` with the name `kubearmor_<containername>` (kubearmor_mongo here) and will load the profile to apparmor.
 
### Apply the apparmor profile to the desired container
To run a container with KubeArmor enforcement using the apparmor profile kubearmor_mongo, pass `--security-opts apparmor=kubearmor_mongo` with the `docker run` command or if using docker-compose add:`security_opts: apparmor=kubearmor_mongo` under the container name in the docker-compose.yaml.
