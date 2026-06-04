# Linux Server Hardening — Debian, Ubuntu, RHEL & Fedora

The cloud is rented Linux. Containers are Linux processes with a different
view of the kernel. CI runners are Linux VMs. Kubernetes nodes are Linux
hosts. **Every other file in this repo assumes you can harden the OS
underneath** — this one is the floor.

## Where to Start

If you're new: don't memorize a CIS benchmark on day one. Spin up a fresh VM,
do everything from a non-root user with sudo, configure SSH key-only access,
enable the firewall, and turn on unattended security upgrades. That is 80%
of real-world server hardening. The rest is depth.

1. Stand up a minimal install (Debian / Ubuntu Server / RHEL / Fedora Server).
2. Walk through the **Core Hardening Areas** below, applying each by hand
   once so you understand what's underneath the automation.
3. Then run **Lynis** to see what you missed.
4. Only after that, automate with Ansible/DevSec and validate with OpenSCAP.

## Foundational Reading

- [The Linux Documentation Project — Security HOWTO](https://tldp.org/HOWTO/Security-HOWTO/) — dated but still conceptually solid
- [Filesystem Hierarchy Standard (FHS 3.0)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) — what lives where and why
- [systemd man pages](https://www.freedesktop.org/software/systemd/man/) — unit files, `systemd-analyze security`, hardening directives
- [Linux Kernel Self-Protection Project (KSPP)](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project) — what the kernel does for you and what you still have to configure
- [Linux capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html), [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html), [cgroups(7)](https://man7.org/linux/man-pages/man7/cgroups.7.html), [seccomp(2)](https://man7.org/linux/man-pages/man2/seccomp.2.html) — the primitives containers re-use

## Distro Families — What's Actually Different

| Concern | Debian / Ubuntu | RHEL / Fedora |
|---|---|---|
| Package manager | `apt` / `dpkg` | `dnf` / `rpm` (yum on older RHEL) |
| Default MAC | AppArmor (path-based) | SELinux (label-based) |
| Default firewall frontend | `ufw` (Ubuntu), `nftables` direct (Debian 11+) | `firewalld` |
| Automatic updates | `unattended-upgrades` | `dnf-automatic` |
| Init / service mgmt | systemd | systemd |
| Audit subsystem | `auditd` (same kernel API) | `auditd` |
| Hardening config tool | `debsecan`, `debsums` | `rpm -V`, `aide` |
| Compliance profile tool | OpenSCAP (via package) | OpenSCAP (first-class, ships with RHEL) |
| "Minimal" cloud image | Ubuntu Minimal, Debian cloud images | RHEL UBI, Fedora Cloud Base, CentOS Stream |
| Container-optimized | Ubuntu Core, Bottlerocket (Debian-ish) | RHEL CoreOS, Fedora CoreOS |

Pick one family for muscle memory; the concepts transfer, the commands and
defaults don't. The CIS Benchmarks cover both — read the one that matches
your fleet.

---

## Core Hardening Areas (cross-distro)

### User Accounts, sudo, PAM
- Disable direct root login; create a named user with sudo
- `/etc/sudoers.d/` snippets over editing `/etc/sudoers`; always use `visudo`
- Lock unused system accounts (`usermod -L`, `passwd -l`)
- Password policy via `pam_pwquality` / `pwquality.conf`
- Account lockout via `pam_faillock` (RHEL/Fedora) or `pam_tally2`/`pam_faillock` (Debian/Ubuntu — `faillock` since recent versions)
- `/etc/login.defs` — `UMASK`, `PASS_MAX_DAYS`, `PASS_MIN_DAYS`
- Remove or restrict `sudo NOPASSWD:` entries — they're the #1 lateral-movement target

### SSH
- [OpenSSH server documentation](https://man.openbsd.org/sshd_config) — read `sshd_config` man page once, end to end
- Key-only auth: `PasswordAuthentication no`, `PubkeyAuthentication yes`, `ChallengeResponseAuthentication no`
- `PermitRootLogin no`
- `AllowUsers` / `AllowGroups` allowlist
- Move off port 22 only as defence-in-depth, not security — but it does cut log noise
- Modern algorithms only — disable diffie-hellman-group1, ssh-rsa with SHA-1, etc.
- [Mozilla SSH Guidelines](https://infosec.mozilla.org/guidelines/openssh)
- [`ssh-audit`](https://github.com/jtesta/ssh-audit) — verify your config
- 2FA via `pam_google_authenticator` or SSH CAs ([Hashicorp Vault SSH](https://developer.hashicorp.com/vault/docs/secrets/ssh) / [Teleport](https://goteleport.com/)) — kill long-lived keys

### Firewall
- **Ubuntu:** `ufw` (frontend over nftables/iptables) — `ufw default deny incoming`, allow only required ports
- **Debian:** `nftables` directly via `/etc/nftables.conf`; iptables-nft is the compat layer
- **RHEL/Fedora:** `firewalld` with zones (`public`, `internal`, `trusted`)
- Cloud VPC security groups are *additional* to host firewalls, not a replacement — defense in depth
- Default-deny inbound; egress filtering matters too (lateral movement and C2 prevention)

### Kernel Hardening
- `/etc/sysctl.d/99-hardening.conf` — common settings:
  - `kernel.kptr_restrict = 2`
  - `kernel.dmesg_restrict = 1`
  - `kernel.yama.ptrace_scope = 2`
  - `kernel.unprivileged_bpf_disabled = 1`
  - `net.ipv4.conf.all.rp_filter = 1`
  - `net.ipv4.tcp_syncookies = 1`
  - `net.ipv4.conf.all.accept_redirects = 0`
  - `net.ipv6.conf.all.accept_ra = 0`
  - `fs.protected_hardlinks = 1`, `fs.protected_symlinks = 1`, `fs.protected_fifos = 2`, `fs.protected_regular = 2`
  - `fs.suid_dumpable = 0`
- [Kernel module blacklisting](https://wiki.archlinux.org/title/Kernel_module#Blacklisting) — disable unused fs (`cramfs`, `freevxfs`, `jffs2`), protocols (`dccp`, `sctp`, `rds`, `tipc`), and Bluetooth/Firewire if not used
- [Kernel Lockdown mode](https://www.kernel.org/doc/html/latest/admin-guide/lockdown.html) — enforced under Secure Boot
- [Sysctl reference (KSPP)](https://kspp.github.io/Recommended_Settings)

### Mandatory Access Control
- **AppArmor (Debian/Ubuntu default)** — path-based profiles in `/etc/apparmor.d/`. Easier to learn; less expressive than SELinux.
  - `aa-status`, `aa-enforce`, `aa-complain`
  - `apparmor-utils` package
  - Ubuntu ships profiles for many daemons enabled by default
- **SELinux (RHEL/Fedora default)** — label-based MAC, type enforcement.
  - **Run in Enforcing mode in production.** "Disabled" is malpractice; "Permissive" is debugging.
  - `getenforce`, `setenforce`, `semanage`, `audit2allow`, `restorecon`
  - [SELinux User's and Administrator's Guide (Red Hat)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/index)
  - [Dan Walsh's SELinux blog](https://danwalsh.livejournal.com/) — the canonical resource
- Don't mix-and-match — pick the one your distro defaults to and learn it well

### File Integrity & Audit
- **`auditd`** — the kernel audit framework, same on both families
  - `auditctl`, `/etc/audit/rules.d/`
  - [Linux Audit Documentation](https://github.com/linux-audit/audit-documentation/wiki)
  - [Neo23x0/auditd rules](https://github.com/Neo23x0/auditd) — battle-tested ruleset (Florian Roth)
- **AIDE** — Advanced Intrusion Detection Environment, file integrity baseline (`/var/lib/aide/aide.db`)
- **`debsums` (Debian/Ubuntu)** / **`rpm -V` (RHEL/Fedora)** — verify package file integrity against the package manager's records
- **`rkhunter`**, **`chkrootkit`** — rootkit hunters (high false positive rate, but baseline check)

### Logging
- `systemd-journald` is the default — configure persistent storage in `/etc/systemd/journald.conf` (`Storage=persistent`)
- `rsyslog` still common; forward to a central SIEM (CloudWatch / Cloud Logging / a SIEM appliance)
- [logrotate(8)](https://man7.org/linux/man-pages/man8/logrotate.8.html) — don't fill the disk
- Centralize logs *off the host* — local-only logs disappear when the box is compromised

### Package Management & Patching
- **Debian/Ubuntu:** `unattended-upgrades` for security updates; pin distribution releases
- **RHEL/Fedora:** `dnf-automatic` with `apply_updates = yes` for security only, or set `upgrade_type = security`
- Verify package signatures (default on both — don't disable GPG checking)
- Track CVEs:
  - [Debian Security Tracker](https://security-tracker.debian.org/tracker/)
  - [Ubuntu CVE database](https://ubuntu.com/security/cves)
  - [Red Hat Security Data](https://access.redhat.com/security/data/)
  - [Fedora Security advisories](https://bodhi.fedoraproject.org/updates/?type=security)

### Service Minimization
- `systemctl list-unit-files --state=enabled` — audit what's running
- Disable anything you don't need. The smallest attack surface is the one not installed.
- `systemd-analyze security` — per-unit security score; useful even on third-party units
- Use systemd hardening directives in your own units: `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `CapabilityBoundingSet=`, `SystemCallFilter=`

### Filesystem & Disk
- Separate partitions for `/var`, `/var/log`, `/tmp`, `/home` — with mount options:
  - `nodev` on `/tmp`, `/var`, `/home`
  - `nosuid` on `/tmp`, `/var/tmp`, `/home`
  - `noexec` on `/tmp` (be aware: breaks some apt operations on Debian/Ubuntu unless you exclude `/var/lib/apt`)
- LUKS for at-rest encryption on bare metal; cloud disks use provider KMS
- `/etc/fstab` audit: no world-writable mounts; `/dev/shm` with `nodev,nosuid,noexec`

### Time
- `chronyd` (default on RHEL/Fedora and modern Ubuntu) or `systemd-timesyncd`
- Authenticated NTP — RFC 8915 Network Time Security where available
- Bad time breaks TLS, Kerberos, logging correlation, and TOTP

### Secure Boot, TPM, Measured Boot
- UEFI Secure Boot enabled where possible
- TPM 2.0 for measured boot, disk unlock (`systemd-cryptenroll`), and remote attestation
- Cloud equivalents: AWS Nitro Enclaves, GCP Shielded VMs / Confidential VMs (see [aws-security.md](aws-security.md) and [gcp-security.md](gcp-security.md))

---

## Debian / Ubuntu Specifics

- [Debian Securing Manual](https://www.debian.org/doc/manuals/securing-debian-manual/)
- [Ubuntu Security documentation](https://ubuntu.com/security)
- [Ubuntu Pro / Livepatch / FIPS / USG](https://ubuntu.com/pro) — paid features (kernel livepatch, FIPS-certified crypto, Ubuntu Security Guide for CIS/DISA-STIG automation)
- [`ufw`](https://manpages.ubuntu.com/manpages/jammy/en/man8/ufw.8.html) — simple iptables/nftables frontend
- [`unattended-upgrades`](https://wiki.debian.org/UnattendedUpgrades) — `apt install unattended-upgrades && dpkg-reconfigure --priority=low unattended-upgrades`
- [AppArmor](https://gitlab.com/apparmor/apparmor/-/wikis/home) — `aa-status`, profiles in `/etc/apparmor.d/`
- [`needrestart`](https://github.com/liske/needrestart) — flag services that need restart after library updates; CVE-2024-48990 was a reminder to audit it
- [`debsecan`](https://manpages.debian.org/debsecan) — distro-specific CVE scanner
- [Lynis](https://github.com/CISOfy/lynis) (covered below — works equally well here)
- [Ubuntu Security Guide (USG)](https://ubuntu.com/security/certifications/docs/usg) — CIS and DISA-STIG profile automation (Ubuntu Pro)

## RHEL / Fedora Specifics

- [Red Hat Security Hardening Guide (RHEL 9)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/security_hardening/index)
- [SCAP Security Guide (`scap-security-guide` package)](https://github.com/ComplianceAsCode/content) — the upstream of the profiles Red Hat ships
- [OpenSCAP](https://www.open-scap.org/) — `oscap` CLI, ships in RHEL/Fedora base repos
  - `oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis_server_l2 ...`
- [`firewalld`](https://firewalld.org/) — zones, services, rich rules
- [SELinux Coloring Book](https://opensource.com/business/13/11/selinux-policy-guide) — yes, really; best beginner intro
- [`semanage`, `audit2allow`, `setroubleshoot`](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/troubleshooting-problems-related-to-selinux_using-selinux) — the workflow when SELinux denies legitimate access
- [`dnf-automatic`](https://dnf.readthedocs.io/en/latest/automatic.html) for unattended security updates
- [`rpm-ostree`](https://coreos.github.io/rpm-ostree/) — immutable updates on Fedora/RHEL CoreOS, Silverblue
- [Red Hat Insights](https://access.redhat.com/products/red-hat-insights/) — paid predictive analytics + advisories
- RHEL CIS hardening playbook: install `scap-security-guide`, generate a remediation Ansible playbook with `oscap xccdf generate fix --profile ... --fix-type ansible`, apply

---

## Benchmarks & Standards

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/) — Debian, Ubuntu, RHEL, Fedora each have their own; **start here**
- [DISA STIGs](https://public.cyber.mil/stigs/) — DoD-required hardening (overlap with CIS Level 2)
- [SCAP / XCCDF / OVAL](https://csrc.nist.gov/projects/security-content-automation-protocol) — NIST standards that make benchmarks machine-readable
- [NIST SP 800-123](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-123.pdf) — General Server Security
- [NIST SP 800-53](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — control catalog used by FedRAMP, FISMA
- [PCI DSS v4.0](https://www.pcisecuritystandards.org/) — applies anywhere card data lives
- [ANSSI Configuration Recommendations for Linux](https://www.ssi.gouv.fr/uploads/2016/01/linux_configuration-en-v1.2.pdf) — French government, technically dense
- [BSI IT-Grundschutz](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html) — German equivalent

## Automated Assessment & Hardening Tools

### Assessment (read-only)
- [Lynis](https://github.com/CISOfy/lynis) — the de facto starting point; broad checks, distro-aware, plain-English output
- [OpenSCAP](https://www.open-scap.org/) — XCCDF/OVAL profile evaluation
- [`tiger`](https://www.nongnu.org/tiger/) — older, still useful
- [`bastille`](https://en.wikipedia.org/wiki/Bastille_Unix) — interactive hardening tutor (discontinued but conceptually useful)
- [Trivy `--scanners misconfig`](https://aquasecurity.github.io/trivy/) — also does host filesystem scans

### Automated Hardening (with caution — test first)
- [DevSec Hardening Framework](https://dev-sec.io/) — Ansible/Chef/Puppet roles for SSH, OS, MySQL, nginx, Postgres
  - [ansible-collection-hardening](https://github.com/dev-sec/ansible-collection-hardening)
- [ComplianceAsCode (SSG)](https://github.com/ComplianceAsCode/content) — generate Ansible/Bash/Puppet remediation from CIS/STIG profiles
- [OpenSCAP Workbench](https://www.open-scap.org/tools/scap-workbench/) — GUI to tailor profiles and generate remediation
- [Ansible OpenSCAP role (RHEL)](https://github.com/RedHatOfficial/ansible-role-openscap)
- **Watch out:** auto-hardening can break legitimate functionality. Always run in audit mode first, review changes, test in staging.

### File Integrity & Runtime
- [AIDE](https://aide.github.io/)
- [`auditd`](https://github.com/linux-audit/audit-userspace)
- [OSSEC / Wazuh](https://wazuh.com/) — HIDS, log analysis, FIM
- [Falco](https://falco.org/) — eBPF-based runtime detection (also covered in [container-security.md](container-security.md))
- [osquery](https://osquery.io/) — SQL queries against OS state, fleet-friendly
- [auditbeat](https://www.elastic.co/beats/auditbeat) — Elastic's auditd shipper

---

## Configuration Management

The hardening you applied by hand needs to be enforced across the fleet:

- **Ansible** — DevSec roles, ComplianceAsCode-generated playbooks, Red Hat's [`linux-system-roles`](https://github.com/linux-system-roles)
- **Puppet** — `puppet-cis_security_hardening`, modules from PuppetForge
- **Chef** — InSpec for compliance-as-code testing; Chef Hardening cookbooks
- **Salt** — `salt-cis` formulas
- **Image baking** — pre-harden a golden image (Packer + Ansible) so new instances start hardened, not get hardened
- **Immutable infrastructure** — Fedora CoreOS / RHEL CoreOS / Bottlerocket / Flatcar — no SSH, no package manager at runtime, updates by replacing the image

See [iac-and-ci.md](iac-and-ci.md) for how to drive these from CI.

---

## Cloud & Container Host Considerations

Cloud and container hosts are still Linux servers — the rules above apply,
with a few additions:

- **Cloud-init** — runs as root on first boot. Audit your user-data templates; secrets in user-data are visible from the metadata service unless you encrypt them.
- **Instance Metadata Service (IMDS)** — protect access. AWS: enforce IMDSv2 (covered in [aws-security.md](aws-security.md)). GCP: metadata is gated by header (`Metadata-Flavor: Google`) but still accessible from the host.
- **SSM Session Manager / OS Login** — prefer over inbound SSH; no port 22 exposure, full audit trail
- **Container-optimized images** — Bottlerocket (AWS), Container-Optimized OS (GCP COS), Flatcar/Fedora CoreOS — already minimized; mostly transactional updates. Hardening them is mostly *configuring* them.
- **Kubernetes nodes** — the kubelet runs as root. Hardening the *node OS* is what makes [container-security.md](container-security.md) controls actually work — if root on the node is trivial, pod isolation buys you nothing.

---

## Books, Training, Certifications

### Books
- *Linux Hardening in Hostile Networks* — Kyle Rankin
- *Practical Linux Security Cookbook* — Tajinder Kalsi
- *The Linux Command Line* — William Shotts (free, foundational)
- *How Linux Works* — Brian Ward
- *UNIX and Linux System Administration Handbook* — Nemeth, Snyder, Hein, Whaley

### Training & Certifications
- [Linux Foundation — Cybersecurity courses](https://training.linuxfoundation.org/)
- **LPIC-3 Security (303)** — vendor-neutral Linux security
- **Red Hat Certified Engineer (RHCE)** — Ansible-centric, broad RHEL admin
- **Red Hat Certified Specialist in Security: Linux (EX415)** — RHEL-specific hardening exam (uses OpenSCAP, SELinux, etc.)
- **OffSec OSDA / GIAC GCIH** — incident handling perspective complements the hardening side

### Blogs & Newsletters
- [LWN.net](https://lwn.net/) — kernel and distro news; subscription worth it
- [Phoronix Security tag](https://www.phoronix.com/) — kernel security features and benchmarks
- [Debian Security Announcements](https://lists.debian.org/debian-security-announce/)
- [Ubuntu Security Notices](https://ubuntu.com/security/notices)
- [Red Hat Security Blog](https://www.redhat.com/en/blog/channel/security)
- [Fedora Magazine — Security tag](https://fedoramagazine.org/tag/security/)

---

## How This Connects to the Other Files

This file is the foundation; the others build on it:

- **[container-security.md](container-security.md)** — containers share the host kernel. Namespaces, cgroups, capabilities, seccomp, AppArmor/SELinux profiles are kernel features. A container escape lands you in this file's territory. Host hardening (SELinux enforcing, unprivileged_bpf_disabled, module blacklisting, auditd rules) is the difference between "compromised pod" and "compromised cluster."
- **[aws-security.md](aws-security.md)** — EC2 instances, EKS nodes, Bastion hosts, custom AMIs all run a Linux distro. AWS Inspector covers some CVE scanning; the OS-level controls above are still yours to configure. Bottlerocket and AL2023 are pre-hardened starting points, not finished products.
- **[gcp-security.md](gcp-security.md)** — GCE VMs, GKE nodes, COS, and custom images need the same treatment. OS Login replaces SSH key management; Shielded VMs enforce measured boot. Underneath, it's still Debian/Ubuntu/RHEL/COS.
- **[iac-and-ci.md](iac-and-ci.md)** — Jenkins controllers, self-hosted GitHub Actions runners, GitLab Runner hosts are Linux servers with production-grade trust (they hold deploy credentials). Apply this file's controls to them first. Image baking with Packer + Ansible (DevSec roles) is the operational pattern.
- **[security-rfcs.md](security-rfcs.md)** — TLS, SSH, DNSSEC, OAuth — the protocols on the wire — are configured by the daemons this file hardens (`sshd`, `chrony`, `unbound`, nginx/Apache TLS settings).
