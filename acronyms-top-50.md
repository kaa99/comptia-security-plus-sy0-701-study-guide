# Top 50 High-Yield CompTIA Security+ (SY0-701) Acronyms

CompTIA frequently writes answer choices using **acronyms only** without expanding them. Being able to decode every acronym below in under 2 seconds is one of the fastest score boosters on SY0-701.

---

## Cryptography & PKI
| Acronym | Meaning | Exam Trigger |
| :--- | :--- | :--- |
| **AES** | Advanced Encryption Standard | Modern symmetric bulk encryption (128/192/256-bit) |
| **PKI** | Public Key Infrastructure | Framework managing digital certificates and CAs |
| **CA** | Certificate Authority | Trusted entity that signs/issues X.509 certificates |
| **CSR** | Certificate Signing Request | File sent to a CA containing public key + identity info |
| **CRL** | Certificate Revocation List | Periodically downloaded list of revoked certs |
| **OCSP** | Online Certificate Status Protocol | Real-time certificate validity check |
| **HSM** | Hardware Security Module | Dedicated tamper-resistant hardware for root key storage |
| **TPM** | Trusted Platform Module | On-motherboard crypto chip (BitLocker keys, measured boot) |
| **HMAC** | Hash-Based Message Authentication Code | Hash + shared secret key = integrity + authenticity |
| **PFS** | Perfect Forward Secrecy | Ephemeral session keys (ECDHE) protect past traffic if private key leaks |

## Network & Cloud Architecture
| Acronym | Meaning | Exam Trigger |
| :--- | :--- | :--- |
| **SASE** | Secure Access Service Edge | Cloud-delivered convergence of SD-WAN + Zero Trust security |
| **SD-WAN** | Software-Defined Wide Area Network | Centralized software control of branch/cloud WAN links |
| **CASB** | Cloud Access Security Broker | Enforces security policy & detects shadow IT across SaaS apps |
| **WAF** | Web Application Firewall | Layer 7 inspection stopping SQLi, XSS, and OWASP Top 10 |
| **NGFW** | Next-Generation Firewall | Deep packet inspection + application awareness + IPS |
| **NAC** | Network Access Control | Checks endpoint posture (patches/AV) before granting LAN access |
| **VPN** | Virtual Private Network | Encrypted tunnel (IPsec / WireGuard / TLS) |
| **IPsec** | Internet Protocol Security | Layer 3 VPN suite (AH = integrity only; ESP = confidentiality + integrity) |
| **VLAN** | Virtual Local Area Network | Layer 2 logical network segmentation |
| **IaC** | Infrastructure as Code | Provisioning cloud infra via code (Terraform, CloudFormation) |
| **ICS / SCADA** | Industrial Control Systems / Supervisory Control and Data Acquisition | Operational Technology (OT) environments where availability & safety are paramount |

## Threats & Application Security
| Acronym | Meaning | Exam Trigger |
| :--- | :--- | :--- |
| **SQLi** | SQL Injection | Unsanitized input manipulating database queries → fix with **parameterized queries** |
| **XSS** | Cross-Site Scripting | Injecting malicious JavaScript into victim browser → fix with **output encoding & CSP** |
| **CSRF / XSRF** | Cross-Site Request Forgery | Tricking authenticated user's browser into unintended state-changing requests → fix with **anti-CSRF tokens & SameSite cookies** |
| **DDoS** | Distributed Denial of Service | Botnet overwhelming availability (SYN flood, DNS/NTP amplification) |
| **APT** | Advanced Persistent Threat | Well-funded, stealthy, long-term adversary (often nation-state) |
| **IoC** | Indicator of Compromise | Forensic artifact proving a breach occurred (file hash, C2 IP, registry key) |
| **RAT** | Remote Access Trojan | Malware giving attacker covert remote control |
| **BEC** | Business Email Compromise | Impersonating executives/vendors to authorize fraudulent wire transfers |

## Security Operations & Incident Response
| Acronym | Meaning | Exam Trigger |
| :--- | :--- | :--- |
| **SIEM** | Security Information and Event Management | Centralized log aggregation, correlation, and alerting |
| **SOAR** | Security Orchestration, Automation, and Response | Automated incident playbooks & ticket enrichment |
| **EDR / XDR** | Endpoint / Extended Detection and Response | Behavioral endpoint monitoring, threat hunting, instant host isolation |
| **DLP** | Data Loss Prevention | Blocks unauthorized exfiltration of PII/PCI/IP via email, USB, or cloud |
| **FIM** | File Integrity Monitoring | Alerts on unauthorized changes to critical OS/config files |
| **CVE** | Common Vulnerabilities and Exposures | Public unique ID for a known vulnerability (e.g., `CVE-2024-xxxx`) |
| **CVSS** | Common Vulnerability Scoring System | 0.0–10.0 severity rating for vulnerabilities |
| **SCAP** | Security Content Automation Protocol | Standardized automated compliance/vulnerability checking |
| **OSINT** | Open-Source Intelligence | Passive recon using publicly available records (WHOIS, Shodan, DNS) |

## IAM, Governance, Risk & Compliance (GRC)
| Acronym | Meaning | Exam Trigger |
| :--- | :--- | :--- |
| **IAM** | Identity and Access Management | Lifecycle governance of digital identities and permissions |
| **PAM** | Privileged Access Management | Vaulting, session recording, and Just-in-Time (JIT) elevation for admins |
| **MFA** | Multi-Factor Authentication | Combining 2+ distinct factors (Know / Have / Are) |
| **SSO** | Single Sign-On | Authenticate once to access multiple connected apps |
| **RBAC / ABAC** | Role-Based / Attribute-Based Access Control | RBAC assigns by job role; ABAC evaluates dynamic attributes (time, location, device) |
| **BIA** | Business Impact Analysis | Identifies mission-critical functions, MTD, RTO, and RPO |
| **BCP / DRP** | Business Continuity / Disaster Recovery Plan | BCP keeps business operating; DRP restores IT systems |
| **SLE / ALE** | Single / Annualized Loss Expectancy | `SLE = AV × EF`; `ALE = SLE × ARO` |
| **SLA** | Service-Level Agreement | Binding uptime/response commitment with vendor |
| **NDA / MSA / MOU** | Non-Disclosure / Master Service / Memorandum of Understanding | Legal agreements governing confidentiality, vendor terms, and non-binding intent |
| **GDPR** | General Data Protection Regulation | EU privacy law (right to be forgotten, 72-hour breach notice) |
| **PCI-DSS** | Payment Card Industry Data Security Standard | Contractual standard for storing/processing credit card data |

---

Want to drill these interactively? Practice with [Zero-Login Security+ Flashcards](https://freepracticetest.org/exams/comptia-security-plus/flashcards) or test your readiness on the [SY0-701 Mock Test](https://freepracticetest.org/exams/comptia-security-plus/mock-test).
