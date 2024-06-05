# Capabilities Used by KubeArmor

## Introduction
KubeArmor enhances security by monitoring and enforcing security policies at the kernel level. This involves managing various Linux capabilities to control system operations securely. This document details the capabilities used by KubeArmor.

## KubeArmor


1. **SETUID**
   - **Name**: SETUID
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses SETUID to allow to execute program that changes UID (e.g. required for package installation).

2. **SETGID**
   - **Name**: SETGID
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses SETGID to allow to execute program that changes GID .

3. **SETPCAP**
   - **Name**: SETPCAP
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses SETPCAP to adjust process capabilities dynamically, ensuring that processes only have the privileges they need at any given time.

4. **SYS_ADMIN**
   - **Name**: SYS_ADMIN
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses SYS_ADMIN to mount BPFs and work on BPF-related syscalls, which are essential for enforcing security policies and monitoring system activities.

5. **SYS_PTRACE**
   - **Name**: SYS_PTRACE
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses SYS_PTRACE to monitor and trace process execution from procfs

6. **MAC_ADMIN**
   - **Name**: MAC_ADMIN
   - **Details**:
     - **Description**: MAC_ADMIN enables a process to configure and manage MAC policies, which enforce security rules at the system level.
     - **Usage in KubeArmor**: KubeArmor uses MAC_ADMIN for managing LSM rules and for the loading of BPF programs.

7. **SYS_RESOURCE**
   - **Name**: SYS_RESOURCE
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses SYS_RESOURCE to manage resource allocations and ensure that critical processes have the resources they need. Needed on kernel < 5.11 by cilium/ebpf.

8. **IPC_LOCK**
   - **Name**: IPC_LOCK
   - **Details**:
     - **Usage in KubeArmor**: KubeArmor uses IPC_LOCK for locking memory using mmap and other related syscalls

9. **CAP_DAC_OVERRIDE**
   - **Name**: CAP_DAC_OVERRIDE
   - **Details**:
     - **Usage in KubeArmor**:  CAP_DAC_OVERRIDE is mainly needed by cilium/ebpf.

10. **CAP_DAC_READ_SEARCH**
    - **Name**: CAP_DAC_READ_SEARCH
    - **Details**:
      - **Usage in KubeArmor**: CAP_DAC_READ_SEARCH is mainly needed by cilium/ebpf
