# KubeArmor Performance Benchmarking - v1.7.6

Resource usage and application impact of KubeArmor v1.7.6 in Kubernetes mode, for the BPF-LSM and AppArmor enforcers.

Jump to: [Summary](#summary) | [Results](#results) | [Config](#config) | [Method](#method)

Older data: [previous benchmarks](https://github.com/kubearmor/KubeArmor/wiki/KubeArmor-Performance-Benchmarking-Data).

| Benchmark | Enforcer | Workload | What it measures |
|---|---|---|---|
| [1. Normal](#1-normal-benchmark---bpf-lsm) | BPF-LSM | Redis | Cost of visibility settings and a small policy set |
| [2. Normal](#2-normal-benchmark---apparmor) | AppArmor | Redis | Same as 1 |
| [3. Policy stress](#3-policy-stress---bpf-lsm) | BPF-LSM | Online Boutique | Cost of 1 / 50 / 100 policies per type |

## Summary

* **AppArmor (Redis):** KubeArmor CPU ~5-11 m, memory ~44-53 MiB. Throughput 52.1-53.2k req/s vs 51.2k without KubeArmor; latency ~0.50 ms in all cases.
* **BPF-LSM (Redis):** KubeArmor CPU ~1.7-13 m, memory ~152-164 MiB. Throughput 41.6-45.5k req/s vs 43.4k without KubeArmor; latency 0.66-0.76 ms vs 0.73 ms.
* **Visibility costs CPU, policies barely do:** file visibility is the most expensive, then network, then process. The same visibility with or without policies uses about the same CPU.
* **Policy stress (BPF-LSM, 1 to 100 policies per type):** CPU at 100 policies is ~5 m (process), ~14 m (file), ~23 m (network); 150 policies together use ~30 m and ~184 MiB. Memory grows ~7-14 MiB per 100 policies. App throughput stays at 116-118 req/s.
* **Reading the numbers:** compare rows within a report only; differences smaller than the ± (std dev) are noise (e.g. KubeArmor rows beating the baseline are variation, not a speed-up).

## Results

### 1. Normal benchmark - BPF-LSM

Redis, 50 parallel clients.

| Scenario | Users | KA CPU avg (m) | KA CPU min (m) | KA CPU max (m) | KA Mem avg (MiB) | KA Mem min (MiB) | KA Mem max (MiB) | App Throughput (req/s) | App Latency (ms) |
|---|---|---|---|---|---|---|---|---|---|
| Without KubeArmor | 50 | N/A | N/A | N/A | N/A | N/A | N/A | 43,407 ± 998 | 0.728 ± 0.032 |
| Visibility - None | 50 | 1.68 ± 0.27 | 1.00 | 13.00 | 152.48 ± 1.10 | 150.00 | 163.00 | 41,553 ± 668 | 0.762 ± 0.018 |
| Visibility - Process | 50 | 4.63 ± 0.17 | 3.00 | 25.00 | 157.71 ± 3.87 | 154.00 | 170.00 | 42,402 ± 1,531 | 0.736 ± 0.041 |
| Visibility - Process + Network | 50 | 7.06 ± 0.27 | 5.00 | 27.00 | 159.32 ± 0.64 | 156.00 | 161.00 | 42,149 ± 1,264 | 0.739 ± 0.041 |
| Visibility - Process + File | 50 | 11.76 ± 0.69 | 9.00 | 48.00 | 161.89 ± 0.22 | 160.00 | 163.00 | 42,253 ± 736 | 0.737 ± 0.028 |
| Visibility - Process + Network + File | 50 | 12.90 ± 1.00 | 10.00 | 38.00 | 163.53 ± 0.32 | 161.00 | 166.00 | 42,328 ± 641 | 0.736 ± 0.019 |
| Policy - Process | 50 | 4.71 ± 0.36 | 3.00 | 18.00 | 155.22 ± 0.70 | 154.00 | 174.00 | 45,482 ± 1,300 | 0.662 ± 0.024 |
| Policy - Process + Network | 50 | 7.61 ± 0.71 | 6.00 | 27.00 | 158.68 ± 0.83 | 156.00 | 161.00 | 45,524 ± 342 | 0.655 ± 0.007 |
| Policy - Process + File | 50 | 11.65 ± 0.78 | 9.00 | 46.00 | 163.30 ± 1.84 | 161.00 | 168.00 | 44,805 ± 955 | 0.675 ± 0.018 |
| Policy - Process + Network + File | 50 | 13.18 ± 0.62 | 10.00 | 43.00 | 163.66 ± 1.77 | 161.00 | 166.00 | 44,895 ± 70 | 0.675 ± 0.005 |

### 2. Normal benchmark - AppArmor

Redis, 50 parallel clients.

| Scenario | Users | KA CPU avg (m) | KA CPU min (m) | KA CPU max (m) | KA Mem avg (MiB) | KA Mem min (MiB) | KA Mem max (MiB) | App Throughput (req/s) | App Latency (ms) |
|---|---|---|---|---|---|---|---|---|---|
| Without KubeArmor | 50 | N/A | N/A | N/A | N/A | N/A | N/A | 51,163 ± 525 | 0.514 ± 0.005 |
| Visibility - None | 50 | 5.07 ± 0.13 | 4.00 | 6.00 | 43.83 ± 1.01 | 42.00 | 45.00 | 52,901 ± 170 | 0.499 ± 0.003 |
| Visibility - Process | 50 | 5.64 ± 0.45 | 4.00 | 14.00 | 44.62 ± 0.69 | 42.00 | 46.00 | 52,755 ± 1,497 | 0.502 ± 0.017 |
| Visibility - Process + Network | 50 | 7.61 ± 0.22 | 6.00 | 45.00 | 49.58 ± 0.72 | 47.00 | 51.00 | 52,402 ± 648 | 0.505 ± 0.007 |
| Visibility - Process + File | 50 | 10.21 ± 0.87 | 7.00 | 33.00 | 51.75 ± 1.07 | 50.00 | 53.00 | 53,195 ± 574 | 0.496 ± 0.007 |
| Visibility - Process + Network + File | 50 | 11.42 ± 1.56 | 9.00 | 28.00 | 52.03 ± 1.37 | 49.00 | 54.00 | 52,472 ± 1,639 | 0.504 ± 0.018 |
| Policy - Process | 50 | 5.11 ± 0.17 | 4.00 | 8.00 | 44.89 ± 1.02 | 42.00 | 47.00 | 52,409 ± 1,264 | 0.505 ± 0.015 |
| Policy - Process + Network | 50 | 7.01 ± 0.08 | 6.00 | 28.00 | 49.25 ± 2.71 | 47.00 | 53.00 | 52,121 ± 274 | 0.508 ± 0.002 |
| Policy - Process + File | 50 | 10.10 ± 1.16 | 8.00 | 28.00 | 53.22 ± 0.35 | 51.00 | 54.00 | 53,097 ± 368 | 0.497 ± 0.004 |
| Policy - Process + Network + File | 50 | 10.90 ± 0.53 | 9.00 | 28.00 | 52.44 ± 0.74 | 49.00 | 55.00 | 52,466 ± 192 | 0.503 ± 0.002 |

### 3. Policy stress - BPF-LSM

Online Boutique + Locust, 100 concurrent users.

| Scenario | Users | KA CPU avg (m) | KA CPU min (m) | KA CPU max (m) | KA Mem avg (MiB) | KA Mem min (MiB) | KA Mem max (MiB) | App Throughput (req/s) | App Latency (ms) |
|---|---|---|---|---|---|---|---|---|---|
| Without KubeArmor | 100 | N/A | N/A | N/A | N/A | N/A | N/A | 117 ± 0 | 28.85 ± 5.23 |
| Visibility - None | 100 | 1.82 ± 0.31 | 1.00 | 12.00 | 154.47 ± 3.31 | 151.00 | 178.00 | 117 ± 1 | 32.45 ± 6.04 |
| Process - 1 policy | 100 | 4.72 ± 0.39 | 4.00 | 17.00 | 157.05 ± 1.46 | 154.00 | 159.00 | 117 ± 1 | 32.10 ± 6.13 |
| Process - 50 policies | 100 | 5.29 ± 0.56 | 3.00 | 39.00 | 164.56 ± 2.34 | 155.00 | 172.00 | 118 ± 1 | 24.01 ± 9.72 |
| Process - 100 policies | 100 | 5.28 ± 1.89 | 1.00 | 48.00 | 168.39 ± 2.09 | 162.00 | 175.00 | 117 ± 2 | 26.54 ± 11.38 |
| File - 1 policy | 100 | 11.24 ± 0.22 | 6.00 | 33.00 | 164.44 ± 0.06 | 162.00 | 166.00 | 117 ± 1 | 28.60 ± 8.77 |
| File - 50 policies | 100 | 13.68 ± 1.67 | 9.00 | 64.00 | 170.81 ± 1.52 | 169.00 | 174.00 | 117 ± 0 | 28.58 ± 4.85 |
| File - 100 policies | 100 | 14.00 ± 2.76 | 8.00 | 66.00 | 178.25 ± 2.65 | 168.00 | 185.00 | 117 ± 1 | 31.47 ± 9.27 |
| Network - 1 policy | 100 | 18.90 ± 1.57 | 14.00 | 41.00 | 166.00 ± 0.98 | 161.00 | 167.00 | 116 ± 1 | 39.22 ± 5.69 |
| Network - 50 policies | 100 | 19.11 ± 3.39 | 12.00 | 52.00 | 170.12 ± 1.38 | 168.00 | 172.00 | 117 ± 2 | 31.52 ± 11.24 |
| Network - 100 policies | 100 | 22.73 ± 1.27 | 18.00 | 69.00 | 173.39 ± 1.64 | 168.00 | 177.00 | 117 ± 1 | 26.80 ± 11.95 |
| Process + Network + File - 50 policies each | 100 | 30.31 ± 3.26 | 20.00 | 140.00 | 183.95 ± 1.64 | 179.00 | 187.00 | 117 ± 0 | 29.51 ± 2.23 |

**Columns**

* **KA CPU (m)**: KubeArmor CPU in millicores (1m = 0.1% of a core), summed over the KubeArmor pods (`kubectl top`). `avg` is mean ± std dev over 3 repetitions; `min`/`max` are the extremes over all runs.
* **KA Mem (MiB)**: same, for memory.
* **App Throughput / Latency**: Redis `SET` test (reports 1, 2) or Locust `Aggregated` requests/s and average response time (report 3). Mean ± std dev.
* **Users**: parallel `redis-benchmark` clients, or concurrent Locust shoppers.
* "Without KubeArmor" has no KubeArmor pods, so its KA columns are N/A.

**Caveats**

* Compare rows against that report's own "Without KubeArmor" row. Absolute numbers differ between reports (different workloads, separate runs).
* Differences smaller than the std dev are noise, not KubeArmor overhead.
* KubeArmor's eBPF monitoring is host-wide, so its CPU includes the K3s/KWOK control plane on the same node. In report 3, compare scenarios with each other and with "Visibility - None".

## Config

| Item | Value |
|---|---|
| KubeArmor | v1.7.6, Helm chart `kubearmor/kubearmor-operator`, `--lsm=<bpf\|apparmor>` |
| Cluster | K3s, one real node plus [KWOK](https://kwok.sigs.k8s.io/) simulating 1,000 nodes across 250 namespaces (4-replica deployment each, 1,000 fake pods), to load KubeArmor's controller with a cluster-sized object count |
| Workload placement | Benchmark pods run on the real node only (node affinity excludes KWOK nodes) |
| Metrics | `kubectl top` (metrics-server) every 2 s |

### Normal benchmark (reports 1, 2)

* **Workload:** Redis 7.4 StatefulSet with AOF (`everysec`) and RDB snapshots (`save 10 1`), so there is continuous file I/O.
* **Load:** `redis-benchmark` as an in-cluster pod, 50 clients, SET/GET (SET reported), after an untimed 200k-request warm-up.
* **Scenarios:** Without KubeArmor; visibility `none`, `process`, `process,network`, `process,file`, `process,network,file` (no policies); then the last four again with policies (**Policy - ...**).
* **Policies** (2 per type, selecting the Redis pod):
  * Process: block `apt`/`apt-get`, audit `redis-server`
  * File: block `/etc/`, audit `/data/` (the Redis data dir)
  * Network: audit TCP, audit ICMP

### Policy stress (report 3)

* **Workload:** [Google Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) v0.10.7, 11 microservices (probe timeouts and limits relaxed so it stays stable on a loaded node).
* **Load:** [Locust](https://locust.io/) in-cluster: browse, currency, cart, checkout. 100 users, 20 users/s spawn, 0.5-1.5 s think time, 30 s warm-up, 5 min measured. The app is not saturated, so throughput follows the offered load; watch KubeArmor CPU/memory and latency.
* **Scenarios:** Without KubeArmor; visibility `none`; **Process**, **File**, **Network** with 1 / 50 / 100 policies each (visibility set to only that type); and 50 policies of each type together (150).
* **Policies:** all distinct and none match what the app does, so this measures the cost of holding and evaluating policies:
  * Process: block exec of a binary (e.g. `/usr/bin/apt`, `/usr/bin/rustc`)
  * File: block a path (e.g. `/etc/shadow`, `/proc/kcore`)
  * Network: audit TCP from a binary (e.g. `/usr/bin/curl`, `/usr/bin/tshark`)
* **Valid run:** at most 1% failed requests and no pod restarts, otherwise the scenario is redone. All runs were valid.

## Method

Per scenario and repetition:

1. Fresh Helm install of KubeArmor with the scenario's visibility (nothing installed for the baseline).
2. Restart the workload so it is admitted while KubeArmor is installed (AppArmor annotation/profile, visible to the enforcer).
3. Settle for 150 s, then an untimed warm-up.
4. Apply the scenario's policies, run the load, sample `kubectl top` every 2 s. The first 30 s of samples are dropped (metrics-server lag).
5. Delete policies, uninstall KubeArmor, wait 30 s.

For fair comparison: 3 repetitions of the whole suite, scenario order shuffled each time, the baseline alternately first and last, and the baseline runs the same `kubectl top` loop (samples discarded) so monitoring load is equal.
