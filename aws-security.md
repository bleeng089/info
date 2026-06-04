# AWS Cloud Security — Learning Resources

> **Foundation:** AWS-managed services run *on* Linux (Amazon Linux 2/2023,
> Bottlerocket, RHEL, Ubuntu). Anything you run on EC2 — including EKS
> worker nodes, bastions, and self-managed databases — still needs OS-level
> hardening. The cloud-native controls below assume the host underneath is
> handled per [linux-hardening.md](linux-hardening.md). IMDSv2 enforcement,
> SSM Session Manager over SSH, and Inspector for OS CVE scanning are the
> AWS-specific layers on top.

## Official Documentation

- [AWS Security Documentation Hub](https://docs.aws.amazon.com/security/) — entry point to all AWS security docs
- [AWS Well-Architected Framework — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Security Reference Architecture (AWS SRA)](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [AWS Prescriptive Guidance — Security](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-pillar/welcome.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

## Core Security Services

### Identity & Access
- [IAM (Identity and Access Management)](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) — users, roles, policies
- [IAM Identity Center (formerly SSO)](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [AWS Organizations + SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) — temporary credentials
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)

### Detection & Monitoring
- [GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) — threat detection
- [Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) — findings aggregation
- [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) — API audit logging
- [Detective](https://docs.aws.amazon.com/detective/latest/userguide/detective-investigation.html) — investigation
- [Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) — resource configuration tracking
- [Inspector](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html) — vulnerability scanning

### Data Protection
- [KMS (Key Management Service)](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [CloudHSM](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html)
- [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) — sensitive data discovery
- [ACM (Certificate Manager)](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)

### Network Security
- [VPC Security Groups & NACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security.html)
- [WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
- [Shield (DDoS protection)](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)
- [PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

### Incident Response
- [AWS Security Incident Response Guide](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/welcome.html)

## Certifications

- **AWS Certified Security – Specialty (SCS-C02)** — [exam guide](https://aws.amazon.com/certification/certified-security-specialty/)
- **AWS Certified Solutions Architect – Associate** — covers security fundamentals
- **AWS Certified Cloud Practitioner** — entry-level security awareness

## Training

- [AWS Skill Builder — Security learning plan](https://skillbuilder.aws/) (free + paid)
- [AWS Security Workshops](https://awssecworkshops.com/) — hands-on labs
- [AWS Ramp-Up Guide: Security](https://d1.awsstatic.com/training-and-certification/ramp-up_guides/Ramp-Up_Guide_Security.pdf)
- [AWS re:Inforce session recordings](https://www.youtube.com/@AWSEventsChannel) — annual security conference

## Whitepapers & Best Practices

- [AWS Security Best Practices Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-security-best-practices/welcome.html)
- [Logical Separation on AWS](https://docs.aws.amazon.com/whitepapers/latest/logical-separation/welcome.html)
- [AWS Key Management Service Best Practices](https://docs.aws.amazon.com/whitepapers/latest/kms-best-practices/welcome.html)
- [Encrypting File Data with Amazon EFS](https://docs.aws.amazon.com/whitepapers/latest/efs-encrypted-file-systems/encrypting-file-data-with-amazon-elastic-file-system.html)

## Hands-On Labs & CTFs

- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) — vulnerable AWS environment for offensive learning
- [flaws.cloud](http://flaws.cloud/) and [flaws2.cloud](http://flaws2.cloud/) — guided AWS misconfiguration CTF
- [AWSGoat](https://github.com/ine-labs/AWSGoat) — multi-tier vulnerable AWS application
- [SadCloud](https://github.com/nccgroup/sadcloud) — Terraform for intentionally insecure AWS

## Open-Source Tools

- [Prowler](https://github.com/prowler-cloud/prowler) — security posture assessment
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) — multi-cloud auditing
- [Pacu](https://github.com/RhinoSecurityLabs/pacu) — offensive AWS exploitation framework
- [CloudMapper](https://github.com/duo-labs/cloudmapper) — VPC visualization and analysis
- [aws-nuke](https://github.com/rebuy-de/aws-nuke) — account cleanup
- [Steampipe / Powerpipe](https://steampipe.io/) — query cloud APIs with SQL

## Compliance Frameworks (AWS-specific guidance)

- [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/) — SOC, PCI DSS, HIPAA, FedRAMP, ISO 27001
- [AWS Artifact](https://aws.amazon.com/artifact/) — compliance reports portal
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)

## Books

- *AWS Security* — Dylan Shields (Manning)
- *Security for Cloud Native Applications* — Massimo Bartoletti et al.
- *AWS Penetration Testing* — Karl Gilbert, Benjamin Caudill

## Blogs & Newsletters

- [AWS Security Blog](https://aws.amazon.com/blogs/security/)
- [Last Week in AWS — Security](https://www.lastweekinaws.com/)
- [tl;dr sec](https://tldrsec.com/) — weekly security newsletter (heavy cloud coverage)
- [Cloud Security Podcast](https://cloudsecuritypodcast.tv/)
