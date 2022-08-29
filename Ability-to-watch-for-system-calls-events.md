# Ability to watch for system calls events

Starting from v0.6, KubeArmor introduced the ability to explicitly monitor for system calls and alert based on rules set by the user. The system calls rules matching engine offers multiple options for our users to slice and dice system calls to obtain useful informations about their systems.

## How can I levrage this new functionality ?

Our users can set policies to alerts for system call based on many criterias such as:
- system call name
- system call source (binary or directory)
- system call target (binary or directory)

### Real example
In this example we want to watch for `unlink` and `chown` system calls that originates from any binary under `/bin` directory and impact any binary under `/usr/`


```
apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: kubearmor-syscall-demo
  namespace: default
spec:
  selector:
    matchLabels:
      container: ubuntu-1
  syscalls:
    matchPaths:
    - syscall:
      - unlink
      - chown
      path: /usr/
      recursive: true
      fromSource:
        - dir: /bin/
  action:
    Audit
```