# Tech Daily — AI & Cybersecurity Teaching Briefing (December 10, 2026)

**Author:** Yau Ka Cheung, M.S.  
**Title:** Instructor, East Texas A&M University  
**Date:** Thursday, December 10, 2026  
**Topics:** F5 BIG-IP & AI Guardrails Exploited Zero-Days (`CVE-2026-145717`, `CVE-2026-144435`), `NemesIIS` Mass Exploitation (`CVE-2026-142748`), Greece AI-Assisted Cyberattack, The AI "Find-to-Fix" Gap

> **Series Context:** Today's briefing examines a striking meta-security milestone—an actively exploited SSRF vulnerability inside an enterprise AI Guardrails appliance—alongside mass exploitation of the ASP.NET `NemesIIS` flaw, a major AI-assisted attack on Greece's digital government services, and new research quantifying the widening AI "find-to-fix" gap.

---

## 1. The Big Read: Guarding the Guardrails — CISA's 6-CVE KEV Surge Hits F5 AI Security Appliances & `NemesIIS`

In a 24-hour stretch underscoring the velocity of modern exploitation, CISA added **six actively exploited vulnerabilities** to its Known Exploited Vulnerabilities (KEV) catalog ([CISA](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog)) while newly disclosed enterprise flaws jumped from patch release to mass scanning overnight:

- **F5 BIG-IP APM Data-Plane RCE (`CVE-2026-145717`, CVSS v3 9.8 / v4 9.3, CWE-95):** Disclosed by F5 on December 9 and confirmed under active exploitation, this eval-injection flaw affects BIG-IP Access Policy Manager (APM) when provisioned with a Virtual Desktop Infrastructure (VDI) profile ([The Hacker News](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html), [SecurityWeek](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/amp/)). Reported by Mandiant researcher Magnus Stubman, it allows an unauthenticated remote attacker to execute arbitrary code directly inside the data-plane **Traffic Management Microkernel (TMM)** (fixed via hotfixes for `21.1.0`, `17.5.x`, and `17.1.x`).
- **F5 AI Guardrails & AI Red Team SSRF (`CVE-2026-144435`, CVSS v3 6.5 / v4 8.5):** In a notable meta-security twist, F5 confirmed active exploitation of a Server-Side Request Forgery (SSRF) flaw in its CalypsoAI-derived **AI Guardrails and AI Red Team** web interface (`10.102.0`–`10.160.5`, patched in `10.160.5.1`) ([CSO Online](https://www.csoonline.com/article/4259121/f5-warns-of-actively-exploited-bugs-in-its-big-ip-and-ai-security-products.html)). When the non-default `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL` flag is set to `True`, an authenticated high-privilege administrator can pivot HTTP requests into internal or local network services.
- **`NemesIIS` (`CVE-2026-142748`, CVSS 9.8) Escalates to Mass Exploitation:** Just one day after Microsoft patched this ASP.NET / `.NET Framework` logic-chain flaw (discovered by Searchlight Cyber's Adam Kues), [The Hacker News](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) reported **more than 12,390 exploitation attempts from 773 unique attacker IPs** targeting Previdian honeypots, with **over 2,200 hosts impacted**. Acronis warned that every Windows Server from 2012 through 2025 running IIS with ASP.NET on `.NET Framework 3.5 or 4.x` is exposed—including forgotten IIS roles on Remote Desktop gateways, reporting portals, and accounting front ends.

**Curriculum Connection:**  
`CVE-2026-144435` directly reinforces [*Hardened Guardrail Architectures for Autonomous AI Agents*](./2026-03-10-hardened-guardrail-architectures-for-autonomous-ai-agents.md): security appliances and guardrail proxies are themselves high-value software surfaces that must obey strict egress isolation and least-privilege defaults. Meanwhile, `CVE-2026-145717` and `NemesIIS` extend the dynamic-evaluation and web-runtime failure classes studied in [*PHP2Shell Core Vulnerabilities*](./2026-10-24-php2shell-core-vulnerabilities.md) and [*Interpreter Security & AI-Driven Fuzzing*](./2026-10-24-interpreter-security.md).

---

## 2. The Threat Actor Playbook: Greece's AI-Assisted State Cyberattack & CISA's Active Exploitation Wave

On Thursday, December 10, Greece announced new nationwide cybersecurity mandates—including mandatory multifactor authentication and regular password rotation for government online services starting January 1—after an **AI-assisted cyberattack** forced state digital services offline for several hours late Wednesday ([AP News](https://apnews.com/article/greece-cyberattack-security-ai-0e82fc4057e979e8eac8507888899074)). Digital Governance Minister Dimitris Papastergiou called the incident *"one of the most serious incidents we have ever faced,"* noting that attackers attempted to take control of state systems, though core service continuity and personal data protection were largely preserved.

| CVE / Incident | Target Surface | Weakness Class | Active Exploitation & Priority Action |
| --- | --- | --- | --- |
| **`CVE-2026-145717`** | F5 BIG-IP APM (with VDI profile) | Eval Injection (`CWE-95`) · CVSS v3 9.8 | Unauthenticated data-plane TMM RCE (CISA KEV). **Action:** Apply F5 hotfix immediately and hunt published Mandiant/F5 IoCs. |
| **`CVE-2026-144435`** | F5 AI Guardrails & AI Red Team | SSRF · CVSS v4 8.5 | Exploited in the wild when `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL=True` (CISA KEV). **Action:** Upgrade to `10.160.5.1` and enforce egress filtering. |
| **`CVE-2026-142748` (`NemesIIS`)** | Microsoft IIS / ASP.NET (`.NET 3.5/4.x`) | Code Injection · CVSS 9.8 | **12,390+ attempts**, 2,200+ hosts impacted (CISA KEV). **Action:** Patch `.NET Framework` component KBs across all Windows Server 2012–2025 hosts, including RD Gateways. |
| **`CVE-2026-52910`** | Linux Kernel (BPF Reuseport) | Race Condition | Added to CISA KEV Dec 9. **Action:** Prioritize kernel patching on multi-tenant Linux servers and containers. |
| **`CVE-2026-131530`** | Cisco Secure Email Gateway | Eval Injection (`CWE-95`) | Added to CISA KEV Dec 9. **Action:** Apply Cisco patches and inspect email-gateway logs for unauthorized command execution. |
| **Greece Digital Governance** | National e-government infrastructure | AI-assisted state intrusion | Services taken offline for containment; mandatory MFA & password rotation effective Jan 1, 2027. |

**Key Defender Takeaways:**
1. **Inventory "shadow IIS" roles:** `NemesIIS` exploits forgotten IIS installations sitting on domain utilities, RD Gateways, and internal reporting servers—not just primary web farms.
2. **Enforce BOD 26-04 risk prioritization:** Follow CISA's risk-based model—patch internet-facing KEVs granting full system control (`CVE-2026-145717`, `CVE-2026-142748`, `CVE-2026-131530`) ahead of raw CVSS queues, and verify whether compromise occurred *before* patching.
3. **Lock down AI security appliances:** Treat AI guardrail proxies as Tier-0 infrastructure—never allow unrestricted private-IP workflow fetches (`10.0.0.0/8`, `169.254.169.254`, `127.0.0.1`) from moderation or red-team orchestrators.

**Curriculum Connection:**  
Greece's warning that AI has made targeting legacy public infrastructure significantly faster directly mirrors the threat dynamics modeled in [*The Agentic Offensive — AI-Driven Pentesting*](./2026-03-16-the-agentic-offensive.md) and [*Google Cloud AI Security Framework*](./2026-10-24-google-cloud-ai-security-framework.md).

---

## 3. Critical Infrastructure & Enterprise AI Watch

### Capgemini Report: Frontier AI Widens the "Find-to-Fix" Gap (Dec 10, 2026)
A new [Capgemini Research Institute](https://www.capgemini.com/news/press-releases/ai-is-exposing-cyber-vulnerabilities-faster-than-nearly-three-in-four-organizations-can-fix-them/) study (*Frontier AI and cybersecurity: Building machine-speed defense in the agentic era*) found that AI is exposing vulnerabilities faster than nearly three in four organizations can remediate them:
- **85%** of surveyed organizations worry about being overwhelmed by vulnerability management and patching.
- Almost **two-thirds** still require up to 48 hours to patch critical vulnerabilities, even as flaws like `NemesIIS` reach mass exploitation in under 24 hours.
- Over **80%** expect frontier AI to expand their cyberattack surface, while **50%** plan extensive deployment of autonomous AI agents in cyber response within three years.

### Runtime Agent Security & High-Value Frontier AI IP (Dec 10, 2026)
- **Arcjet Runtime Agent Security:** [SiliconANGLE](https://siliconangle.com/2026/12/10/exclusive-arcjet-extends-runtime-security-to-shadow-ai-agent-identity-and-content-moderation/) reported that Arcjet (running in 1,500+ production apps across JS, Python, and Go) extended its runtime SDK to add shadow AI discovery, agent identity verification, real-time secret and PHI detection in prompts/tool outputs (using the open-source Betterleaks rule set), and HIPAA-ready BAA coverage.
- **AbbVie & Latent Labs Biologics Partnership:** [AbbVie](https://news.abbvie.com/2026-12-10-AbbVie-and-Latent-Labs-Announce-AI-Partnership-to-Advance-Design-of-Novel-Therapeutics) announced a strategic partnership with Latent Labs to deploy dedicated, AbbVie-exclusive frontier AI models and agents for *de novo* therapeutic design across immunology, neuroscience, and oncology—underscoring how proprietary scientific AI weights and training pipelines are becoming top-tier intellectual property targets.

---

## 4. The Lab Note: Classroom Exercises & Technical Deep-Dive

### A. Anatomy of Eval Injection (`CWE-95`) vs. Guardrail SSRF (`CVE-2026-144435`)
Two classic vulnerability classes dominated CISA's December 9–10 KEV batch:

1. **Eval Injection (`CWE-95` — F5 BIG-IP APM `CVE-2026-145717` & Cisco SEG `CVE-2026-131530`):**  
   When a network appliance passes untrusted HTTP headers, VDI parameters, or email tokens into a dynamic script evaluator (such as Tcl/iRules, Python `eval()`, or expression parsers) without strict allow-list parsing, the interpreter executes attacker syntax inside the data plane—bypassing authentication entirely.
2. **AI Guardrail SSRF (`CVE-2026-144435`):**  
   AI guardrail and red-team platforms frequently execute HTTP webhooks or model-endpoint probes. If an administrator enables private-network destinations (`CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL=True`) without enforcing DNS-pinning and RFC 1918 / link-local egress blocks, the guardrail appliance becomes an authenticated pivot into internal cloud metadata (`169.254.169.254`), internal vector databases, and management APIs.

### B. Rapid-Triage Defender Checklist
1. **Hunt Forgotten IIS Surfaces (`NemesIIS`):** Query Active Directory / asset inventories for every Windows Server 2012–2025 host with `Web-Server` (IIS) installed, confirm December `.NET Framework` patches are applied, and check IIS logs for anomalous path-handling probes.
2. **Harden F5 Appliances:** Verify whether BIG-IP APM has VDI profiles active (`CVE-2026-145717`), apply the December hotfix, and confirm F5 AI Guardrails is updated to `10.160.5.1` with `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL` disabled (`False`).
3. **Inspect Agent Tool Outputs:** Adopt secret-scanning middleware (such as Betterleaks rules or DLP hooks) on LLM agent prompts and tool outputs so credentials or PHI cannot silently traverse agent pipelines.

### C. Discussion Questions for CSCI Students (East Texas A&M University)
1. **Recursive Trust ("Who Guards the Guardrails?"):** Why is an SSRF vulnerability inside an AI Guardrails appliance (`CVE-2026-144435`) often more dangerous than an identical SSRF inside a standard web app? What network-level controls should isolate security appliances from internal corporate subnets?
2. **Closing the "Find-to-Fix" Gap:** Capgemini reports that two-thirds of organizations need up to 48 hours to patch critical flaws, yet `NemesIIS` saw 12,390+ exploit attempts within 24 hours. How should engineers combine compensating controls (WAF rules, egress filtering, micro-segmentation) with automated patching to survive sub-24-hour weaponization?
3. **Why `CWE-95` Persists:** Dynamic evaluation (`eval` injection) has been a well-known flaw for over two decades, yet it just appeared twice in a single CISA KEV update (F5 BIG-IP APM and Cisco SEG). Why do enterprise network appliances still rely on dynamic expression evaluation, and what safer architectural alternatives exist?

---

## 5. Instructor's POV

December 10 delivers a humbling reminder for every organization racing to bolt AI security onto legacy infrastructure: **buying an AI guardrail does not exempt you from basic systems security.** When F5's own AI Guardrails product lands in CISA's KEV catalog for an SSRF misconfiguration on the exact same day that `NemesIIS` crosses 12,000 exploitation attempts and Greece takes national portals offline after an AI-assisted intrusion, the bottleneck is unmistakably architectural.

For East Texas A&M University students, remember this rule as you build and secure systems: **every defensive layer you add also adds attack surface.** Keep guardrail proxies isolated on strict egress policies, eliminate dynamic `eval` constructs from request-handling paths, and maintain an accurate inventory of every running web service—because attackers using AI-accelerated scanners will find your forgotten IIS server long before a quarterly audit does.

---

## References & Further Reading

- CISA — [CISA Adds Six Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog) (Dec 9, 2026)
- The Hacker News — [F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html) (Dec 10, 2026)
- SecurityWeek — [F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/amp/) (Dec 10, 2026)
- CSO Online — [F5 warns of actively exploited bugs in its BIG-IP and AI security products](https://www.csoonline.com/article/4259121/f5-warns-of-actively-exploited-bugs-in-its-big-ip-and-ai-security-products.html) (Dec 10, 2026)
- The Hacker News — [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) (Dec 10, 2026)
- Associated Press — [Greece tightens cybersecurity after major AI-assisted attack on government services](https://apnews.com/article/greece-cyberattack-security-ai-0e82fc4057e979e8eac8507888899074) (Dec 10, 2026)
- Capgemini Research Institute — [AI is exposing cyber vulnerabilities faster than nearly three in four organizations can fix them](https://www.capgemini.com/news/press-releases/ai-is-exposing-cyber-vulnerabilities-faster-than-nearly-three-in-four-organizations-can-fix-them/) (Dec 10, 2026)
- SiliconANGLE — [Exclusive: Arcjet extends runtime security to shadow AI, agent identity and content moderation](https://siliconangle.com/2026/12/10/exclusive-arcjet-extends-runtime-security-to-shadow-ai-agent-identity-and-content-moderation/) (Dec 10, 2026)
- AbbVie — [AbbVie and Latent Labs Announce AI Partnership to Advance Design of Novel Therapeutics](https://news.abbvie.com/2026-12-10-AbbVie-and-Latent-Labs-Announce-AI-Partnership-to-Advance-Design-of-Novel-Therapeutics) (Dec 10, 2026)
- Related Briefings: [December 6, 2026 Briefing](./2026-12-06-daily-ai-cybersecurity-briefing.md) · [Hardened Guardrail Architectures for Autonomous AI Agents](./2026-03-10-hardened-guardrail-architectures-for-autonomous-ai-agents.md) · [The Agentic Offensive](./2026-03-16-the-agentic-offensive.md) · [PHP2Shell Core Vulnerabilities](./2026-10-24-php2shell-core-vulnerabilities.md) · [Google Cloud AI Security Framework](./2026-10-24-google-cloud-ai-security-framework.md)
