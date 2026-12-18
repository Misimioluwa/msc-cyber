# COMP7027 — Information Security Management

**Institution:** University of Kent (MSc Cyber Security)  
**Focus:** Enterprise security governance (ISO/IEC 27000), risk management, business continuity & cyber resilience, Authentication/Authorisation/Accountability (AAA), UK/EU data protection compliance, and usable security.

This folder documents the core frameworks, architectural controls, and governance models studied in **COMP7027**, translating enterprise Information Security Management Systems (ISMS) principles into practical engineering and operational decisions.

---

## Module Overview

| Domain | Standards & Concepts Covered | Software & Cloud Engineering Relevance |
| :--- | :--- | :--- |
| **ISMS & Governance** | ISO/IEC 27001, 27002 (14 control clauses), 27004 (metrics), 27005 (risk); process-driven security | Embedding continual security evaluation, vulnerability response (e.g., Log4j / CVE-2021-44228), and auditable controls into SDLC workflows |
| **Risk Management & Controls** | NIST SP 800-30, ISO 27005, Qualitative vs. Quantitative (SLE / ALE), CIS Controls, PenTesting vs. Vuln Scanning, Cyber Insurance | Prioritising engineering fixes by impact and likelihood; combining automated scanning with manual testing and preventative/detective/corrective controls |
| **BCM & Cyber Resilience** | Business Impact Analysis (BIA), RTO, Resilience vs. Redundancy (Cold/Warm/Hot standby), NCSC Resilience (*Prepare, Absorb, Recover, Adapt*) | Eliminating single points of failure with load balancing, service degradation strategies, and tested disaster recovery plans |
| **AAA & Identity Architecture** | MFA, Context/Risk-based Auth, Password Hashing/Salting/Key Stretching, DAC/MAC/RBAC/ABAC/RAC, Federated Identity (SSO / IdP vs. SP) | Implementing secure credential storage (`H^n(password || salt)`), least-privilege reference monitors, and federated SSO (e.g., Microsoft Entra ID) |
| **Accountability & SecOps** | Audit policies, structured event logging, non-repudiation, Insider Threats, SIEM, CTI, SOC, CSIRT/CERT, ISAC (UK NCSC CiSP) | Designing tamper-evident audit trails and centralised telemetry to support incident triage, root-cause analysis, and compliance |
| **Legal & Compliance (DPIA)** | UK GDPR, DPA 2018, DUAA 2025, PECR 2003, FOIA 2000, ICO 9-step DPIA process, Data Protection by Design & Default | Integrating Data Protection Impact Assessments, pseudonymisation, and data subject rights (erasure, portability, SARs within 1 month) into backend design |
| **Usable Security & Remote Work** | ISO 9241-11 usability, Security-Usability Dilemma, Human Factors across the SDLC, BYOD & hybrid-work risk balancing | Designing friction-aware security controls so users and developers follow secure paths rather than building workarounds |

---

## Key Engineering & Architectural Takeaways

### 1. Secure Authentication, Access Control & Identity (AAA)
- **Server-Side Credential Storage:** Never store plaintext or unsalted hashes. Combining per-user cryptographic salts with iterated key stretching (`H^n(password || salt)`) defeats precomputed rainbow tables and raises brute-force computational cost.
- **Access Control Architecture:** Enforcing policy via a central **Reference Monitor** across **DAC**, **MAC**, **RBAC**, **ABAC**, and **Risk-Based Access Control (RAC)**—paired with **Federated Identity Management (FIM / SSO)** to cleanly separate authentication (Identity Provider) from authorisation (Service Provider).
- **Accountability by Design:** Authentication and authorisation without logging create blind spots. Capturing *who, what, when, where, and why* across login, privilege, and configuration events feeds **SIEM** platforms and **SOC/CSIRT** incident response.

### 2. Risk-Driven Engineering & Resilience
- **Structured Risk Assessment:** Expressing threats using formal risk statements (*Threat Agent → Vulnerability → Target → Policy Violated → Asset Exposed*) and weighing qualitative matrices against quantitative financial models (`SLE = AV × EF`, `ALE = SLE × ARO`).
- **Resilience Over Pure Prevention:** Following NCSC's *Prepare, Absorb, Recover, Adapt* model—using defence-in-depth, architectural segregation, and redundancy so critical services survive partial failures rather than collapsing completely.
- **Modern Attack Surfaces (IoT & Hybrid Work):** Accounting for dynamic device coupling and resource constraints in IoT ecosystems (e.g., Mirai botnet lessons), alongside managing BYOD, shadow IT, and the balance between corporate security monitoring and employee privacy.

### 3. Practical Compliance & Usable Security
- **Data Protection Impact Assessments (DPIA):** Executing the UK ICO's structured DPIA lifecycle whenever building high-risk features (large-scale profiling, special-category data, or systematic monitoring) and recognising that *pseudonymisation* reduces risk but is not full *anonymisation*.
- **People as a Strength, Not the Enemy:** Applying human-factors research (*Adams & Sasse*; *Herley*)—when security controls impose unrealistic effort or false-positive fatigue, users rationally bypass them. Effective security must be usable by default.

---

## Applied Seminar Work
- **ISO/IEC 27001 ISMS Case Study (`bEnE-Fit`):** Analysed organisational assets, risk treatment options (*avoid, mitigate, transfer, accept*), and ISO 27002 control mappings for an enterprise security scenario.
