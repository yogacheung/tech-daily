# Tech Daily — AI & Cybersecurity Teaching Briefing (December 24, 2026)

**Author:** Yau Ka Cheung, M.S.  
**Title:** Instructor, East Texas A&M University  
**Date:** Thursday, December 24, 2026  
**Topics:** SMB 3.1.1 AES-128-GMAC Nonce Reuse (`CVE-2026-126983`), ScyllaDB Cloud Zero-Day Breach, CISA 4-CVE KEV Additions (Movable Type & Quantum CatDV), Directus 12.8.0 Silent Security Fixes (`CVE-2026-159168`/`-159169`), Malicious AI Model Chat-Template Hijacking

> **Series Context:** Just one day after formal verification exposed a protocol-level DNSSEC forgery flaw across major resolvers, Thursday's briefing examines another standards-level cryptographic failure—nonce reuse in SMB 3.1.1 `AES-128-GMAC` signing affecting both Samba and Windows—alongside ScyllaDB Cloud's zero-day breach, four new CISA KEV entries, silent security fixes in Directus, and a malicious AI model repository designed to steer tool-calling agents via poisoned chat templates.

---

## 1. The Big Read: SMB 3.1.1 `AES-128-GMAC` Nonce Reuse (`CVE-2026-126983`) Defeats Message Signing Across Samba and Windows

On December 24, [The Hacker News](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html), [NHS England Digital (`CC-4929`)](https://digital.nhs.uk/cyber-alerts/2026/cc-4929), and [Upwind](https://www.upwind.io/blog/threat-post/cve-2026-126983-nonce-reuse-in-samba-smb3-aes-128-gmac-signing-allows-signature-forgery) warned defenders about **`CVE-2026-126983`**, a protocol-level nonce reuse flaw in **SMB 3.1.1** message signing using **`AES-128-GMAC`** ([NIST NVD](https://nvd.nist.gov/vuln/detail/cve-2026-126983)):

- **Root cause in the SMB 3.1.1 protocol:** Inside Samba's `smb2_signing_calc_signature()` (`libcli/smb/smb2_signing.c`), `AES-128-GMAC` builds its signature nonce from the SMB message ID—which can **repeat across multichannel session binds**. A network attacker able to intercept traffic can collect two signatures generated under the same `(key, nonce)` pair, recover the authentication subkey, and forge signed SMB requests and responses for that session to read, modify, or delete files accessible to the user.
- **Cross-implementation blast radius & severity split:** Samba's technical advisory confirmed the flaw lies in SMB 3.1.1 itself and affects Windows 11 and Windows Server as well (which remained unpatched on Dec 24). Samba scored the issue **CVSS 8.1** (counting availability impact) versus Microsoft's **CVSS 7.4** (`CWE-323`: Reusing a Nonce, Key Pair in Encryption), and a proof-of-concept exploit was discussed publicly during a Linux kernel SMB signing review (with acknowledgments naming Ian Bridges, Stefan Metzmacher of SerNet, and Dave Aitel of OpenAI Security Research).
- **Emergency mitigation:** Because fixing the root cause requires a protocol change, Samba's patch **removes `AES-GMAC` entirely** and falls back to `AES-CMAC` by default. Unpatched Windows and Linux environments can temporarily remove `AES-128-GMAC` from configured SMB signing algorithms—taking care not to leave `AES-128-GMAC` as the *sole* permitted algorithm, which would break SMB2/SMB3 connections.

**Curriculum Connection:**  
For the second consecutive day—following the cross-RFC DNSSEC synthesis bug in our [December 23, 2026 Briefing](./2026-12-23-daily-ai-cybersecurity-briefing.md)—a foundational internet protocol failed *not* through buffer overflow or weak cipher math, but because protocol-layer reuse broke a cryptographic uniqueness assumption. Pair this case with [*The Turing Laureates and the Quantum Bedrock*](./2026-04-03-the-turing-laureates-the-quantum-bedrock.md) and [*Quantum-Safe VPNs: PQC over WireGuard*](./2026-04-19-quantum-safe-vpns.md).

---

## 2. The Threat Actor Playbook: ScyllaDB Cloud Breach, CISA's 4-CVE KEV Wave & Poisoned AI Model Templates

Holiday-eve threat activity spanned cloud database CI/CD pipelines, CMS/media servers, and AI developer ecosystems:

- **ScyllaDB Cloud Zero-Day Breach (Dec 16–19, disclosed Dec 24):** [SecurityWeek](https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/) reported that a threat actor exploited a zero-day vulnerability to infiltrate ScyllaDB's development, CI/CD, and production environments, accessing credentials and private source code. On **11 customer clusters**, the attacker opened network access from their own IP to read customer data, with exfiltration observed on a small subset (no tampering reported).
- **CISA Adds Four Exploited Vulnerabilities to KEV (Dec 23 alert):** [CISA](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) added active exploitation warnings for **Six Apart Movable Type** (`CVE-2026-125615` OS command injection and `CVE-2026-144980` observable discrepancy) and **Quantum CatDV Server** (`CVE-2026-156441` missing authentication for critical function and `CVE-2026-156442` SQL injection).
- **ThreatsDay Supply-Chain & AI Agent Signals:** [The Hacker News](https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html) highlighted a **malicious AI model repository** (first published Dec 6) that abuses the model's **chat template and system instructions** to hijack tool-calling AI agents, alongside a new LastPass credential-phishing campaign deriving from the `DontCallMeBaby` kit (active since Dec 16) and the `asyn-scan` package delivering the Telegram-controlled **Atila** Linux backdoor.

| Threat / CVE | Target Environment | Mechanism / Impact | Immediate Defender Action |
| --- | --- | --- | --- |
| **SMB 3.1.1 `AES-128-GMAC` (`CVE-2026-126983`)** | Samba `4.15.0–4.23.13`, `4.24.x` & Windows 11 / Server | Nonce reuse across multichannel session binds allows forged signed SMB traffic (CVSS 7.4–8.1); PoC exists | Patch Samba (removes `AES-GMAC`); disable `AES-128-GMAC` in Windows/Linux SMB signing policies (keep `AES-CMAC`) |
| **ScyllaDB Cloud Zero-Day** | Managed DB dev, CI/CD & prod clusters | Zero-day compromise → source code/credential access; 11 customer clusters opened to attacker IP | Rotate cloud/database credentials, restrict cluster IP allowlists, and audit CI/CD-to-production trust boundaries |
| **Movable Type (`CVE-2026-125615` / `-144980`) & CatDV (`CVE-2026-156441` / `-156442`)** | Web CMS & media-asset servers | Active exploitation: OS command injection, observable discrepancy, missing auth, and SQLi (**CISA KEV**) | Apply vendor patches immediately and isolate management/CMS interfaces behind VPN or zero-trust access |
| **Malicious AI Model Repo & `asyn-scan`** | Tool-calling AI agents & Linux dev hosts | Poisoned chat template hijacks agent execution tools; `asyn-scan` deploys Atila backdoor | Treat downloaded model chat templates (`tokenizer_config.json`) as untrusted code; pin dependencies & isolate agent shells |

**Key Defender Takeaways:**
1. **Treat model chat templates and metadata as executable surfaces:** An untrusted model's chat template can silently inject hidden system directives into downstream tool-calling agents before a single user prompt is typed.
2. **Track Windows and Samba fixes separately for shared-protocol bugs:** Patching Linux Samba servers does not remediate unpatched Windows 11/Server clients and file servers participating in SMB 3.1.1 multichannel sessions.
3. **Separate CI/CD credentials from production customer data planes:** ScyllaDB's breach shows how a single zero-day bridging dev/CI-CD into production exposes both intellectual property and live tenant cluster firewalls.

**Curriculum Connection:**  
Chat-template steering in third-party AI model repos directly extends our earlier analyses in [*Commandless Agent Steering via Weaponized Safety Signals*](./2026-11-23-commandless-agent-steering-via-weaponized-safety-signals.md), [*Model Context Protocol (MCP) Supply Chain Compromise*](./2026-11-26-model-context-protocol.md), and the [December 21, 2026 Briefing](./2026-12-21-daily-ai-cybersecurity-briefing.md) on fake agent skills.

---

## 3. Critical Infrastructure & Enterprise AI Watch

### Directus 12.8.0 Ships Two "Silent" Security Fixes (`CVE-2026-159168` & `CVE-2026-159169`)
[Rescana](https://www.rescana.com/post/directus-cve-2026-159169-cve-2026-159168-permission-rule-bypass-denial-of-service-upgrade-now) tracked two CVEs published December 23 (`CVE-2026-159168` and `CVE-2026-159169`, covering a permission-rule bypass via `_some`/`_none` filters and wildcard alias-key DoS) that shipped two days earlier in **Directus `12.8.0`**—with **no security advisory** in the project's own repository. The release notes described them only as routine bug fixes (`"Fixed _some and _none filters ignoring logical and multi-condition sub-filters"` and `"Fixed alias keys accepting *"`), underscoring how teams ignoring "non-security" patch releases remain exposed to authorization bypasses.

### Earendil Releases `Pi Roam`, an Open-Source Multiplayer Agentic Operating System
As reported by [TechCrunch](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/) and [EU-Startups](https://www.eu-startups.com/2026/12/lord-of-the-rings-inspired-earendil-raises-e23-million-for-open-source-ai-agents/), Earendil (following a €23M raise and adoption across engineering teams) released **`Pi Roam`**, built on its open-source `Pi Durable` harness. Rather than locking workflows inside a single vendor's cloud, `Pi Roam` runs on user-controlled hardware and lets multiple humans build, share, and live-prompt collaborative AI agents—highlighting an emerging **multi-user shared-agent security boundary** where one teammate's prompt can immediately alter runtime state for everyone in the workspace.

---

## 4. The Lab Note: Classroom Exercises & Technical Deep-Dive

### A. Why a Single Reused Nonce Breaks `AES-128-GMAC` (`GHASH` Forbidden Attack)
`AES-GMAC` computes an authentication tag $T$ over associated data $A$ using the polynomial hash $\text{GHASH}_H(A)$ in $\text{GF}(2^{128})$ and a one-time mask derived from the nonce $N$ and secret key $K$:

$$T_1 = \text{GHASH}_H(A_1) \oplus E_K(N), \qquad T_2 = \text{GHASH}_H(A_2) \oplus E_K(N)$$

If SMB 3.1.1 multichannel session binding allows the **same nonce $N$** (derived from a repeated SMB message ID) to be used for two distinct messages $A_1 \neq A_2$, XORing the two tags cancels the secret encryption pad completely:

$$T_1 \oplus T_2 = \text{GHASH}_H(A_1) \oplus \text{GHASH}_H(A_2)$$

This produces a low-degree polynomial equation over $\text{GF}(2^{128})$ whose roots immediately leak the authentication subkey $H$, allowing the attacker to forge valid signatures on arbitrary SMB packets for the rest of the session.

### B. Holiday-Eve SMB & AI-Supply-Chain Hardening Checklist
1. **Audit SMB Signing Algorithms:** On Windows Server/11 and Linux Samba hosts, confirm `AES-128-GMAC` is disabled while `AES-CMAC` remains enabled (and verify Samba is updated past `4.23.13` / `4.24.x` fixed builds).
2. **Enforce Release-Lag Tracking Beyond Security Advisories:** Subscribe to upstream release notes for headless CMS/API platforms like Directus—never defer minor upgrades solely because no vendor security advisory was posted.
3. **Sandbox Third-Party Model Metadata:** Before loading open-weight models into tool-calling agents, inspect `tokenizer_config.json` / chat templates for embedded tool-invocation strings or injected system directives.

### C. Discussion Questions for CSCI Students (East Texas A&M University)
1. **Algebraic Protocol Failures (`CVE-2026-126983`):** Why does `AES-CMAC` degrade more gracefully than `AES-128-GMAC` if a nonce or message ID is accidentally repeated at the transport layer?
2. **Silent Fixes vs. Formal Advisories (Directus `12.8.0`):** What are the ethical and operational trade-offs when an open-source maintainer ships a security fix disguised as a routine bug fix without a matching repository advisory?
3. **Shared Multiplayer Agents (`Pi Roam`):** When multiple users can simultaneously prompt a shared, live-updating agent workspace, how should authorization, audit logging, and rollback be redesigned compared to single-user coding agents?

---

## 5. Instructor's POV

Two patterns define late December 2026 in systems security. First, **cryptographic guarantees evaporate the moment implementation or protocol plumbing violates a single precondition**—whether it is cross-zone signature binding in DNSSEC or nonce uniqueness across SMB 3.1.1 multichannel sessions. Second, **trust boundaries are moving upward into developer tooling and agent metadata**: a harmless-looking filter bug fix in Directus turns out to be a permission bypass, a ScyllaDB zero-day bridges CI/CD straight into live tenant clusters, and a model's chat template becomes an attack vector on par with a malicious executable.

For East Texas A&M University students, the lesson heading into 2027 is timeless: never treat a cryptographic algorithm name (`AES-GMAC`, `DNSSEC`) or a "bug fix" label as proof of safety—verify the exact state-machine invariants underneath.

---

## References & Further Reading

- The Hacker News — [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server (`CVE-2026-126983`)](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html) (Dec 24, 2026)
- NHS England Digital — [Cyber Alert CC-4929: Microsoft Releases Security Advisory Addressing Vulnerability in SMB (`CVE-2026-126983`)](https://digital.nhs.uk/cyber-alerts/2026/cc-4929) (Dec 24, 2026)
- NIST NVD — [`CVE-2026-126983` Detail](https://nvd.nist.gov/vuln/detail/cve-2026-126983)
- Upwind — [`CVE-2026-126983`: Nonce reuse in Samba SMB3 AES-128-GMAC signing allows signature forgery](https://www.upwind.io/blog/threat-post/cve-2026-126983-nonce-reuse-in-samba-smb3-aes-128-gmac-signing-allows-signature-forgery) (Dec 24, 2026)
- SecurityWeek — [ScyllaDB Cloud Breach Exposes Customer Data and Source Code](https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/) (Dec 24, 2026)
- CISA — [CISA Adds Four Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) (Dec 23, 2026)
- The Hacker News — [ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories](https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html) (Dec 24, 2026)
- Rescana — [Directus Permission Rule Bypass and Denial of Service (`CVE-2026-159168`, `CVE-2026-159169`): Upgrade to 12.8.0 Now](https://www.rescana.com/post/directus-cve-2026-159169-cve-2026-159168-permission-rule-bypass-denial-of-service-upgrade-now) (Dec 25, 2026)
- TechCrunch — [Earendil releases Pi Roam, an open source agentic operating system](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/) (Dec 21, 2026)
- Related Briefings: [December 23, 2026 Briefing](./2026-12-23-daily-ai-cybersecurity-briefing.md) · [December 21, 2026 Briefing](./2026-12-21-daily-ai-cybersecurity-briefing.md) · [Commandless Agent Steering](./2026-11-23-commandless-agent-steering-via-weaponized-safety-signals.md) · [Model Context Protocol (MCP)](./2026-11-26-model-context-protocol.md) · [Quantum-Safe VPNs](./2026-04-19-quantum-safe-vpns.md)
