# Docker & Kubernetes Security — Learning Resources

Container and orchestrator security overlaps heavily with cloud security
(EKS/GKE/AKS run on the same primitives), but the threat model — image
supply chain, runtime escapes, pod-to-pod lateral movement, the API
server as a control plane — is its own discipline.

## Where to Start

If you're new: learn how containers work (namespaces, cgroups, capabilities,
seccomp, the OCI spec) *before* learning how to secure them. "A container is
a process with a different view of the kernel" is the only mental model that
makes container security make sense.

> **Prerequisite:** be comfortable hardening the host first. Namespaces,
> cgroups, capabilities, seccomp, AppArmor/SELinux profiles, and auditd are
> kernel features configured on the *host* — they belong to
> [linux-hardening.md](linux-hardening.md). A container escape lands the
> attacker in territory governed by that file; if the host isn't hardened,
> pod isolation is theater.

1. Run containers manually with `docker run` and inspect them with `nsenter`,
   `lsns`, `ps`, `unshare`. Understand what a container actually is.
2. Stand up a kubeadm cluster or kind/minikube and break it.
3. Then work through the resources below.

## Specifications & Foundational Reading

- [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec) — what a container *is* at the spec level
- [OCI Image Specification](https://github.com/opencontainers/image-spec) — image format, layers, manifests
- [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec) — how registries work
- [Linux namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html), [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html), [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html), [seccomp(2)](https://man7.org/linux/man-pages/man2/seccomp.2.html) — the kernel primitives underneath
- [Kubernetes architecture overview](https://kubernetes.io/docs/concepts/overview/components/) — control plane, kubelet, etcd, kube-proxy

## Docker Security

### Official Documentation
- [Docker Security overview](https://docs.docker.com/engine/security/)
- [Docker Bench for Security](https://github.com/docker/docker-bench-security) — CIS-aligned checks
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Docker Content Trust](https://docs.docker.com/engine/security/trust/)

### Best Practices
- [Docker Security Cheat Sheet (OWASP)](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Snyk Docker Security Best Practices](https://snyk.io/blog/10-docker-image-security-best-practices/)
- [Use distroless / minimal base images](https://github.com/GoogleContainerTools/distroless)
- [Don't run as root, drop capabilities, use read-only root filesystem](https://docs.docker.com/engine/reference/run/#user)

### Threats to Understand
- **Docker socket exposure** — mounting `/var/run/docker.sock` into a container is root on the host
- **Privileged containers** — `--privileged` disables nearly all isolation
- **Capabilities** — `CAP_SYS_ADMIN`, `CAP_NET_ADMIN`, `CAP_DAC_OVERRIDE` are dangerous defaults to keep
- **Container escapes** — CVE-2019-5736 (runc), CVE-2022-0185, CVE-2024-21626 (Leaky Vessels)
- **Image poisoning / typosquatting** in public registries

## Kubernetes Security

### Official Documentation
- [Kubernetes Security overview](https://kubernetes.io/docs/concepts/security/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) — Privileged / Baseline / Restricted
- [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/) — replaces PodSecurityPolicy (PSP, removed in 1.25)
- [Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
- [Securing a Cluster](https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/)
- [Controlling Access to the API](https://kubernetes.io/docs/concepts/security/controlling-access/)
- [RBAC Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)

### Key Native Controls
- **Authentication** — certs, OIDC, service account tokens (bound, audience-scoped, projected)
- **Authorization** — RBAC, ABAC, Node, Webhook
- **Admission controllers** — built-in (NodeRestriction, ServiceAccount, ResourceQuota) and dynamic (ValidatingAdmissionPolicy / Webhook, MutatingAdmissionWebhook)
- **NetworkPolicy** — default-deny ingress/egress at the pod level
- **Secrets** — encryption at rest (KMS provider), External Secrets Operator, SOPS
- **AppArmor / seccomp / SELinux** profiles via `securityContext`
- **Audit logging** — `--audit-policy-file` on the API server

### Threats to Understand
- **Exposed kubelet port (10250)** without auth — full node compromise
- **Anonymous API access** / overly permissive RBAC (`cluster-admin` to default SA)
- **Privileged or hostPID/hostNetwork/hostPath pods** — trivial host escape
- **Service account token theft** — once a pod token is stolen, the attacker inherits its RBAC
- **etcd exposure** — etcd holds all secrets; compromise = game over
- **Supply chain** — malicious image, malicious Helm chart, tampered admission webhook
- **Sidecar / init container** abuse

### Managed Kubernetes Hardening
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/security/docs/) — by far the most thorough vendor security guide
- [GKE Hardening Guide](https://cloud.google.com/kubernetes-engine/docs/how-to/hardening-your-cluster)
- [GKE Autopilot](https://cloud.google.com/kubernetes-engine/docs/concepts/autopilot-overview) — Google manages most of the security surface for you
- [AKS Security baseline](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/aks-security-baseline)

## Standards & Benchmarks

- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [CIS EKS / GKE / AKS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [NIST SP 800-190](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-190.pdf) — Application Container Security Guide
- [NIST SP 800-204C](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204C.pdf) — Microservices-based Apps using Service Mesh
- [NSA/CISA Kubernetes Hardening Guide](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF)
- [MITRE ATT&CK for Containers](https://attack.mitre.org/matrices/enterprise/containers/)

## Open-Source Tools

### Image & IaC Scanning
- [Trivy](https://github.com/aquasecurity/trivy) — images, IaC, SBOM, K8s manifests (the default starting point)
- [Grype](https://github.com/anchore/grype) — vulnerability scanner
- [Syft](https://github.com/anchore/syft) — SBOM generation
- [Clair](https://github.com/quay/clair) — static analysis of container vulns
- [Checkov](https://github.com/bridgecrewio/checkov) — IaC + K8s manifest scanning
- [Kubescape](https://github.com/kubescape/kubescape) — K8s posture, NSA hardening checks
- [kube-bench](https://github.com/aquasecurity/kube-bench) — CIS benchmark for K8s
- [kube-hunter](https://github.com/aquasecurity/kube-hunter) — penetration testing

### Runtime Security
- [Falco](https://falco.org/) — runtime threat detection (CNCF graduated)
- [Tetragon](https://github.com/cilium/tetragon) — eBPF-based runtime observability/enforcement
- [Tracee](https://github.com/aquasecurity/tracee) — eBPF runtime tracing
- [gVisor](https://gvisor.dev/) — sandboxed runtime (Google)
- [Kata Containers](https://katacontainers.io/) — VM-isolated containers

### Policy & Admission
- [OPA / Gatekeeper](https://www.openpolicyagent.org/) — policy as code, K8s admission
- [Kyverno](https://kyverno.io/) — K8s-native policy engine (often easier than OPA for K8s-only use)
- [ValidatingAdmissionPolicy (CEL)](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) — native, no webhook needed (GA in 1.30)

### Network & Service Mesh
- [Cilium](https://cilium.io/) — eBPF networking, NetworkPolicy++, transparent encryption
- [Calico](https://www.tigera.io/project-calico/) — NetworkPolicy and beyond
- [Istio](https://istio.io/) — service mesh with mTLS, AuthorizationPolicy
- [Linkerd](https://linkerd.io/) — lightweight service mesh

### Secrets Management
- [External Secrets Operator](https://external-secrets.io/) — sync from Vault, AWS/GCP secret managers
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) — encrypted secrets in Git
- [SOPS](https://github.com/getsops/sops) + age/KMS — Mozilla's secret encryption tool
- [HashiCorp Vault](https://www.vaultproject.io/) + [Vault Secrets Operator](https://github.com/hashicorp/vault-secrets-operator)

### Supply Chain
- [Sigstore](https://www.sigstore.dev/) — cosign (signing), rekor (transparency log), fulcio (CA)
- [SLSA framework](https://slsa.dev/) — supply chain levels
- [in-toto](https://in-toto.io/) — attestations
- [Tekton Chains](https://tekton.dev/docs/chains/) — build attestation
- [Kyverno + cosign verify](https://kyverno.io/docs/writing-policies/verify-images/) — admission-time signature verification

## Certifications

- **Certified Kubernetes Security Specialist (CKS)** — CNCF/Linux Foundation; requires active CKA; most respected K8s security cert
- **Certified Kubernetes Administrator (CKA)** — prerequisite for CKS, but admin knowledge is foundational
- **Docker Certified Associate (DCA)** — broader Docker exam, security is one domain
- **(ISC)² CCSP** — vendor-neutral cloud, lighter on containers

## Hands-On Labs & CTFs

- [kube-goat](https://github.com/madhuakula/kubernetes-goat) — vulnerable K8s cluster, the standard learning lab
- [Bust-a-Kube](https://www.bustakube.com/) — CTF cluster
- [SimulatorTraining (KillerCoda) Kubernetes scenarios](https://killercoda.com/) — interactive
- [HackTricks — Pentesting Kubernetes](https://book.hacktricks.xyz/network-services-pentesting/pentesting-kubernetes)
- [PwnedKube](https://github.com/onyx-fish/PwnedKube)

## Books

- *Container Security* — Liz Rice (O'Reilly) — the canonical starting point
- *Kubernetes Security and Observability* — Brendan Creane, Amit Gupta
- *Hacking Kubernetes* — Andrew Martin, Michael Hausenblas
- *Learning eBPF* — Liz Rice (useful for understanding Falco/Tetragon/Cilium)
- *Kubernetes Patterns* — Bilgin Ibryam, Roland Huß (architecture, not security-only, but security-relevant)

## Blogs, Newsletters & Talks

- [KubeCon + CloudNativeCon talks](https://www.youtube.com/@cncf) — security track is excellent
- [Aqua Security blog](https://blog.aquasec.com/)
- [Sysdig blog](https://sysdig.com/blog/)
- [Isovalent blog](https://isovalent.com/blog/) — Cilium / eBPF
- [Kubernetes Podcast from Google](https://kubernetespodcast.com/)
- [tl;dr sec](https://tldrsec.com/) — heavy container/K8s coverage
- [Raesene's blog (Rory McCune)](https://raesene.github.io/) — practical K8s security deep dives

## How This Connects to the Other Files

- **Host OS hardening** in [linux-hardening.md](linux-hardening.md) is the prerequisite — the kernel primitives this file leans on (namespaces, cgroups, seccomp, MAC) are configured there. Hardening EKS/GKE nodes is mostly hardening Linux + adding the K8s controls in this file.
- **EKS / GKE security** is mostly cloud IAM (covered in [aws-security.md](aws-security.md) / [gcp-security.md](gcp-security.md)) *plus* the K8s-native controls here. Don't skip either side.
- **Image signing** uses the same PKI primitives in [security-rfcs.md](security-rfcs.md) (RFC 5280, transparency logs à la RFC 6962/9162).
- **Service mesh mTLS** is TLS 1.3 (RFC 8446) terminated by sidecars — same protocol, different deployment.
- **Workload identity** in GKE / IRSA in EKS uses OIDC token exchange (RFC 8693) to swap a K8s service account token for cloud credentials.
