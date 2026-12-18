# COMP7021 — Privacy & Cyber Law

**Institution:** University of Kent (MSc Cyber Security)  
**Focus:** Data privacy engineering, privacy threat modelling, Privacy-Enhancing Technologies (PETs), and UK/EU cyber legislation.

This folder documents the technical evaluations, policy analyses, and frameworks completed for **COMP7021**, focusing on how privacy engineering and legal constraints shape real-world software systems.

---

## Completed Coursework & Technical Evaluations

### 1. Privacy-Enhancing Technology (PET) Lab — DNS over HTTPS (DoH / RFC 8484)
*Hands-on Linux network evaluation comparing traditional plaintext DNS (port 53) against encrypted DNS over HTTPS (port 443) using Cloudflare One Client and Wireshark.*

- **Baseline Test (Plaintext DNS):** Verified default ISP resolver (`100.65.0.1` on `wlo1`) via `resolvectl status` and captured **165 unencrypted DNS packets** in Wireshark, exposing domain lookups (`A`, `AAAA`, `HTTPS`, and CDN `CNAME` records) from both browser and background system services.
- **DoH Implementation & Verification:** Enabled Cloudflare One Client in *DNS only (HTTPS)* mode, confirmed local proxy routing (`127.0.2.2`), and verified **zero plaintext port-53 DNS packets** in Wireshark during live browsing.
- **TLS Packet Inspection:** Exported Firefox TLS session keys via `SSLKEYLOGFILE` into Wireshark to decrypt and confirm DNS queries and responses encapsulated inside HTTPS traffic.
- **Architectural Critique & Mitigations:** Identified server-side linkability (the DoH resolver can still correlate client source IPs with query history) and evaluated two mitigations:
  1. **Oblivious DNS over HTTPS (ODoH):** Decoupling client IP from encrypted DNS payloads via an independent third-party proxy.
  2. **VPN Tunnelling:** Masking the client's origin IP behind a shared exit node, alongside auditable data-minimisation policies.

### 2. Cyber Law & Privacy Research Reports
Four critical evaluations linking academic research to real-world regulation and system design:

| Topic | Core Analysis & Proposed Engineering / Policy Improvement |
| :--- | :--- |
| **Online Harms & Content Moderation** | Evaluated the risk of platform over-moderation under statutory duty-of-care regimes; proposed a contextual assessment framework separating illegal content from lawful speech, mapped against **UK Online Safety Act 2023** safeguards (Ofcom oversight, s.15 user controls, and s.22 speech/privacy balance). |
| **Digital Contact Tracing Ethics** | Addressed smartphone inequality and digital exclusion in proximity-tracing systems; evaluated standalone Bluetooth tokens as an inclusive hardware fallback, supported by adoption gains in Singapore's **TraceTogether** rollout (rising from 8% to 47% among non-smartphone hospital visitors). |
| **Autonomous Vehicle Ethics** | Critiqued forced-choice bias in the MIT **Moral Machine** study (39.61M responses); argued for explicit equal-treatment / no-preference options so compelled choices are not mistaken for public consent to demographic discrimination in algorithms. |
| **Dataset Anonymisation (k-Anonymity)** | Analysed how k-anonymity prevents quasi-identifier linkage attacks via generalisation and suppression, yet remains vulnerable to homogeneity and background-knowledge attacks; evaluated **l-diversity** and its privacy-utility trade-off. |

---

## Module Topics & Engineering Takeaways

| Area | Frameworks & Concepts Covered | Software Engineering Relevance |
| :--- | :--- | :--- |
| **Privacy Foundations** | Seven Veils of Privacy, Contextual Integrity, Privacy Paradox, Westin Privacy Index, Privacy by Design | Aligning telemetry and data flows with user expectations without dark patterns |
| **Threat Modelling & PETs** | LINDDUN → UAPDCWO mapping, Hard vs. Soft PETs, 7-Dimension PET Taxonomy, MPC, Homomorphic Encryption, TEEs, ZKPs | Mapping privacy threats across entities, data flows, data stores, and processes |
| **Domain Privacy** | IoT 7-threat model & privacy-invasion ransomware, socio-technical design for high-risk users | Securing constrained devices and balancing strict privacy with real-world usability |
| **Web & Mobile Privacy** | Browser/device fingerprinting (~33 bits entropy), cross-site tracking, OSN inference, Android UID sandboxing & IPC privilege escalation | Minimising fingerprinting surfaces, enforcing least-privilege permissions, and securing IPC |
| **Cyber Law & Compliance** | Computer Misuse Act 1990 (s1, s2, s3, s3A), UK/EU GDPR, Data Protection Act, ICO enforcement (BA, Ticketmaster) | Building legally compliant APIs, consent flows, audit logs, and secure credential handling |
