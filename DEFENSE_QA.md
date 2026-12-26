# AccuKnox Solution Engineer Trainee — Panel Defense Q&A

Prepare concise, defensible answers to these 6 likely technical questions from your 10-minute presentation and DVWA lab walkthrough.

## Topic 1: Falco vs. KubeArmor

### Q1. Can't I just pair Falco with Falcosidekick + Falco Talon to get blocking? Why do I need KubeArmor?
No—that is **post-attack mitigation**, not inline prevention. Falco observes syscalls in userspace, sends an HTTP alert to Falcosidekick/Talon, and Talon calls the Kubernetes API to terminate the pod. During that milliseconds-to-seconds gap, a fast exploit (reading a ServiceAccount token or exfiltrating credentials) already succeeds. KubeArmor enforces via Linux Security Modules (**BPF-LSM, AppArmor, SELinux**) *inside the kernel decision path*, returning `Permission denied` before the syscall completes.

### Q2. A customer's Kubernetes nodes don't have BPF-LSM enabled. Does KubeArmor still work?
Yes, if **AppArmor** (common on Ubuntu/Debian) or **SELinux** (common on RHEL/CentOS) is available—KubeArmor abstracts all three behind the same `KubeArmorPolicy` CRD. Verify node capabilities first with `karmor probe`. Note two caveats: BPF-LSM-only fields (like `pts` for TTY matching) are ignored on AppArmor/SELinux, and minimal distros with *none* of the three LSMs enabled can run eBPF observability/audit but cannot enforce inline blocks until an LSM is enabled.

### Q3. What is the biggest risk of deploying KubeArmor in `Block` mode on day one?
False-positive denials breaking legitimate application traffic and eroding trust. Always roll out in phases: (1) enable namespace visibility (`kubearmor-visibility="process, file, network"`) and run in **`Audit` mode**, (2) profile workload baselines and generate least-permissive policies with `karmor recommend`, and (3) promote validated rules to **`Block` mode** incrementally—starting with crown-jewel workloads.

## Topic 2: Top 5 Kubernetes Security Attack Vectors

### Q4. If you already enforce Pod Security Standards (`restricted`) and CI/CD image scanning, why do you still need runtime security?
Admission controls and CI scanners only evaluate *static state before execution*—they cannot stop zero-day RCEs, runtime drift, or legitimate binaries abused post-exploitation ("living off the land"). KubeArmor blocks disallowed process executions, file/secret reads, and capability escalation synchronously at the kernel layer and feeds telemetry back into policy-as-code.

### Q5. How can a misconfigured `NetworkPolicy` create a false sense of security—or cause an outage?
First, if the CNI plugin does not enforce policies (e.g., default `kindnet`), `NetworkPolicy` objects are silently ignored. Second, policies are allow-list only and additive—a single misplaced YAML `-` dash turns an `AND` (`namespaceSelector` + `podSelector` in one peer item) into an `OR` (two separate items), silently opening unintended traffic. Third, default-deny **egress** without allowing UDP/TCP port 53 to CoreDNS immediately breaks cluster DNS resolution.

### Q6. Why did you map Supply Chain to `K02:2022` instead of a 2025 OWASP ID, and how are Kubernetes Secrets protected at rest?
OWASP updated the Kubernetes Top 10 in 2025: `K02:2022 Supply Chain Vulnerabilities` is no longer a standalone K01–K10 ID in the 2025 list, while Secrets Management jumped from `K08:2022` to **`K03:2025`** and Overly Permissive Authorization moved from `K03:2022` to **`K02:2025`**. On Secrets: base64 is **encoding, not encryption**. By default, `kube-apiserver` stores Secrets unencrypted in etcd (`identity` provider). Pass `--encryption-provider-config` with a non-`identity` provider listed *first*, and layer RBAC + runtime file-access policies on top.
