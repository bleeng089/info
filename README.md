# Tech Info

A curated collection of references and learning resources for cloud security.

## Cloud Security

- **[Linux Server Hardening](linux-hardening.md)** — **the floor**. Debian, Ubuntu, RHEL, Fedora. The cloud is rented Linux; containers are Linux processes; CI runners are Linux VMs. Start here if you're going to read more than one file.
- [AWS Security Resources](aws-security.md) — services, certifications, training, and documentation for securing workloads on Amazon Web Services
- [GCP Security Resources](gcp-security.md) — services, certifications, training, and documentation for securing workloads on Google Cloud Platform
- [Docker & Kubernetes Security](container-security.md) — container runtime, image supply chain, K8s API/RBAC/admission, EKS/GKE hardening, runtime detection
- [IaC & CI/CD](iac-and-ci.md) — Terraform (state, modules, scanning, OpenTofu) and pipelines on Jenkins, GitHub Actions, and GitLab CI (OIDC federation, hardening, real-world incidents)
- [Security RFCs](security-rfcs.md) — IETF RFCs underpinning the protocols and primitives that cloud security relies on (TLS, OAuth, JWT, DNS, etc.)

## How to Approach This (Start Here)

**Short answer:** learn *one* cloud deeply before touching the second. Pick AWS
if you want the biggest job market, GCP if you prefer cleaner primitives or
work in an ML/data-heavy shop. Don't try to learn both in parallel — the
concepts transfer, the names and quirks don't, and you'll just get confused.

Regardless of which cloud you pick: **be comfortable hardening a Linux server
first.** EC2 instances, EKS nodes, GCE VMs, GKE nodes, Jenkins controllers,
CI runners, and Kubernetes pods are all Linux. If `sshd_config`, sudoers,
SELinux/AppArmor, `nftables`/`firewalld`, and `auditd` are mysteries to you,
the cloud-side controls won't make sense. Start with
[linux-hardening.md](linux-hardening.md).

### If you're brand new to cloud

Don't start with cloud security. Start with *cloud*. Security controls only
make sense once you understand what they're protecting.

1. **Learn the fundamentals first** (1–2 months)
   - Networking basics: TCP/IP, DNS, HTTP, TLS, public-key crypto, what a
     subnet/route/firewall is. If these are fuzzy, no cloud course will stick.
   - Linux command line, SSH, a scripting language (Python or shell).
   - Git and CI/CD basics.
2. **Pick one cloud and get a foundational cert** (1–2 months)
   - AWS Certified Cloud Practitioner *or* Google Cloud Digital Leader.
   - Goal: vocabulary and mental model — VPCs, IAM, compute, storage, managed
     databases, logging.
3. **Build something small** (ongoing) — deploy a web app, set up logging,
   configure IAM properly. You learn security by breaking things you built.
4. **Then go deep on security** — work through the AWS or GCP file in this
   repo, target the Security Specialty / Professional Cloud Security Engineer
   cert, do the hands-on labs (flaws.cloud, CloudGoat, GCPGoat).

### If you already know AWS (or GCP) and want to add cloud security

You don't need to learn the *other* cloud first — depth in one beats breadth.

1. Work top-to-bottom through your cloud's file in this repo.
2. Read the Well-Architected Security Pillar (AWS) or Architecture Framework
   Security section (GCP) end-to-end.
3. Pick a security service per domain (identity, detection, data, network) and
   build something real with it — don't just read docs.
4. Do offensive labs (CloudGoat / flaws.cloud / GCPGoat). Attacking
   misconfigurations is the fastest way to internalize what "least privilege"
   actually means.
5. Target the Security Specialty (AWS) or Professional Cloud Security Engineer
   (GCP) certification — useful as a syllabus even if you skip the exam.

### If you already know AWS security and want to add GCP (or vice versa)

The concepts map but the names and defaults differ. Translate, don't relearn:

| AWS | GCP |
|---|---|
| IAM users + roles | Cloud IAM (principals + roles, no "users" by default — Cloud Identity is separate) |
| AWS Organizations + SCPs | Resource hierarchy + Organization Policies |
| CloudTrail | Cloud Audit Logs |
| GuardDuty + Security Hub | Security Command Center (SCC) |
| KMS | Cloud KMS |
| Secrets Manager | Secret Manager |
| VPC Security Groups / NACLs | VPC Firewall Rules |
| WAF + Shield | Cloud Armor |
| PrivateLink | Private Service Connect |
| IAM Roles Anywhere | Workload Identity Federation |

Focus on what GCP does *differently*: VPC Service Controls (data-exfil
perimeters, no real AWS equivalent), shared-fate model vs shared
responsibility, project/folder/org hierarchy (flatter than AWS Organizations),
and IAM granted to identities rather than attached to resources.

### When to read the RFCs

Don't start with them. Use [security-rfcs.md](security-rfcs.md) as a reference
when you hit something you don't fully understand — your KMS docs say
"AES-GCM," your IAM docs say "OIDC token exchange," your load balancer says
"TLS 1.3 with X25519." The RFCs are the source of truth behind those
abbreviations, and reading them once kills a lot of cargo-culting.
