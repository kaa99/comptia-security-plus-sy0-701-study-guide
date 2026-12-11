# CompTIA Security+ (SY0-701) Open-Source Study Guide & Cheat Sheet (2026)

A free, community-friendly quick-reference guide, port/cryptography cheat sheet, risk-formula reference, and 4-week roadmap for the **CompTIA Security+ (SY0-701)** certification exam.

> **Disclaimer:** Independent open-source study guide. Not affiliated with or endorsed by CompTIA. Always cross-check against the official [CompTIA Security+ SY0-701 Exam Objectives](https://www.comptia.org/certifications/security).

---

## Table of Contents

- [1. SY0-701 Exam Snapshot](#1-sy0-701-exam-snapshot)
- [2. Official Domain Weights & Practice Links](#2-official-domain-weights--practice-links)
- [3. High-Yield Network Ports (Insecure vs. Secure)](#3-high-yield-network-ports-insecure-vs-secure)
- [4. Cryptography, Hashing & PKI Quick Reference](#4-cryptography-hashing--pki-quick-reference)
- [5. Quantitative Risk & Resilience Formulas](#5-quantitative-risk--resilience-formulas)
- [6. Incident Response Order (6-Step PICERL)](#6-incident-response-order-6-step-picerl)
- [7. Identity, Federation & AAA Protocols](#7-identity-federation--aaa-protocols)
- [8. Included Study Modules](#8-included-study-modules)
- [9. Curated Free Study Resources](#9-curated-free-study-resources)

---

## 1. SY0-701 Exam Snapshot

| Attribute | SY0-701 Specification |
| :--- | :--- |
| **Exam Code** | SY0-701 |
| **Max Questions** | Up to 90 questions (Multiple-Choice + Performance-Based Questions / PBQs) |
| **Time Limit** | 90 minutes |
| **Passing Score** | **750 / 900** (100–900 scaled score; unscored experimental items may be included) |
| **Largest Domain** | **4.0 Security Operations (28%)** |
| **Recommended Pace** | Flag PBQs at the start, finish MCQs in ~65 min, spend ~20–25 min on PBQs |

---

## 2. Official Domain Weights & Practice Links

| Domain | Official Weight | Core Exam Focus | Free Topic Drill |
| :--- | :---: | :--- | :--- |
| **1.0 General Security Concepts** | **12%** | CIA triad, Zero Trust, AAA, security controls, change management, cryptography basics | [Cryptography & PKI Drill](https://freepracticetest.org/exams/comptia-security-plus/practice/cryptography-pki) |
| **2.0 Threats, Vulnerabilities & Mitigations** | **22%** | Threat actors, social engineering, malware, web/application attacks (SQLi, XSS, CSRF), mitigation techniques | [Threats & Vulnerabilities Drill](https://freepracticetest.org/exams/comptia-security-plus/practice/threats-attacks-vulnerabilities) |
| **3.0 Security Architecture** | **18%** | Cloud models, IaC, microsegmentation, Zero Trust architecture, resilience, HA, backups, ICS/SCADA | [Architecture & Design Drill](https://freepracticetest.org/exams/comptia-security-plus/practice/architecture-design) |
| **4.0 Security Operations** | **28%** | Logging/SIEM, SOAR, vulnerability scanning, hardening, IAM, Incident Response (PICERL), digital forensics | [Technologies & Tools Drill](https://freepracticetest.org/exams/comptia-security-plus/practice/technologies-tools) · [IAM Drill](https://freepracticetest.org/exams/comptia-security-plus/practice/identity-access-management) |
| **5.0 Security Program Management & Oversight** | **20%** | Governance, policies, risk formulas (`SLE`/`ALE`), third-party vendor risk, compliance (GDPR, PCI-DSS, HIPAA), audits | [Risk Management & GRC Drill](https://freepracticetest.org/exams/comptia-security-plus/practice/risk-management) |

---

## 3. High-Yield Network Ports (Insecure vs. Secure)

Memorize these pairs — SY0-701 firewall ACL and log-analysis PBQs test them constantly:

| Function | Insecure Protocol / Port | Secure Replacement / Port | Transport |
| :--- | :--- | :--- | :--- |
| File Transfer | FTP (`20` data / `21` ctrl), TFTP (`69`) | SFTP (`22`), FTPS (`989`/`990`) | TCP (`69` is UDP) |
| Remote Shell | Telnet (`23`) | SSH (`22`) | TCP |
| Web Traffic | HTTP (`80`) | HTTPS (`443`) | TCP (QUIC/HTTP3: UDP `443`) |
| Email Sending | SMTP (`25`) | SMTPS (`465`) / Submission TLS (`587`) | TCP |
| Email Retrieval | POP3 (`110`), IMAP (`143`) | POP3S (`995`), IMAPS (`993`) | TCP |
| Directory Lookup | LDAP (`389`) | LDAPS (`636`) | TCP/UDP |
| Network Monitoring | SNMPv1/v2c (`161`/`162`) | SNMPv3 (`161` query / `162` trap) | UDP |
| Log Collection | Syslog (`514` UDP) | Syslog over TLS (`6514` TCP) | UDP / TCP |
| Remote Desktop | RDP (`3389`) — restrict via VPN/jump host | RDP over TLS/VPN (`3389`) | TCP/UDP |
| Name Resolution | DNS (`53` UDP/TCP) | DoT (`853` TCP) / DoH (`443` TCP) | UDP/TCP |
| Windows File Share | SMB (`445`) | SMBv3 with encryption (`445`) | TCP |
| Time Sync / Auth | NTP (`123` UDP) | Kerberos (`88` TCP/UDP) | UDP/TCP |
| AAA Auth | RADIUS (`1812`/`1813` UDP) | TACACS+ (`49` TCP — encrypts entire payload) | UDP / TCP |

---

## 4. Cryptography, Hashing & PKI Quick Reference

| Category | Standard / Algorithm | Exam Rule of Thumb |
| :--- | :--- | :--- |
| **Symmetric (Bulk Data)** | **AES-128 / AES-256** (GCM mode for AEAD), ChaCha20 | Fast; single shared secret key. Use for disk, database, and bulk TLS session traffic. Avoid DES/3DES/RC4. |
| **Asymmetric (Key Exchange & Signatures)** | **RSA (2048+)**, **ECC / ECDSA / Ed25519**, **Diffie-Hellman (ECDHE)** | Key pair (public/private). **ECC** gives equivalent security to RSA with much smaller keys (ideal for mobile/IoT). **ECDHE** provides Perfect Forward Secrecy (PFS). |
| **Cryptographic Hashing** | **SHA-256 / SHA-384 / SHA-3** | One-way fixed-length digest for **integrity** (never confidentiality). Avoid **MD5** and **SHA-1** (collision-broken). |
| **Password Hashing (KDFs)** | **Argon2id**, **bcrypt**, **scrypt**, **PBKDF2** | Intentionally slow + **salt** (unique per user to defeat rainbow tables) + key stretching. |
| **Digital Signature** | Hash message → **Encrypt hash with SENDER's PRIVATE key** | Proves **Integrity + Authentication + Non-Repudiation** (verified with sender's public key). |
| **PKI Revocation** | **CRL** (periodic list) vs. **OCSP** (real-time check) vs. **OCSP Stapling** | **OCSP Stapling** lets the web server attach a signed, timestamped CA response so clients don't leak browsing habits to the CA. |
| **Encryption in Use** | **Homomorphic Encryption** / Trusted Execution Environments (TEE) | Allows computation on encrypted data without decrypting it first. |

---

## 5. Quantitative Risk & Resilience Formulas

| Metric | Formula / Definition | Quick Example |
| :--- | :--- | :--- |
| **SLE** (Single Loss Expectancy) | `SLE = AV × EF` (Asset Value × Exposure Factor) | \$100,000 server × 30% damage = **\$30,000** |
| **ALE** (Annualized Loss Expectancy) | `ALE = SLE × ARO` (Annualized Rate of Occurrence) | \$30,000 × 0.5 (once every 2 yrs) = **\$15,000/yr** |
| **Control Justification** | Buy control if `Control Annual Cost < (ALE_before − ALE_after)` | Never spend \$20,000/yr to prevent a \$15,000/yr ALE |
| **RTO** (Recovery Time Objective) | Max tolerable **downtime** before business harm | "Systems must be back online within 4 hours" |
| **RPO** (Recovery Point Objective) | Max tolerable **data loss** (determines backup frequency) | "Max 15 minutes of lost transactions" → 15-min snapshots |
| **MTBF** (Mean Time Between Failures) | Average operational uptime between failures (reliability) | Higher is better |
| **MTTR** (Mean Time To Repair) | Average time to restore a failed system | Lower is better |

### Backup Types Speed Cheat Table

| Backup Type | Backup Speed | Restore Speed | Clears Archive Bit? | Restore Requirement |
| :--- | :---: | :---: | :---: | :--- |
| **Full** | Slowest | Fastest | Yes | Only the latest Full backup |
| **Differential** | Medium | Fast | **No** | Last Full + **latest Differential** (2 sets) |
| **Incremental** | Fastest | Slowest | **Yes** | Last Full + **every Incremental** since last Full |

---

## 6. Incident Response Order (6-Step PICERL)

Memorize the exact NIST / CompTIA sequence — scenario questions frequently ask *"What should the analyst do FIRST / NEXT?"*:

1. **Preparation** — Playbooks, IR team roles, logging/SIEM baselines, tabletop exercises, jump kits.
2. **Detection & Analysis (Identification)** — Triage SIEM alerts, validate indicators of compromise (IoCs), determine scope, declare incident.
3. **Containment** — Stop lateral movement immediately (isolate host via EDR/VLAN quarantine, revoke tokens) **without destroying volatile RAM evidence**.
4. **Eradication** — Remove root cause (wipe & re-image, patch vulnerability, remove persistence mechanisms).
5. **Recovery** — Restore from clean verified backups, reset credentials, monitor closely in production.
6. **Lessons Learned (Post-Incident Activity)** — Blameless post-mortem, update playbooks/detections, close gaps.

> **Order of Volatility (Forensics):** Collect most volatile first → `CPU Registers/Cache` → `RAM / Memory` → `Network State & Running Processes` → `Local Disk / SSD` → `Remote Logs` → `Archival Backups`.

---

## 7. Identity, Federation & AAA Protocols

| Protocol | Format / Mechanism | Primary Use Case |
| :--- | :--- | :--- |
| **SAML 2.0** | XML assertions | Enterprise browser **SSO** between Identity Provider (IdP) and Service Provider (SP) |
| **OAuth 2.0** | JSON / Bearer Access Tokens | **Authorization** (delegated API access — *"Allow App X to read my calendar"*) |
| **OpenID Connect (OIDC)** | JSON / **ID Token (JWT)** layered on OAuth 2.0 | Modern **Authentication** for mobile & web apps (*"Sign in with Google/Microsoft"*) |
| **Kerberos** | Symmetric tickets (TGT / TGS) on port `88` | Active Directory internal SSO (requires synchronized time via NTP within 5 min) |
| **RADIUS** | UDP `1812`/`1813`, encrypts **password only** | Wi-Fi (802.1X / WPA3-Enterprise) and VPN authentication |
| **TACACS+** | TCP `49`, encrypts **entire payload**, separates A-A-A | Network device administration (Cisco routers/switches) |

---

## 8. Included Study Modules

- [`study-plan-4-weeks.md`](./study-plan-4-weeks.md) — Day-by-day 4-week SY0-701 schedule + PBQ survival checklist
- [`acronyms-top-50.md`](./acronyms-top-50.md) — Top 50 highest-yield SY0-701 acronyms grouped by domain

---

## 9. Curated Free Study Resources

### Official & Community Essentials
- **Official Exam Blueprint:** [CompTIA Security+ SY0-701 Objectives PDF](https://www.comptia.org/certifications/security) — treat this as your master checklist; every question maps directly to a bullet on this PDF.
- **Free Video Course:** [Professor Messer SY0-701 Video Training](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/) — complete, objective-by-objective free video playlist.
- **Incident Response Reference:** [NIST SP 800-61 (Computer Security Incident Handling Guide)](https://csrc.nist.gov/publications/sp800) — primary standard behind SY0-701 Domain 4 IR questions.

### Free Zero-Login Interactive Tools (FreePracticeTest.org)
- **Full Practice Hub & Domain Drills:** [CompTIA Security+ Practice Tests](https://freepracticetest.org/exams/comptia-security-plus)
- **Timed Mock Exam Simulator:** [Security+ Full-Length Mock Test](https://freepracticetest.org/exams/comptia-security-plus/mock-test)
- **Printable Web Cheat Sheet:** [SY0-701 Ports, Crypto, Risk & IR Cheat Sheet](https://freepracticetest.org/exams/comptia-security-plus/cheat-sheet)
- **Active-Recall Flashcards:** [Zero-Login SY0-701 Flashcard Deck](https://freepracticetest.org/exams/comptia-security-plus/flashcards)
- **Scaled Score Estimator:** [Security+ 750/900 Score Calculator](https://freepracticetest.org/exams/comptia-security-plus/score-calculator)
- **Career Path & Courses:** [Security+ vs. CISSP Guide](https://freepracticetest.org/compare/comptia-security-plus-vs-cissp) · [2026 Security+ Study Resources Comparison](https://freepracticetest.org/exams/comptia-security-plus/best-courses)

---

## Contributing

Found an outdated port, typo, or a high-yield SY0-701 mnemonic worth sharing? Pull requests and issues are welcome! Licensed under [MIT](./LICENSE).
