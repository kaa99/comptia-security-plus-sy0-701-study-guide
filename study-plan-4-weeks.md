# 4-Week CompTIA Security+ (SY0-701) Study Plan

Designed for **~1.5 to 2 hours/day** (or ~12 hours/week). Adjust proportionally if you have IT networking background (2–3 weeks) or are transitioning into cybersecurity (6–8 weeks).

---

## Week 1 — Foundations & Threats (Domains 1.0 + 2.0 · 34% of Exam)

- **Days 1–2:** Domain 1.0 (CIA triad, control categories/types, Zero Trust control plane vs. data plane, change management, gap analysis).
- **Days 3–4:** Cryptography basics (symmetric vs. asymmetric, hashing, salting, PKI, certificates, OCSP stapling).
- **Days 5–6:** Domain 2.0 (Threat actors & motivations, social engineering vectors, malware types, web attacks: SQLi, XSS, CSRF, buffer overflow, race conditions, directory traversal).
- **Day 7:** Drill [Threats, Attacks & Vulnerabilities](https://freepracticetest.org/exams/comptia-security-plus/practice/threats-attacks-vulnerabilities) and [Cryptography & PKI](https://freepracticetest.org/exams/comptia-security-plus/practice/cryptography-pki). Review every wrong option—not just the right one.

## Week 2 — Security Architecture (Domain 3.0 · 18% of Exam)

- **Days 8–9:** Cloud security models (IaaS/PaaS/SaaS shared responsibility), IaC, serverless, containers, microservices, SD-WAN, SASE.
- **Days 10–11:** Network architecture (DMZ/screened subnet, jump box, Bastion, microsegmentation, NAC, 802.1X, WAF, reverse proxy, IDS vs. IPS placement).
- **Days 12–13:** Resilience & recovery (RAID 0/1/5/6/10, hot/warm/cold sites, UPS/generators, Full vs. Differential vs. Incremental backups, 3-2-1 backup rule).
- **Day 14:** Drill [Architecture & Design](https://freepracticetest.org/exams/comptia-security-plus/practice/architecture-design) + memorize the [Top 50 Acronyms](./acronyms-top-50.md).

## Week 3 — Security Operations (Domain 4.0 · 28% — Biggest Domain!)

- **Days 15–16:** Hardening & vulnerability management (CVE/CVSS scoring, credentialed vs. non-credentialed scans, false positives vs. false negatives, compensating controls).
- **Days 17–18:** SIEM, SOAR, EDR/XDR, DLP, netflow, firewall ACL reading (explicit allow / implicit deny), wireless security (WPA3-SAE, RADIUS, EAP-TLS).
- **Days 19–20:** IAM & Federation (RBAC/ABAC/MAC/DAC, PAM/JIT, SAML vs. OAuth 2.0 vs. OIDC, Kerberos, SSO) + Incident Response (6-step PICERL, chain of custody, legal hold, order of volatility).
- **Day 21:** Drill [Technologies & Tools](https://freepracticetest.org/exams/comptia-security-plus/practice/technologies-tools) and [Identity & Access Management](https://freepracticetest.org/exams/comptia-security-plus/practice/identity-access-management).

## Week 4 — GRC, Timed Mocks & PBQ Readiness (Domain 5.0 · 20% of Exam)

- **Days 22–23:** Domain 5.0 (Policies vs. Standards vs. Procedures, SLE/ALE risk math, vendor agreements: SLA/NDA/MSA/MOU/BPA, GDPR/HIPAA/PCI-DSS, data classification & retention, security awareness metrics).
- **Day 24:** Drill [Risk Management & GRC](https://freepracticetest.org/exams/comptia-security-plus/practice/risk-management) + run through the [SY0-701 Flashcards](https://freepracticetest.org/exams/comptia-security-plus/flashcards).
- **Day 25:** Full timed mock #1 on [Security+ Mock Simulator](https://freepracticetest.org/exams/comptia-security-plus/mock-test). Plug your domain scores into the [750/900 Score Calculator](https://freepracticetest.org/exams/comptia-security-plus/score-calculator) to locate weak domains.
- **Days 26–27:** Targeted review of any domain scoring `< 80%`. Re-read CompTIA SY0-701 Exam Objectives PDF line-by-line and highlight any unfamiliar term.
- **Day 28:** Full timed mock #2 + light review of ports, risk formulas, and PICERL order. Stop cramming 12 hours before exam time.

---

## PBQ (Performance-Based Question) Survival Checklist

1. **Skip & Flag PBQs at minute 0:** CompTIA places 2–5 PBQs at the very beginning of the exam. Flag them immediately and knock out all MCQs first so you never run out of time.
2. **Firewall ACL PBQs:** Rules evaluate **top to bottom** with an **implicit deny** at the end. Put specific denies/allows *above* broad rules, and double-check **source vs. destination** ports (ephemeral source ports > 1023 vs. well-known destination ports like `443` or `22`).
3. **Log Analysis PBQs:** Look for patterns first — repeated `401`/`403` from one IP = brute force/password spraying; `' OR 1=1--` = SQL injection; `../../etc/passwd` = directory traversal; `<script>` = XSS; unusually large outbound bursts at 3 AM = data exfiltration.
4. **Architecture Drag-and-Drop PBQs:** Public-facing web servers belong in the **DMZ / Screened Subnet** behind a WAF/reverse proxy; databases belong in the **internal private subnet**; admin access flows through a **VPN + jump server**.
5. **Never leave a blank:** There is no penalty for guessing on SY0-701.
