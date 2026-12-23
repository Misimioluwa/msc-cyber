# MSc Cyber Security: Technical Portfolio & Knowledge Base

![Programme](https://img.shields.io/badge/MSc-Cyber_Security-1E3A8A)
![Institution](https://img.shields.io/badge/University_of_Kent-Canterbury_UK-0F766E)
![Focus](https://img.shields.io/badge/Focus-ISMS_%7C_Privacy_Engineering_%7C_Cyber_Law-374151)

**Author:** Misimioluwa Akewusola  
**Programme:** MSc Cyber Security (with Industrial Placement), University of Kent  
**Focus:** Enterprise security governance (ISO/IEC 27001), risk management, privacy-enhancing technologies (PETs), network traffic analysis, and UK/EU cyber compliance.

---

## Purpose

This repository organises structured technical evaluations, hands-on lab write-ups, and architectural takeaways from my postgraduate studies at the University of Kent. Coming from a cloud engineering and DevOps background, my focus is translating security governance, privacy engineering, and legal compliance requirements into concrete engineering controls for production software and cloud systems.

To see these principles applied in working code (Argon2 password hashing, JWT authentication, RBAC, parameterised SQL, transactional integrity, and automated security tests), see my companion full-stack project: [innovation-sandbox-api](https://github.com/Misimioluwa/innovation-sandbox-api).

---

## How Security Governance & Privacy Connect to Engineering

```mermaid
flowchart LR
    ISMS["COMP7027: ISMS & Governance<br/>ISO 27001, Risk (SLE/ALE),<br/>AAA, BCM, DPIA"]
    PRIV["COMP7021: Privacy & Cyber Law<br/>DoH Lab, LINDDUN, PETs,<br/>Online Safety Act, k-Anonymity"]

    subgraph ENG["Production Software & Cloud Controls"]
        AUTH["Identity & Access<br/>Argon2, MFA/SSO, RBAC"]
        NET["Transport & Network<br/>TLS, DoH/ODoH, Least Exposure"]
        DATA["Data Protection<br/>Minimisation, Pseudonymisation,<br/>Retention & Audit Logs"]
        RES["Resilience & SDLC<br/>Parameterised Queries, Pentesting,<br/>BIA/RTO & Incident Response"]
    end

    ISMS --> AUTH
    ISMS --> DATA
    ISMS --> RES
    PRIV --> NET
    PRIV --> DATA
```

---

## Modules

| Module | Directory | Core Coverage |
| :--- | :--- | :--- |
| **COMP7027: Information Security Management (ISMS)** | [`Information-Security-and-Management-Systems/`](./Information-Security-and-Management-Systems/) | ISO/IEC 27001/27002/27004/27005 governance, risk management (NIST SP 800-30, SLE/ALE), business continuity & NCSC cyber resilience, AAA & federated identity (SSO), SIEM/SOC accountability, UK GDPR / ICO DPIA, usable security, and the `bEnE-Fit` ISO 27001 case study |
| **COMP7021: Privacy & Cyber Law** | [`Privacy-and-Cyber-Law/`](./Privacy-and-Cyber-Law/) | Hands-on Linux **DNS over HTTPS (DoH / RFC 8484)** Wireshark & TLS decryption lab, LINDDUN threat modelling, PET taxonomy & evaluation framework, and 4 critical research reports (UK Online Safety Act 2023, digital contact tracing, autonomous vehicle ethics, k-anonymity & l-diversity) |

---

## Key Completed Work

| Deliverable | Module | Technical Focus |
| :--- | :--- | :--- |
| **DNS over HTTPS (DoH) Network Lab** | COMP7021 | Evaluated plaintext DNS (port 53, 165 packets captured on `wlo1`) against Cloudflare One Client DoH (`127.0.2.2`, zero plaintext port-53 packets, TLS decryption via `SSLKEYLOGFILE`), and analysed ODoH and VPN mitigations for server-side linkability |
| **Cyber Law & Privacy Research Reports** | COMP7021 | Four structured analyses linking empirical studies to system design and UK/EU regulation (Online Safety Act 2023 s.15/s.22, TraceTogether Bluetooth tokens, Moral Machine forced-choice bias, and k-anonymity vs l-diversity) |
| **ISO/IEC 27001 Case Study (`bEnE-Fit`)** | COMP7027 | Mapped assets, threats, AWS shared responsibility gaps, SQL injection business impact, risk treatment trade-offs, access-governance controls, and measurable Annex A security metrics |
| **PET Evaluation Matrix** | COMP7021 | Applied a structured `claim -> mechanism -> threat -> evidence -> limitation` rubric across privacy tools (Zcash, Signal, Proton Mail) |

---

## Repository Hygiene

- Raw university lecture slides, past exam papers, marking rubrics, and personal submission documents are intentionally excluded.
- All summaries, lab analyses, and architectural notes are written in my own words for educational and portfolio reference.
