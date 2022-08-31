# Ability to watch for system calls events

Starting from v0.6, KubeArmor introduced the ability to explicitly monitor for system calls and alert based on rules set by the user. The system calls rules matching engine offers multiple options for our users to slice and dice system calls to obtain useful informations about their systems.

## How can I levrage this new functionality ?

Our users can set policies to alerts for system call based on many criterias such as:
- system call name
- system call source (binary or directory)
- system call target (binary or directory)

### Real life example
In this example we want to watch for file deletions via the `unlink` system calls that impacts any directory under `/home/`.

**KubeArmorPolicy:**
```
apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: audit-home-rmdir
  namespace: default
spec:
  severity: 3
  selector:
    matchLabels:
      container: ubuntu-1
  syscalls:
    matchPaths:
    - syscall:
      - rmdir
      path: /home/
      recursive: true
  action:
    Audit
```
**Generated telemetry**
![ksp-rmdir-syscall](https://user-images.githubusercontent.com/25206910/187589938-6ad72a0e-76cc-4346-9099-720f8c8bc30b.png)


