# GCP Cloud Security — Learning Resources

> **Foundation:** GCP compute (GCE, GKE nodes, Cloud Workstations) runs on
> Linux — Container-Optimized OS (COS), Ubuntu, RHEL, Debian, or custom
> images. The OS-level hardening in [linux-hardening.md](linux-hardening.md)
> still applies; GCP layers OS Login (replacing SSH key management),
> Shielded VMs (measured boot), Confidential VMs (memory encryption), and
> VM Manager / OS Config (patch management) on top of it.

## Official Documentation

- [Google Cloud Security Documentation](https://cloud.google.com/docs/security)
- [Google Cloud Architecture Framework — Security](https://cloud.google.com/architecture/framework/security)
- [Google Cloud Security Foundations Blueprint](https://cloud.google.com/architecture/security-foundations)
- [Enterprise Foundations Blueprint](https://cloud.google.com/architecture/security-foundations/summary) — landing zone reference
- [Google Cloud Shared Responsibility / Shared Fate Model](https://cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate)
- [Trusting your data with Google Cloud](https://cloud.google.com/security/overview/whitepaper)

## Core Security Services

### Identity & Access
- [Cloud IAM](https://cloud.google.com/iam/docs/overview) — principals, roles, policies
- [Cloud Identity](https://cloud.google.com/identity/docs/overview) — users and groups
- [Workforce Identity Federation](https://cloud.google.com/iam/docs/workforce-identity-federation)
- [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [Organization Policy Service](https://cloud.google.com/resource-manager/docs/organization-policy/overview)
- [IAM Recommender / Policy Analyzer](https://cloud.google.com/policy-intelligence/docs)
- [Access Context Manager](https://cloud.google.com/access-context-manager/docs/overview)

### Detection & Monitoring
- [Security Command Center (SCC)](https://cloud.google.com/security-command-center/docs/security-command-center-overview) — central security posture
- [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit) — Admin Activity, Data Access, System Event, Policy Denied
- [Cloud Logging](https://cloud.google.com/logging/docs)
- [Chronicle / Google SecOps](https://cloud.google.com/chronicle/docs) — SIEM/SOAR
- [Event Threat Detection](https://cloud.google.com/security-command-center/docs/concepts-event-threat-detection-overview)
- [Container Threat Detection](https://cloud.google.com/security-command-center/docs/concepts-container-threat-detection-overview)

### Data Protection
- [Cloud KMS](https://cloud.google.com/kms/docs)
- [Cloud HSM](https://cloud.google.com/kms/docs/hsm)
- [Cloud External Key Manager (EKM)](https://cloud.google.com/kms/docs/ekm)
- [Secret Manager](https://cloud.google.com/secret-manager/docs)
- [Sensitive Data Protection (formerly DLP)](https://cloud.google.com/sensitive-data-protection/docs)
- [Confidential Computing / Confidential VMs](https://cloud.google.com/confidential-computing)
- [Certificate Manager](https://cloud.google.com/certificate-manager/docs)
- [Certificate Authority Service (CAS)](https://cloud.google.com/certificate-authority-service/docs)

### Network Security
- [VPC Service Controls](https://cloud.google.com/vpc-service-controls/docs/overview) — data exfiltration controls
- [Cloud Armor](https://cloud.google.com/armor/docs) — WAF and DDoS
- [Cloud NGFW (Next Gen Firewall)](https://cloud.google.com/firewall/docs)
- [Private Service Connect](https://cloud.google.com/vpc/docs/private-service-connect)
- [Identity-Aware Proxy (IAP)](https://cloud.google.com/iap/docs/concepts-overview)
- [BeyondCorp Enterprise](https://cloud.google.com/beyondcorp-enterprise/docs)

### Software Supply Chain
- [Binary Authorization](https://cloud.google.com/binary-authorization/docs)
- [Artifact Analysis (Container Analysis)](https://cloud.google.com/artifact-analysis/docs)
- [Assured Open Source Software](https://cloud.google.com/assured-open-source-software/docs)
- [Software Delivery Shield](https://cloud.google.com/software-supply-chain-security/docs/overview)

## Certifications

- **Google Cloud Professional Cloud Security Engineer** — [exam guide](https://cloud.google.com/learn/certification/cloud-security-engineer)
- **Google Cloud Professional Cloud Architect** — covers security design
- **Google Cloud Digital Leader** — fundamentals

## Training

- [Google Cloud Skills Boost — Security Learning Path](https://www.cloudskillsboost.google/paths/19)
- [Coursera — Security in Google Cloud Specialization](https://www.coursera.org/specializations/security-google-cloud-platform)
- [Google Cloud Security Talks](https://cloudonair.withgoogle.com/events/security-talks) — recurring virtual event
- [Google Cloud Next session library](https://cloud.withgoogle.com/next) — security track

## Whitepapers & Best Practices

- [Google Infrastructure Security Design Overview](https://cloud.google.com/docs/security/infrastructure/design)
- [Encryption at Rest in Google Cloud](https://cloud.google.com/docs/security/encryption/default-encryption)
- [Encryption in Transit in Google Cloud](https://cloud.google.com/docs/security/encryption-in-transit)
- [BeyondCorp — A New Approach to Enterprise Security](https://research.google/pubs/pub43231/)
- [BeyondProd — A new approach to cloud-native security](https://cloud.google.com/docs/security/beyondprod)
- [Google Cloud Threat Horizons reports](https://cloud.google.com/blog/products/identity-security)

## Hands-On Labs & CTFs

- [GCPGoat](https://github.com/ine-labs/GCPGoat) — vulnerable GCP environment
- [Thunder CTF](https://thunder-ctf.cloud/) — GCP-focused CTF
- [Google Cloud Skills Boost — Quests](https://www.cloudskillsboost.google/) — hands-on labs
- [Google CTF](https://capturetheflag.withgoogle.com/) — annual general-purpose CTF

## Open-Source Tools

- [Forseti Security](https://forsetisecurity.org/) — policy and inventory (now community-maintained; SCC supersedes much of it)
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) — multi-cloud auditing (covers GCP)
- [GCPBucketBrute](https://github.com/RhinoSecurityLabs/GCPBucketBrute) — bucket enumeration
- [gcp_enum](https://gitlab.com/gitlab-com/gl-security/security-tech-notes/gcp-tech-notes/gcp_enum) — recon
- [Hayat](https://github.com/DenizParlak/hayat) — GCP auditing
- [Steampipe — GCP plugin](https://hub.steampipe.io/plugins/turbot/gcp)
- [Cloud Security Suite (cs-suite)](https://github.com/SecurityFTW/cs-suite)

## Compliance Frameworks (GCP-specific guidance)

- [Google Cloud Compliance offerings](https://cloud.google.com/security/compliance/offerings) — SOC, PCI DSS, HIPAA, FedRAMP, ISO 27001/27017/27018
- [Compliance Reports Manager](https://cloud.google.com/security/compliance/compliance-reports-manager)
- [CIS Google Cloud Platform Foundation Benchmark](https://www.cisecurity.org/benchmark/google_cloud_computing_platform)
- [Assured Workloads](https://cloud.google.com/security/products/assured-workloads) — regulated workload controls

## Books

- *Google Cloud Platform Security: A Practitioner's Guide* — Aaron Lockhart
- *Building Secure and Reliable Systems* — Heather Adkins et al. (Google SRE book, free online: https://sre.google/books/building-secure-reliable-systems/)
- *Site Reliability Engineering* (free online) — security-relevant chapters

## Blogs & Newsletters

- [Google Cloud Security Blog](https://cloud.google.com/blog/products/identity-security)
- [Mandiant blog](https://www.mandiant.com/resources/blog) — Google-owned threat intelligence
- [Project Zero](https://googleprojectzero.blogspot.com/) — Google's offensive security research
- [Cloud Security Podcast by Google](https://cloud.withgoogle.com/cloudsecurity/podcast)
