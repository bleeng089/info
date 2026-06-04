# Security RFCs — Foundations of Cloud Security

IETF RFCs and related standards behind the protocols and primitives used in
AWS, GCP, and cloud environments generally. Read these to understand the
*why* behind the security controls cloud providers expose.

## Transport Security (TLS / DTLS)

- [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446) — TLS 1.3
- [RFC 5246](https://datatracker.ietf.org/doc/html/rfc5246) — TLS 1.2 (still widely deployed)
- [RFC 9325](https://datatracker.ietf.org/doc/html/rfc9325) — Recommendations for Secure Use of TLS and DTLS (BCP 195)
- [RFC 7457](https://datatracker.ietf.org/doc/html/rfc7457) — Summarizing Known Attacks on TLS and DTLS
- [RFC 6066](https://datatracker.ietf.org/doc/html/rfc6066) — TLS Extensions (SNI, etc.)
- [RFC 7301](https://datatracker.ietf.org/doc/html/rfc7301) — ALPN
- [RFC 8447](https://datatracker.ietf.org/doc/html/rfc8447) — IANA registry updates for TLS
- [RFC 8879](https://datatracker.ietf.org/doc/html/rfc8879) — TLS Certificate Compression
- [RFC 9001](https://datatracker.ietf.org/doc/html/rfc9001) — Using TLS to Secure QUIC

## PKI / Certificates

- [RFC 5280](https://datatracker.ietf.org/doc/html/rfc5280) — X.509 PKI Certificate and CRL Profile
- [RFC 6960](https://datatracker.ietf.org/doc/html/rfc6960) — OCSP
- [RFC 6962](https://datatracker.ietf.org/doc/html/rfc6962) — Certificate Transparency
- [RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555) — ACME (Let's Encrypt protocol)
- [RFC 7469](https://datatracker.ietf.org/doc/html/rfc7469) — HTTP Public Key Pinning (deprecated, but useful context)
- [RFC 6125](https://datatracker.ietf.org/doc/html/rfc6125) — Server Identity verification in TLS
- [RFC 8657](https://datatracker.ietf.org/doc/html/rfc8657) — CAA Record Extensions for ACME

## Identity, Authentication, Authorization

### OAuth 2.0 & 2.1
- [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749) — The OAuth 2.0 Authorization Framework
- [RFC 6750](https://datatracker.ietf.org/doc/html/rfc6750) — Bearer Token Usage
- [RFC 6819](https://datatracker.ietf.org/doc/html/rfc6819) — OAuth 2.0 Threat Model and Security Considerations
- [RFC 8252](https://datatracker.ietf.org/doc/html/rfc8252) — OAuth 2.0 for Native Apps (BCP 212)
- [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636) — PKCE
- [RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628) — Device Authorization Grant
- [RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693) — OAuth 2.0 Token Exchange
- [RFC 9126](https://datatracker.ietf.org/doc/html/rfc9126) — Pushed Authorization Requests (PAR)
- [RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449) — DPoP (Demonstrating Proof-of-Possession)
- [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) — OAuth 2.0 Security Best Current Practice
- [draft-ietf-oauth-v2-1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) — OAuth 2.1 (in progress)

### OpenID Connect / SAML
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — not an RFC but a key spec
- [SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS standard
- [RFC 7522](https://datatracker.ietf.org/doc/html/rfc7522) — SAML 2.0 Profile for OAuth 2.0

### JOSE / JWT
- [RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515) — JSON Web Signature (JWS)
- [RFC 7516](https://datatracker.ietf.org/doc/html/rfc7516) — JSON Web Encryption (JWE)
- [RFC 7517](https://datatracker.ietf.org/doc/html/rfc7517) — JSON Web Key (JWK)
- [RFC 7518](https://datatracker.ietf.org/doc/html/rfc7518) — JSON Web Algorithms (JWA)
- [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) — JSON Web Token (JWT)
- [RFC 8725](https://datatracker.ietf.org/doc/html/rfc8725) — JWT Best Current Practices

### HTTP Authentication
- [RFC 7235](https://datatracker.ietf.org/doc/html/rfc7235) — HTTP/1.1 Authentication
- [RFC 7615](https://datatracker.ietf.org/doc/html/rfc7615) — Authentication-Info Header
- [RFC 7616](https://datatracker.ietf.org/doc/html/rfc7616) — HTTP Digest Access Authentication
- [RFC 7617](https://datatracker.ietf.org/doc/html/rfc7617) — HTTP Basic Authentication

### SCIM (User Provisioning)
- [RFC 7642](https://datatracker.ietf.org/doc/html/rfc7642) — SCIM: Definitions, Overview, Concepts
- [RFC 7643](https://datatracker.ietf.org/doc/html/rfc7643) — SCIM Core Schema
- [RFC 7644](https://datatracker.ietf.org/doc/html/rfc7644) — SCIM Protocol

## Cryptographic Primitives

- [RFC 8017](https://datatracker.ietf.org/doc/html/rfc8017) — RSA PKCS #1 v2.2
- [RFC 6979](https://datatracker.ietf.org/doc/html/rfc6979) — Deterministic ECDSA
- [RFC 8032](https://datatracker.ietf.org/doc/html/rfc8032) — EdDSA (Ed25519, Ed448)
- [RFC 7748](https://datatracker.ietf.org/doc/html/rfc7748) — X25519 and X448 (elliptic curves)
- [RFC 5869](https://datatracker.ietf.org/doc/html/rfc5869) — HKDF
- [RFC 2104](https://datatracker.ietf.org/doc/html/rfc2104) — HMAC
- [RFC 5116](https://datatracker.ietf.org/doc/html/rfc5116) — AEAD Interface
- [RFC 7539 / RFC 8439](https://datatracker.ietf.org/doc/html/rfc8439) — ChaCha20 and Poly1305
- [RFC 3394](https://datatracker.ietf.org/doc/html/rfc3394) — AES Key Wrap
- [RFC 5288](https://datatracker.ietf.org/doc/html/rfc5288) — AES-GCM Cipher Suites for TLS
- [RFC 2898 / RFC 8018](https://datatracker.ietf.org/doc/html/rfc8018) — PKCS #5 / PBKDF2
- [RFC 9106](https://datatracker.ietf.org/doc/html/rfc9106) — Argon2 password hashing
- [RFC 7914](https://datatracker.ietf.org/doc/html/rfc7914) — scrypt

## Web Security

- [RFC 6797](https://datatracker.ietf.org/doc/html/rfc6797) — HSTS (HTTP Strict Transport Security)
- [RFC 7034](https://datatracker.ietf.org/doc/html/rfc7034) — X-Frame-Options
- [RFC 6454](https://datatracker.ietf.org/doc/html/rfc6454) — The Web Origin Concept
- [RFC 6265](https://datatracker.ietf.org/doc/html/rfc6265) — HTTP State Management Mechanism (Cookies)
- [RFC 6265bis](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — Cookies (SameSite, etc.)
- [RFC 7034](https://datatracker.ietf.org/doc/html/rfc7034) — X-Frame-Options
- W3C — [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/)
- W3C — [Subresource Integrity](https://www.w3.org/TR/SRI/)
- W3C — [Fetch Metadata Request Headers](https://www.w3.org/TR/fetch-metadata/)

## DNS Security

- [RFC 4033](https://datatracker.ietf.org/doc/html/rfc4033) — DNSSEC Introduction and Requirements
- [RFC 4034](https://datatracker.ietf.org/doc/html/rfc4034) — DNSSEC Resource Records
- [RFC 4035](https://datatracker.ietf.org/doc/html/rfc4035) — DNSSEC Protocol Modifications
- [RFC 6698](https://datatracker.ietf.org/doc/html/rfc6698) — DANE: TLSA Records
- [RFC 7858](https://datatracker.ietf.org/doc/html/rfc7858) — DNS over TLS (DoT)
- [RFC 8484](https://datatracker.ietf.org/doc/html/rfc8484) — DNS over HTTPS (DoH)
- [RFC 8659](https://datatracker.ietf.org/doc/html/rfc8659) — DNS CAA Resource Record
- [RFC 9460](https://datatracker.ietf.org/doc/html/rfc9460) — SVCB and HTTPS DNS Resource Records

## Email Authentication

- [RFC 7208](https://datatracker.ietf.org/doc/html/rfc7208) — SPF
- [RFC 6376](https://datatracker.ietf.org/doc/html/rfc6376) — DKIM
- [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489) — DMARC
- [RFC 8460](https://datatracker.ietf.org/doc/html/rfc8460) — SMTP TLS Reporting
- [RFC 8461](https://datatracker.ietf.org/doc/html/rfc8461) — SMTP MTA Strict Transport Security (MTA-STS)

## IPsec / VPN

- [RFC 4301](https://datatracker.ietf.org/doc/html/rfc4301) — IPsec Architecture
- [RFC 7296](https://datatracker.ietf.org/doc/html/rfc7296) — IKEv2
- [RFC 8221](https://datatracker.ietf.org/doc/html/rfc8221) — Cryptographic Algorithm Implementation Requirements for ESP and AH
- [RFC 8247](https://datatracker.ietf.org/doc/html/rfc8247) — Algorithm Implementation Requirements for IKEv2

## SSH

- [RFC 4251](https://datatracker.ietf.org/doc/html/rfc4251) — SSH Protocol Architecture
- [RFC 4252](https://datatracker.ietf.org/doc/html/rfc4252) — SSH Authentication
- [RFC 4253](https://datatracker.ietf.org/doc/html/rfc4253) — SSH Transport Layer
- [RFC 4254](https://datatracker.ietf.org/doc/html/rfc4254) — SSH Connection Protocol

## Tokens, Capabilities, and Newer Standards

- [RFC 8705](https://datatracker.ietf.org/doc/html/rfc8705) — OAuth 2.0 Mutual TLS Client Authentication
- [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068) — JWT Profile for OAuth 2.0 Access Tokens
- [RFC 8392](https://datatracker.ietf.org/doc/html/rfc8392) — CBOR Web Token (CWT)
- [RFC 8747](https://datatracker.ietf.org/doc/html/rfc8747) — Proof-of-Possession Key Semantics for CWT
- [RFC 9334](https://datatracker.ietf.org/doc/html/rfc9334) — Remote ATtestation procedureS (RATS) Architecture

## Logging, Audit & Operational Security

- [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424) — Syslog Protocol
- [RFC 5425](https://datatracker.ietf.org/doc/html/rfc5425) — TLS Transport for Syslog
- [RFC 3164](https://datatracker.ietf.org/doc/html/rfc3164) — BSD Syslog (legacy)
- [RFC 5905](https://datatracker.ietf.org/doc/html/rfc5905) — NTPv4
- [RFC 8915](https://datatracker.ietf.org/doc/html/rfc8915) — Network Time Security for NTP

## Software Supply Chain & Integrity

- [RFC 9162](https://datatracker.ietf.org/doc/html/rfc9162) — Certificate Transparency v2
- [SLSA Framework](https://slsa.dev/) — Supply-chain Levels for Software Artifacts (not an RFC)
- [in-toto specification](https://github.com/in-toto/docs) — supply chain attestation
- [Sigstore](https://docs.sigstore.dev/) — signing, transparency for OSS

## Process / Operational

- [RFC 2350](https://datatracker.ietf.org/doc/html/rfc2350) — Expectations for Computer Security Incident Response
- [RFC 9116](https://datatracker.ietf.org/doc/html/rfc9116) — security.txt — A File Format to Aid in Security Vulnerability Disclosure
- [RFC 8615](https://datatracker.ietf.org/doc/html/rfc8615) — Well-Known URIs

## Where the Cloud Providers Use These

- **AWS SigV4** request signing — built on HMAC-SHA256 (RFC 2104) and SHA-2 (FIPS 180-4)
- **AWS / GCP IAM federation** — uses OIDC (built atop OAuth 2.0 RFCs above) and SAML
- **TLS termination** in ALB, CloudFront, Cloud Load Balancing — RFC 8446 / 5246
- **ACM / Google Certificate Manager** — issue certs profiled by RFC 5280, often via ACME (RFC 8555)
- **KMS envelope encryption** — AES-GCM (RFC 5288), key wrap (RFC 3394)
- **Route 53 / Cloud DNS DNSSEC** — RFC 4033–4035, CAA via RFC 8659
- **Workload Identity Federation (GCP) / IAM Roles Anywhere (AWS)** — OIDC + RFC 8693 token exchange
