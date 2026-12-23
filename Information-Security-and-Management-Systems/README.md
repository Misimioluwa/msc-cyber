# COMP7027: Information Security Management (ISMS)

**Institution:** University of Kent (MSc Cyber Security)  
**Focus:** Enterprise security governance (ISO/IEC 27000 family), structured risk management, business continuity & cyber resilience, Authentication/Authorisation/Accountability (AAA), UK/EU data protection compliance, and usable security.

This directory documents the standards, risk models, and applied case-study analysis completed for **COMP7027**, translating enterprise Information Security Management Systems (ISMS) into practical software, cloud, and operational engineering decisions.

---

## ISMS Risk-to-Control Decision Chain

```mermaid
flowchart LR
    A["Information Asset<br/>& Business Process"] --> B["Threat Actor &<br/>Vulnerability"]
    B --> C["CIA Impact<br/>(Confidentiality,<br/>Integrity, Availability)"]
    C --> D["Business &<br/>Regulatory Consequence"]
    D --> E["Risk Treatment<br/>(Avoid / Mitigate /<br/>Transfer / Accept)"]
    E --> F["Control &<br/>Measurable Metric"]
```

---

## Module Domains & Engineering Relevance

| Domain | Standards & Concepts Covered | Software & Cloud Engineering Relevance |
| :--- | :--- | :--- |
| **ISMS & Governance** | ISO/IEC 27001, 27002, 27004 (metrics), 27005 (risk); continual improvement & scope definition | Embedding repeatable security reviews, vulnerability response (e.g. Log4j / CVE-2021-44228), and auditable controls into SDLC workflows |
| **Risk Management & Controls** | NIST SP 800-30, ISO 27005, qualitative matrices vs quantitative modelling (`SLE`, `ALE`), CIS Controls, pentesting vs vulnerability scanning, cyber insurance | Prioritising remediation by impact and likelihood; combining automated scanning with manual testing and preventative, detective, and corrective controls |
| **BCM & Cyber Resilience** | Business Impact Analysis (BIA), Recovery Time Objective (RTO), redundancy tiers (Cold/Warm/Hot standby), NCSC Resilience (*Prepare, Absorb, Recover, Adapt*) | Removing single points of failure with load balancing, graceful degradation, and tested disaster recovery plans |
| **AAA & Identity Architecture** | MFA, context/risk-based auth, salted & key-stretched password hashing (`H^n(password \|\| salt)`), DAC/MAC/RBAC/ABAC/RAC, Federated Identity (SSO: IdP vs SP) | Implementing strong credential storage, least-privilege reference monitors, and federated SSO (e.g. Microsoft Entra ID) |
| **Accountability & SecOps** | Audit policies, structured event logging, non-repudiation, insider threats, SIEM, CTI, SOC, CSIRT/CERT, ISAC (UK NCSC CiSP) | Building tamper-evident audit trails and centralised telemetry to support incident triage, root-cause analysis, and regulatory oversight |
| **Legal & Compliance (DPIA)** | UK GDPR, DPA 2018, DUAA 2025, PECR 2003, FOIA 2000, ICO 9-step DPIA process, Data Protection by Design & Default | Running Data Protection Impact Assessments for high-risk processing, distinguishing pseudonymisation from anonymisation, and supporting data subject rights (erasure, portability, 1-month SAR response) |
| **Usable Security & Remote Work** | ISO 9241-11 usability, security-usability trade-offs, human factors across the SDLC, BYOD & hybrid-work governance | Designing friction-aware security controls so engineers and users follow secure paths instead of bypassing them |

---

## Applied Seminar Case Study: `bEnE-Fit` (ISO/IEC 27001)

Evaluated an enterprise fitness-ecosystem scenario (smartwatch hardware, mobile app, web portal, gym equipment integrations, and AWS backend) following two security incidents: **2018 leaderboard data spoofing** and a **2019 blind SQL injection flaw** that exposed pseudonymised GPS and biometric data (resulting in 72,000 subscription cancellations and 5% gym rental cancellations).

### Architecture & Trade-Off Analysis

| Observation in Case | ISMS / Engineering Link | Benefit | Security Gap or Trade-Off |
| :--- | :--- | :--- | :--- |
| **Workloads hosted on AWS** | Supplier & cloud shared responsibility | Elastic scaling and managed infrastructure | Cloud provider certifications do not secure application code, IAM policies, or database queries |
| **Encrypted device-to-server traffic** | Confidentiality in transit; defence in depth | Deters network interception and tampering | Does not prevent an authenticated client from submitting spoofed sensor telemetry |
| **Pseudonymised GPS & biometric records** | Data protection & breach impact | Reduces direct identification compared to raw names | Sensitive movement and health patterns can still be re-identified; pseudonymisation is not anonymisation |
| **QA focused on usability, not pentesting** | Secure SDLC verification | Consistent UX and release coordination | Critical blind SQL injection reached production undetected |
| **Shared dev/test DB with unencrypted user samples** | Least privilege, environment separation, data minimisation | Convenient realistic testing | Broadens exposure of real customer data across non-production environments |
| **No access records for remote developers** | Accountability & access governance | Fast developer onboarding | Audit gap: cannot prove who accessed customer location and billing records, or when |

### Risk Treatment & Control Metrics

Applied structured risk statements (`vulnerability in asset -> threat event -> CIA impact -> business consequence`) across the four treatment options (**Avoid**, **Mitigate**, **Transfer**, **Accept**) with measurable verification criteria:

- **Blind SQL injection (Mitigate):** Enforce parameterised queries, peer code review, and periodic penetration testing; track critical findings remediated within SLA and clean retest pass rates.
- **Spoofed activity data (Mitigate):** Add server-side plausibility and anomaly validation; balance false-positive friction against leaderboard integrity.
- **Shared non-production data (Mitigate):** Separate dev/test environments and replace live customer records with synthetic or masked datasets; review access quarterly.
- **Remote developer database access (Mitigate):** Implement joiner/mover/leaver provisioning, least-privilege IAM roles, immutable query/access logs, and periodic access reviews.
- **ISO/IEC 27001 Metrics Discipline:** Defined controls with explicit numerator/denominator formulas, targets, owners, review frequencies, and evidence sources (for example, percentage of registered assets with an accountable owner and percentage of sampled accounts meeting authentication policy), noting edition differences between ISO/IEC 27001:2013 and ISO/IEC 27001:2022 Annex A numbering.

---

## Key Engineering & Architectural Takeaways

### 1. Secure Authentication, Access Control & Identity (AAA)
- **Server-Side Credential Storage:** Combining per-user cryptographic salts with iterated key stretching (`H^n(password || salt)`) defeats precomputed rainbow tables and increases brute-force cost.
- **Access Control Architecture:** Enforcing policy through a central **Reference Monitor** across **DAC**, **MAC**, **RBAC**, **ABAC**, and **Risk-Based Access Control (RAC)**, paired with **Federated Identity Management (SSO)** to decouple authentication (IdP) from authorisation (SP).
- **Accountability by Design:** Recording *who, what, when, where, and why* across login, privilege, and configuration changes provides the evidence needed for SIEM correlation and SOC/CSIRT response.

### 2. Risk-Driven Engineering & Cyber Resilience
- **Structured Risk Modelling:** Combining qualitative triage matrices with quantitative financial estimates (`SLE = AV x EF`, `ALE = SLE x ARO`) keeps security investment proportionate to business impact.
- **Resilience Over Pure Prevention:** Applying NCSC's *Prepare, Absorb, Recover, Adapt* model through defence in depth, architectural segregation, and tested recovery procedures ensures services withstand partial failures.

### 3. Practical Compliance & Usable Security
- **Data Protection Impact Assessments (DPIA):** Running the UK ICO's structured DPIA process before launching high-risk features (large-scale profiling, special-category data, or systematic monitoring) catches privacy risks at design time.
- **Human-Centred Security:** Applying usable-security research (*Adams & Sasse*; *Herley*) recognises that overly burdensome or noisy controls push users and developers toward insecure workarounds. Secure defaults must also be usable.
