# HostPath Mounts Used by KubeArmor

## Introduction

KubeArmor enhances security by monitoring and enforcing security policies at the kernel level. This requires access to various parts of the host file system. This document details the `hostPath` mounts used by KubeArmor, explaining their purposes and configurations.

## DaemonSet: KubeArmor

### Mandatory Mounts

#### 1. sys-kernel-debug-path

- **Name**: `sys-kernel-debug-path`
- **Path**: `/sys/kernel/debug`
- **Purpose**: Provides access to the kernel's debug file system, essential for KubeArmor to use tracepoints for monitoring system calls and other kernel-level events.

### Conditional Mounts

The following path is mounted only when we are using apparmor as enforcer:
#### 1. apparmor.d Path

- **Name**: `etc-apparmor-d-path`
- **Path**: `/etc/apparmor.d`

The following paths are mounted only when BTF (BPF Type Format) is not present on the system and an init container is required:

#### 1. lib-modules-path

- **Name**: ` lib-modules-path`
- **Path**: `/lib/modules`

#### 2. usr-src Path

- **Name**: `usr-src-path`
- **Path**: `/usr/src`

#### 3. os-release-path

- **Name**: `os-release-path`
- **Path**: `/etc/os-release`


