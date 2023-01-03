## Install KubeArmor with Discovery-Engine and sdran-in-a-box(RiaB)
### A. Install KubeArmor
#### Download and Install karmor cli-tool
```
curl -sfL http://get.kubearmor.io/ | sudo sh -s -- -b /usr/local/bin
```
#### Install KubeArmor
```
karmor install
```
### B. Install Discovery-Engine
```
kubectl apply -f https://raw.githubusercontent.com/accuknox/discovery-engine/dev/deployments/k8s/deployment.yaml
```

### C. Install sdran-in-a-box (Riab)
#### Clone RiaB git repository
```
git clone https://github.com/onosproject/sdran-in-a-box && cd sdran-in-a-box
```
#### Deploy CU-CP and OAI nFAPI emulator
```
sdran-in-a-box$ make oai
```

### Verify the Installation
```
kubectl get pods -A
```
<details>
	<summary>Output</summary>
	
```
NAMESPACE         NAME                                              READY   STATUS    RESTARTS   AGE
accuknox-agents   discovery-engine-6665599668-25dq5                 1/1     Running   0          3d4h
kube-system       atomix-controller-6989fbdbf-jxcpz                 1/1     Running   0          3d4h
kube-system       atomix-raft-storage-controller-746fbdb557-vjq9c   1/1     Running   0          3d4h
kube-system       calico-kube-controllers-59466bfc9b-p4mxb          1/1     Running   0          6d5h
kube-system       calico-node-gf8vq                                 1/1     Running   0          6d5h
kube-system       coredns-bbb7d66cd-sff96                           1/1     Running   0          6d5h
kube-system       dns-autoscaler-6f895b87bc-ppbzn                   1/1     Running   0          6d5h
kube-system       kube-apiserver-node1                              1/1     Running   0          6d5h
kube-system       kube-controller-manager-node1                     1/1     Running   0          6d5h
kube-system       kube-multus-ds-amd64-g4sw5                        1/1     Running   0          6d5h
kube-system       kube-proxy-8srkp                                  1/1     Running   0          6d5h
kube-system       kube-scheduler-node1                              1/1     Running   0          6d5h
kube-system       kubearmor-annotation-manager-5c9469c4b9-cms8n     2/2     Running   0          6d3h
kube-system       kubearmor-host-policy-manager-f44dbc8b9-wlqkn     2/2     Running   0          6d3h
kube-system       kubearmor-policy-manager-fdb77c666-ckts7          2/2     Running   0          6d3h
kube-system       kubearmor-relay-645667c695-b7pm6                  1/1     Running   0          6d3h
kube-system       kubearmor-rj4g2                                   1/1     Running   0          6d3h
kube-system       nodelocaldns-vz72k                                1/1     Running   0          6d5h
kube-system       onos-operator-app-78f8f6b998-wwsmt                1/1     Running   0          3d4h
kube-system       onos-operator-topo-68c49f7d9-j5bnz                1/1     Running   0          3d4h
riab              oai-enb-cu-0                                      1/1     Running   0          3d4h
riab              oai-enb-du-0                                      1/1     Running   0          3d4h
riab              oai-ue-0                                          1/1     Running   0          3d4h
riab              onos-a1t-77954946fc-gjhhc                         2/2     Running   0          3d4h
riab              onos-cli-777458fb59-7cx7m                         1/1     Running   0          3d4h
riab              onos-config-5cf5d77449-9wvd9                      4/4     Running   0          3d4h
riab              onos-consensus-store-0                            1/1     Running   0          3d4h
riab              onos-e2t-7c99fd6544-lbmfs                         3/3     Running   0          3d4h
riab              onos-kpimon-59466bf6d-jkv2j                       2/2     Running   0          3d4h
riab              onos-pci-7fd57b67d9-jrftv                         2/2     Running   0          3d4h
riab              onos-topo-56df7985d6-bd2sc                        3/3     Running   0          3d4h
riab              onos-uenib-6c8c644f54-w5jkt                       3/3     Running   0          3d4h
riab              ran-simulator-7875695894-bfdzd                    1/1     Running   0          3d4h
```
</details>


## Workload Discovery
Now we can see that all the pods in riab namespace are discovered and armored up by the KubeArmor and initially no policy has been applied to any of the pod.
```
karmor probe
```
<details>
	<summary>Output</summary>

```
	Armored Up pods : 
+-----------------+-------------------------------------------------+---------------------------+
|    NAMESPACE    |                      NAME                       |          POLICY           |
+-----------------+-------------------------------------------------+---------------------------+
| accuknox-agents | discovery-engine-6665599668-25dq5               |                           |
+-----------------+-------------------------------------------------+---------------------------+
| kube-system     | atomix-controller-6989fbdbf-jxcpz               |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | atomix-raft-storage-controller-746fbdb557-vjq9c |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-operator-app-78f8f6b998-wwsmt              |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-operator-topo-68c49f7d9-j5bnz              |                           |
+-----------------+-------------------------------------------------+---------------------------+
| riab            | oai-enb-cu-0                                    |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | oai-enb-du-0                                    |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | oai-ue-0                                        |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-a1t-77954946fc-gjhhc                       |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-cli-777458fb59-7cx7m                       |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-config-5cf5d77449-9wvd9                    |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-consensus-store-0                          |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-e2t-7c99fd6544-lbmfs                       |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-kpimon-59466bf6d-jkv2j                     |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-pci-7fd57b67d9-jrftv                       |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-topo-56df7985d6-bd2sc                      |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | onos-uenib-6c8c644f54-w5jkt                     |                           |
+                 +-------------------------------------------------+---------------------------+
|                 | ran-simulator-7875695894-bfdzd                  |                           |
+-----------------+-------------------------------------------------+---------------------------+
```
</details>

## Observability, show container behaviour observed by the KubeArmor

It will show the Observed behavior of the workloads in the `riab` namespace at the pod-level.
```
karmor summary -n riab
```

### Observe kpimon application behaviour
  ```
   karmor summary -n riab --container onos-kpimon --agg
   ```
   Check the monitoring results stored by the kpimon xApp.
   ```
   make test-kpimon
   ```
  kpimon xApp `onos-kpimon` collects KPIs reported by E2 nodes connected to `onos-e2t`. The kpimon xApplication works as:
   - It  makes a subscription with E2 nodes connected to onos-e2t through `onos-topo` subsystem
    
-  After successful subscription it sets report interval and granularity period which are the monitoring interval parameters
    
-  Then each E2 node starts sending indication messages periodically to report KPIs to `onos-kpimon`
    
- kpimon decodes each indication message that has KPI monitoring reports and store them to both KPIMON local store, or `onos-uenib`

- A user can check the stored monitoring results through `onos-cli`,
 `$ onos kpimon list metrics`

 Observe the kpimon xApp behavior now and the entire execution flow described above can be seen in summarized observability data. 
   ```
   karmor summary -n riab --container onos-kpimon
   ```
 

## Recommended policy based on frameworks MITRE, NIST, CIS, etc
```
karmor recommend -n riab
```
It will show recommended policies for each workload in the `riab` namespace.

The recommended policies for a particular container workload can be generated by executing the command:
  ```
  karmor recommend -n <namespace> --image <image-name>
  ```
  i.e.
  recommended policies for the `onos-kpimon v0.4.4` can be generated as:
  ```
  karmor recommend -n riab --image=onosproject/onos-kpimon:v0.4.4
  ```
## Auto-discover security policies based on observed behaviour

  ### 1. KubeArmor Security Policies
  Save auto-discovered KubeArmor security policies, we'll apply these policies later in upcoming section. 
  ```
  karmor discover -n riab -f yaml > ~/riab-discovered-policies.yaml
   ```
  
  ### 2. KubeArmor Security policies with network rules
  ```
  karmor discover -n riab --network -f yaml
  ```
 ### 3. Kubernetes Network Policies
  ```
  karmor discover -n riab -p NetworkPolicy -f yaml
  ```
## Applying Security Policy
  
### Apply auto-discovered security policies 
  ```
  karmor apply -f ~/riab-discovered-policies.yaml
  ```   

## Observe KubeArmor Telemetry logs/Alerts

### In a separate tab run command
  ```
  karmor log --namespace riab --operation File --container onos-topo
  ```
  The `Alert` generated by KubeArmor, in case of policy violation (next section) will appear here.
## Simulate policy violation
- The auto-discovered policy for the `onos-topo` will be similar to:
	 ```yaml
	 apiVersion: security.kubearmor.com/v1
	kind: KubeArmorPolicy
	metadata:
	  name: autopol-system-1100549701
	  namespace: riab
	spec:
	  action: Allow
	  file:
	    matchDirectories:
	    - dir: /lib/x86_64-linux-gnu/
	      recursive: true
	    matchPaths:
	    - path: /etc/onos/certs/tls.cacrt
	    - path: /etc/onos/certs/tls.crt
	    - path: /etc/onos/certs/tls.key
	  process:
	    matchPaths:
	    - path: /usr/local/bin/onos-topo
	  selector:
	    matchLabels:
	      name: onos-topo
	  severity: 1

	 ```

- Let's try to access `/etc/onos/certs/tls.key` by exec into the pod `onos-topo`
	```
	POD_NAME=$(kubectl get pods -n riab -l "app.kubernetes.io/name=onos-topo" -o jsonpath='{.items[0].metadata.name}') && kubectl -n riab exec -it $POD_NAME -- sh -c "cat /etc/onos/certs/tls.key"
	```
- As per the applied policy the binary `/bin/cat` is not allowed at runtime, and as per the `default posture` configuration (by dafault it's `Audit`) for container workloads in KubeArmor  it will be either audited or blocked.

-   We'll see that `/etc/onos/certs/tls.key` file can be accessed by the `/bin/cat` as current default posture is `Audit` but KubeArmor will generate an `Alert` for this access because as per the security policy this access is not allowed. 
    ```yaml
	== Alert / 2023-01-02 04:17:11.373290 ==    
	ClusterName: default                        
	HostName: sd-ran-vm                         
	NamespaceName: riab                         
	PodName: onos-topo-56df7985d6-bd2sc         
	Labels: app=onos,app.kubernetes.io/instance=sd-ran,app.kubernetes.io/name=onos-topo,name=onos-topo,resource=onos-topo,type=topo
	ContainerName: onos-topo                    
	ContainerID: e7d15a69329ed212cd223ccc1fb20ae5c042575862b5421a296f46afe475c1cb           
	ContainerImage: docker.io/onosproject/onos-topo:v0.9.5@sha256:a0993017b0e5a8143e9a1a3b047e07c0069bc4a17e783c3d25a0433ab77b814f
	Type: MatchedPolicy                         
	PolicyName: DefaultPosture                  
	Source: /bin/cat /etc/onos/certs/tls.key    
	Resource: /etc/onos/certs/tls.key           
	Operation: File                             
	Action: Audit                               
	Data: syscall=SYS_OPEN flags=O_RDONLY       
	Enforcer: eBPF Monitor                      
	Result: Passed                              
	HostPID: 3037475                       
	HostPPID: 3037480                       
	PID: 81                                     
	PPID: 3.03748e+06                           
	ProcessName: /bin/busybox                   
	UID: 65534 
    ```
