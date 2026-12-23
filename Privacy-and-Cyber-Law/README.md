# COMP7021: Privacy & Cyber Law

**Institution:** University of Kent (MSc Cyber Security)  
**Focus:** Data privacy engineering, privacy threat modelling (LINDDUN), Privacy-Enhancing Technologies (PETs), network traffic analysis, and UK/EU cyber legislation.

This directory documents the hands-on network lab, critical policy/research analyses, and privacy engineering frameworks completed for **COMP7021**, examining how technical privacy mechanisms and statutory obligations shape modern software systems.

---

## 1. Hands-On PET Lab: DNS over HTTPS (DoH / RFC 8484)

Evaluated **DNS over HTTPS (DoH)** on Ubuntu Linux by comparing traditional plaintext DNS (port 53) against encrypted HTTPS-encapsulated DNS (port 443) using **Cloudflare One Client**, `resolvectl`, Firefox, and **Wireshark**.

### Traffic Path Comparison

```mermaid
flowchart LR
    subgraph Baseline["Test A: Plaintext DNS (Port 53)"]
        C1["Linux Client (wlo1)"] -->|"Unencrypted UDP/TCP :53<br/>(165 packets visible)"| ISP["ISP Resolver (100.65.0.1)"]
    end

    subgraph DoH["Test B: DNS over HTTPS (Port 443)"]
        C2["Linux Client (wlo1)"] -->|"Local Proxy (127.0.2.2)"| CF["Cloudflare One Client"]
        CF -->|"TLS / HTTPS :443<br/>(0 plaintext :53 packets)"| RES["Cloudflare DoH Resolver"]
    end

    subgraph Mitigation["Mitigation: Oblivious DoH (ODoH)"]
        C3["Client (encrypts query<br/>with resolver public key)"] -->|"Sees Client IP,<br/>not query"| PX["Independent ODoH Proxy"]
        PX -->|"Sees query,<br/>not Client IP"| RES2["Target DoH Resolver"]
    end
```

### Experimental Findings

| Stage | Verification Method | Observed Result |
| :--- | :--- | :--- |
| **Test A: Unencrypted Baseline** | Checked default resolver via `resolvectl status`; browsed `www.sportsdirect.com` in Firefox while capturing on `wlo1` in Wireshark | Confirmed ISP resolver (`100.65.0.1`) and captured **165 unencrypted DNS packets** exposing `A`, `AAAA`, `HTTPS`, and Akamai CDN `CNAME` lookups from both Firefox and background OS services |
| **Test B: DoH Enabled** | Enabled Cloudflare One Client in *DNS only (HTTPS)* mode; verified resolver via `resolvectl status`; browsed `www.primark.com` while capturing in Wireshark | Confirmed local proxy resolver (`127.0.2.2`, outside ISP CIDR) and observed **zero plaintext port-53 DNS packets** across both browser and background system traffic |
| **TLS Encapsulation Verification** | Exported Firefox TLS session keys via `SSLKEYLOGFILE` and configured Wireshark TLS decryption | Decrypted HTTPS frames and verified DNS queries and responses for `www.primark.com` encapsulated inside TLS |

### Residual Threat & Architectural Mitigations

- **Identified Weakness (Server-Side Linkability):** Although DoH prevents on-path ISP or local-network eavesdropping, the DoH resolver terminates TLS and can still correlate a client's public source IP address with its query history over time (enabling behavioural profiling, inference, or third-party disclosure depending on provider policy).
- **Mitigation 1 (Oblivious DNS over HTTPS / ODoH):** Introduces a trust boundary via an independent proxy. The client encrypts the DNS query using the target resolver's public key and routes it through the proxy, so the proxy sees the client IP without the query, and the resolver sees the query without the client IP. Paired with strict data minimisation and independently audited privacy policies.
- **Mitigation 2 (VPN Tunnelling):** Routes DNS queries through an encrypted VPN tunnel so the DoH resolver observes the VPN exit node's shared IP rather than the user's origin IP (trading trust and operational cost against reduced resolver linkability).

---

## 2. Cyber Law & Privacy Research Analyses

Four critical evaluations connecting empirical research to system design and UK/EU regulation:

| Topic | Identified Limitation | Proposed Engineering / Policy Improvement & Evidence |
| :--- | :--- | :--- |
| **Online Harms & Content Moderation** | Subjective definitions of "harmful content" create a risk of platform over-moderation and accidental removal of lawful speech under statutory penalty regimes | Proposed a structured contextual assessment framework distinguishing illegal content, lawful speech, and context-dependent harm. Mapped to **UK Online Safety Act 2023** safeguards: independent **Ofcom** oversight, **Section 15** adult user empowerment controls, and **Section 22** duty to balance safety with freedom of expression and privacy |
| **Digital Contact Tracing Ethics** | App-only proximity tracing excludes older adults and lower-income groups without smartphones, reducing both equity and epidemiological coverage | Evaluated standalone Bluetooth proximity tokens issued by public health bodies. Supported by Singapore's **TraceTogether** rollout, where uptake among non-smartphone hospital visitors rose from **8% (July 2020)** to **47% (December 2020)**, while weighing hardware distribution costs and gateway privacy |
| **Autonomous Vehicle Ethics** | The MIT **Moral Machine** study (39.61M responses across 233 countries) forces binary dilemmas without an equal-treatment or no-preference option, risking misinterpreting compulsion as consent for demographic discrimination | Argued for explicit equal-treatment options in ethical preference elicitation. Supported by Bigman & Gray (2020) (`n = 2,352`): **87.7%** chose saving women when forced to choose, whereas **97.9%** chose equal treatment when that option was available |
| **Dataset Anonymisation (`k`-Anonymity)** | Generalisation and suppression protect against quasi-identifier linkage attacks, but equivalence classes with uniform sensitive values remain exposed to **homogeneity** and **background-knowledge** attacks | Evaluated **`l`-diversity** (requiring at least `l` well-represented sensitive values per equivalence class) alongside its practical privacy-utility trade-off under heavier generalisation |

---

## 3. Seminar PET Evaluation Framework

Applied a structured evidence rubric across real-world privacy tools (**Zcash**, **Signal**, and **Proton Mail**) to separate marketing claims from verifiable cryptographic guarantees:

`Claimed Feature -> Technical Mechanism -> Threat Model Addressed -> Independent Evidence -> Residual Leakage & Usability Trade-Off`

Key takeaway: a claimed privacy feature is never proof of protection without examining trust assumptions, metadata exposure (such as timing, sender/recipient headers, or opt-in shielded usage), and failure modes.

---

## 4. Module Topics & Software Engineering Relevance

| Area | Frameworks & Concepts Covered | Software Engineering Relevance |
| :--- | :--- | :--- |
| **Privacy Foundations** | Seven Veils of Privacy, Contextual Integrity, Privacy Paradox, Westin Privacy Index, Privacy by Design | Aligning data flows and telemetry with user expectations without dark patterns |
| **Threat Modelling & PETs** | LINDDUN (`Linkability, Identifiability, Non-repudiation, Detectability, Disclosure, Unawareness, Non-compliance`), Hard vs Soft PETs, 7-Dimension PET Taxonomy, MPC, Homomorphic Encryption, TEEs, ZKPs | Systematically identifying privacy threats across entities, data flows, data stores, and processes during architecture design |
| **Domain Privacy** | IoT 7-threat model & privacy-invasion ransomware, socio-technical design for high-risk users | Securing constrained devices and designing safety controls that account for shared-device and real-world threat models |
| **Web & Mobile Privacy** | Browser/device fingerprinting (~33 bits entropy), cross-site tracking, OSN inference, Android UID sandboxing & IPC privilege escalation | Minimising fingerprinting surfaces, enforcing least-privilege permissions, and securing inter-process communication |
| **Cyber Law & Compliance** | Computer Misuse Act 1990 (s.1, s.2, s.3, s.3A), UK/EU GDPR, Data Protection Act 2018, ICO enforcement (British Airways, Ticketmaster) | Building lawful APIs, explicit consent flows, breach-ready audit logs, and secure credential handling |
