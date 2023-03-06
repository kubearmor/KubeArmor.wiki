### We start with a basic scenario: 

## 1. Service account token mounted but not used:


1. Service account token is mounted to this path by default: `/var/run/secrets/kubernetes.io/serviceaccount`

2. Make changes in kubearmor with client-go to detect whether service account token is mounted or not, iterating over all containers.

![image](https://user-images.githubusercontent.com/23097199/223030767-6b4a9299-d92b-4e4d-b870-23c3909638d8.png)


3. If mounted, we check the summary from discovery-engine to see if it’s being used or not.

4. Based on that, we make structured data for it, and store it. Then allow Karmor CLI to fetch the data and display.

