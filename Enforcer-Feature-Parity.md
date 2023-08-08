KubeArmor leverages LSMs for enforcement, there's a disparity in how KubeArmor functions with whichever LSM is available. Here's a summarised table for that.


| Feature/Behaviour                                     | BPF LSM                            | AppArmor                                                                                                                                                      |
| ----------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| kubectl exec                                          | Policy Enforced on Immediate Child | Policy not Enforced on Immediate Child                                                                                                                        |
| Deployment with `allowPrivilegeEscalation` to `false` | Full Enforcement                   | [Limited Enforcement](https://github.com/kubearmor/KubeArmor/wiki/Limitations-of-AppArmor-based-Enforcement)                                                  |
| Policy Enforcement for `matchPatterns`                | Not Supported                      | [Globbing Syntax Support](https://gitlab.com/apparmor/apparmor/-/wikis/AppArmor_Core_Policy_Reference#apparmor-globbing-syntax)                               |
| Network Rules                                         | Full Enforcement                   | [ICMP Rules not working](https://github.com/kubearmor/KubeArmor/blob/main/getting-started/FAQ.md#icmp-blockaudit-does-not-work-with-apparmor-as-the-enforcer) |
| Accurate Alerting                                     | Alert generated when blocked [WIP] | Alerts generated from eBPF monitor based on deterministic policy matching                                                                                     |

