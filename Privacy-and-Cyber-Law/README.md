# COMP7021 — Privacy & Cyber Law

**Institution:** University of Kent (MSc Cyber Security)  
**Focus:** Data privacy engineering, privacy threat modelling, Privacy-Enhancing Technologies (PETs), and UK/EU cyber legislation.

This folder documents key frameworks, technical architectures, and legal principles studied in **COMP7021**, with a focus on how privacy and regulatory constraints translate into real-world software engineering decisions.

---

## Module Overview

| Area | Core Topics Covered | Engineering Relevance |
| :--- | :--- | :--- |
| **Privacy Foundations** | Seven Veils of Privacy, Contextual Integrity, Privacy Paradox, Westin Privacy Index, Privacy by Design | Designing systems that align data flows with user expectations and avoid dark patterns |
| **Threat Modelling & PETs** | LINDDUN framework, Hard vs. Soft PETs, 7-Dimension PET Taxonomy, MPC, Homomorphic Encryption, TEEs, ZKPs | Mapping privacy threats across entities, data flows, data stores, and processes |
| **Domain Privacy** | IoT privacy threats & ransomware, Socio-technical design (electronic footprints & usable privacy) | Securing resource-constrained devices and balancing strict privacy with real-world usability |
| **Web & Mobile Privacy** | Browser/device fingerprinting, cross-site tracking, OSN inference attacks, Android sandboxing & privilege escalation | Minimising telemetry leakage, enforcing least-privilege permissions, and preventing IPC abuse |
| **Cyber Law & Compliance** | Computer Misuse Act 1990 (s1, s2, s3, s3A), UK/EU GDPR, Data Protection Act, ICO enforcement cases | Building legally compliant APIs, consent flows, audit trails, and secure credential handling |

---

## Key Technical & Legal Takeaways

### 1. Privacy Engineering & Threat Modelling (LINDDUN)
- **Data Minimisation Primitives:** Distinguishing *anonymity*, *unlinkability*, *undetectability*, and *unobservability* when designing telemetry and identity systems.
- **LINDDUN Threat Framework:** Systematically evaluating architectures against **L**inkability, **I**dentifiability, **N**on-repudiation, **D**etectability, **I**nformation Disclosure, **C**ontent Unawareness, and **P**olicy/Consent Non-compliance—and mapping mitigations to concrete privacy properties (**UAPDCWO**).
- **Hard vs. Soft PETs:** Choosing between *hard privacy* (minimising trust in third parties via data minimisation, Tor, cryptographic protocols) and *soft privacy* (access control, differential privacy, audit trails, and compliance mechanisms).
- **Advanced PETs in Practice:** Trade-offs and use cases for Secure Multi-Party Computation (MPC), Homomorphic Encryption, Trusted Execution Environments (TEEs such as Intel SGX), Zero-Knowledge Proofs (ZKPs), and Personal Data Stores (PDS).

### 2. Web, Mobile & IoT Privacy Architectures
- **Web Tracking & Fingerprinting:** Why ~33 bits of browser entropy (user agent, fonts, screen resolution, timezone, headers) can uniquely identify users even in private browsing modes; countermeasures including Global Privacy Control (GPC), content blockers, and privacy-by-default browsers.
- **Mobile OS Isolation (Android):** How Linux kernel UID isolation, Mandatory Access Control (MAC), and runtime permissions protect user data—and how over-privileged apps, confused deputy attacks, and colluding apps exploit Inter-Process Communication (IPC) for horizontal/vertical privilege escalation.
- **IoT Threat Landscape:** Mapping the 7 IoT privacy threats (*Identification, Localisation & Tracking, Profiling, Privacy-Violating Interaction, Lifecycle Transitions, Inventory Attacks, Linkage*) across the 5 phases of IoT information flow, alongside mitigations for privacy-invasion IoT ransomware.
- **Socio-Technical Design:** Designing for high-risk users (e.g., domestic violence support tools) where *usability* and *plausible deniability* matter as much as cryptography—such as single-use URLs, targeted history sanitisation, and covert gateways.

### 3. UK Cyber Law & Data Protection
- **Computer Misuse Act 1990 (as amended):** Legal boundaries for security testing and system administration under **Section 1** (unauthorised access), **Section 2** (access with intent to commit further offences), **Section 3** (unauthorised acts with intent to impair operation, including DDoS), and **Section 3A** (making/supplying/obtaining articles for offences).
- **UK/EU GDPR & Data Protection:** Clear separation of responsibilities between **Data Subjects**, **Data Controllers**, and **Data Processors**; strict handling of special category (sensitive) personal data; enforcing individual rights (access, rectification, erasure, portability, objection); and lessons from major ICO enforcement actions (e.g., British Airways, Ticketmaster).

---

## Core Engineering Principles Applied
- **Collect only what is justified:** Tie every database column and analytics event to a clear, documented purpose.
- **Protect data across its full lifecycle:** Account for collection, storage, transmission, processing, and device/account decommissioning.
- **Treat usability as a privacy requirement:** Complex consent flows and brittle controls drive insecure workarounds; privacy defaults should protect users without breaking core functionality.
- **Maintain auditable access controls:** Pair strong authentication and least-privilege authorisation with logging to support incident investigation and regulatory accountability.
