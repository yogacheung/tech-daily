# Tech Daily — AI & Cybersecurity Teaching Briefing (December 25, 2026)

**Author:** Yau Ka Cheung, M.S.  
**Title:** Instructor, East Texas A&M University  
**Date:** Friday, December 25, 2026  
**Topics:** Haivision Streamhub Hardcoded JWT Bypass (`CVE-2026-150062`, CVSS 9.8), RSA Authentication Manager Delayed-CVE RCE (`CVE-2026-103052`), Huginn Stored XSS (`CVE-2026-159648`), AI "Pace-Quitting" & Human-Centric Alignment

> **Series Context:** Today's Christmas-Day briefing focuses on operational signal vs. noise in vulnerability management—unpacking a CVSS 9.8 hardcoded JWT bypass in Haivision Streamhub (`CVE-2026-150062`), a delayed-publication RSA Authentication Manager RCE (`CVE-2026-103052`) where patches shipped months before the CVE went live, and a stored XSS flaw in Huginn—paired with a year-end look at frontier AI "pace-quitting" and human-centric alignment research.

---

## 1. The Big Read: Haivision Streamhub Hardcoded JWT Flaw (`CVE-2026-150062`, CVSS 9.8) & Early-Signal Triage

On December 25, MITRE, NVD, and [OX.Radar](https://www.ox.security/ox-radar/cve/CVE-2026-150062/) published **`CVE-2026-150062`**, a **CVSS 9.8 (Critical)** authentication bypass affecting **Aviwest (Haivision) Streamhub versions prior to `4.0.0`** ([OrcaRouter analysis](https://www.orcarouter.ai/blog/cve-2026-150062-streamhub)):

- **Technical mechanism (`CWE-798`):** A hardcoded credential value allows an unauthenticated remote attacker (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) to **forge a JSON Web Token (JWT)** and gain **administrative access to WebSocket resources** on Streamhub—exposing configuration data and granting control over how live video receivers accept bonded-cellular/IP field feeds and route outbound broadcasts.
- **Why media/broadcast appliances matter:** Streamhub runs as a rack server, appliance, VM, or cloud receiver in live-production news and enterprise video workflows, where silent hijacking of feed routing or stream termination directly threatens operational integrity and availability.
- **Reading early telemetry without panic:** At publication, `CVE-2026-150062` carried **no confirmed exploitation**, no CISA KEV listing, an **EPSS score of `0.0000`**, and an NVD status of `Received` (pending independent NVD scoring). Quiet signals on day zero reflect low public scrutiny—*not* proof that internet-exposed Streamhub units are safe—so network-isolated management planes and upgrades to `4.0.0+` remain the right response.

**Curriculum Connection:**  
Comparing a CVSS 9.8 hardcoded-secret JWT bypass against unexploited day-zero EPSS signals extends the defensive prioritization lessons from our [December 24, 2026 Briefing](./2026-12-24-daily-ai-cybersecurity-briefing.md) (`CVE-2026-126983` SMB nonce reuse) and [December 23, 2026 Briefing](./2026-12-23-daily-ai-cybersecurity-briefing.md) (Knot Resolver's unnumbered fix).

---

## 2. The Threat Actor Playbook: Delayed-CVE Patching (RSA), Huginn Stored XSS & Holiday PyPI Malware

Friday's vulnerability and package-registry disclosures spotlight three distinct operational blind spots:

- **RSA Authentication Manager Unauthenticated RCE (`CVE-2026-103052`) — Months Between Patch and CVE Publication:** [OrcaRouter](https://www.orcarouter.ai/nl/blog/cve-2026-103052-authentication-manager) highlighted a textbook CVE-lag lesson: `CVE-2026-103052` (an unauthenticated RCE in CT-KIP affecting RSA Authentication Manager `< 8.7 SP2 P8`, `< 8.8 P5`, and `< 8.9 P4`) first appeared in CVE feeds on **December 25, 2026**—even though the CVE was reserved September 29 and RSA had already released `8.9 P4` and `8.8 P5` in **September 2026** (and `8.7 SP2 P8` in **November 2026**). Vulnerability scanners keyed purely to CVE publication dates flagged the flaw months late.
- **Huginn Stored XSS via Scenario Markdown (`CVE-2026-159648`, `CWE-79`):** Published December 25 on [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-159648) (VulnCheck CNA), Huginn versions prior to `2026.12.25` fail to sanitize HTML payloads placed inside the `title` attribute of a hover-help element within a Scenario's Markdown description—executing attacker JavaScript when another user hovers over the element.
- **Holiday PyPI Malware Surge:** [OX.Radar](https://www.ox.security/ox-radar/cve/CVE-2026-150062/) flagged a cluster of critical malicious PyPI packages disclosed December 24–25, including `centaur-sdk`, `tg-pyhost-sync`, `tg-pyhost-sync-2`, `tg-cyber-token-get`, and `tg-flash-cloud-104`.

| Threat / CVE | Target Environment | Mechanism / Impact | Immediate Defender Action |
| --- | --- | --- | --- |
| **Haivision Streamhub (`CVE-2026-150062`)** | Broadcast/video receivers (`< 4.0.0`) | CVSS 9.8; hardcoded value (`CWE-798`) allows forged admin JWT over WebSockets | Upgrade to Streamhub `4.0.0+` and restrict WebSocket/admin interfaces off the public internet |
| **RSA Auth Manager (`CVE-2026-103052`)** | Enterprise MFA infrastructure (`< 8.9 P4` / `8.8 P5` / `8.7 SP2 P8`) | Unauthenticated RCE in CT-KIP; CVE published months after vendor patches shipped | Verify installed build numbers against RSA-2026-21 directly rather than CVE publish dates |
| **Huginn (`CVE-2026-159648`)** | Automation/agent workflow platform (`< 2026.12.25`) | Stored XSS (`CWE-79`) via HTML in Markdown hover-help `title` attribute | Upgrade to `2026.12.25+` and sanitize untrusted shared Scenarios/Markdown |
| **PyPI Malware (`centaur-sdk`, `tg-*`)** | Python dev & CI/CD environments | Critical malicious packages flagged Dec 24–25 targeting dev workflows | Audit lockfiles, block unvetted PyPI installs in CI, and rotate exposed tokens if installed |

**Key Defender Takeaways:**
1. **Never rely on hardcoded secrets for JWT signing or WebSocket auth:** A single leaked or static signing key turns stateless JWTs into permanent administrative backdoors with zero server-side revocation.
2. **Track vendor patch calendars, not just CVE publish timestamps:** `CVE-2026-103052` proves an organization waiting for a CVE feed entry can sit unpatched months after a vendor ships an emergency MFA server fix.
3. **Markdown renderers inside automation platforms are high-leverage XSS sinks:** Hover-help popovers and custom attribute parsing (`CWE-79`) repeatedly bypass naive Markdown sanitizers—a reminder relevant to both human dashboards and agent-generated UIs.

**Curriculum Connection:**  
Connect today's hardcoded-JWT and PyPI findings with our [December 21, 2026 Briefing](./2026-12-21-daily-ai-cybersecurity-briefing.md) on agent-skill supply-chain attacks and [*Hardened Guardrail Architectures for Autonomous AI Agents*](./2026-03-10-hardened-guardrail-architectures-for-autonomous-ai-agents.md).

---

## 3. Critical Infrastructure & Enterprise AI Watch

### 2026 in Review: Frontier AI "Pace-Quitting" & Safety Research Shifts
In a December 25 feature, [TechCrunch](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/) profiled the rise of **"AI pace-quitting"** across 2026—high-profile safety researchers leaving frontier labs to push for slower capability scaling and more time for safety engineering, including **Mrinank Sharma** (formerly leading safeguards research at Anthropic), **Joshua Achiam** (OpenAI's longtime safety researcher and chief futurist), and **Neel Nanda**, who moved to independent evaluator **METR** noting the need to *"slow AI development and speed up safety."*

### Rethinking Agent Alignment Beyond Endless Guardrails
Also on December 25, [SC World](https://www.scworld.com/brief/researchers-explore-human-centric-alignment-to-improve-ai-security) highlighted cognitive scientist **Danielle Perszyk** (co-founder of Prosper), who argues that treating AI purely as a deterministic software monolith traps defenders in a brittle cycle of piling guardrail upon guardrail onto rogue agents. Instead, her research proposes **human-centric social alignment**—training systems through dynamic, continuous social interaction loops to infer intent and context more reliably before deploying them into autonomous workflows. Meanwhile, [The New Stack](https://thenewstack.io/pi-roam-agent-multiplayer/) took a deeper architectural look at Earendil's multiplayer agentic OS **`Pi Roam`**, examining how collaborative agent runtimes reshape shared enterprise workspaces heading into 2027.

---

## 4. The Lab Note: Classroom Exercises & Technical Deep-Dive

### A. Why a Hardcoded JWT Secret Breaks All Downstream Authorization (`CVE-2026-150062`)
In a symmetric **`HS256`** JWT implementation, the exact same secret $K_{\text{jwt}}$ signs *and* verifies every token:

$$\text{Token} = \text{Base64Url}(\text{Header}) \,\|\, \text{Base64Url}(\text{Payload}) \,\|\, \text{HMAC-SHA256}\!\left(K_{\text{jwt}},\, \text{Header}.\text{Payload}\right)$$

If $K_{\text{jwt}}$ is hardcoded in appliance firmware or container images (`CWE-798`), any attacker who extracts $K_{\text{jwt}}$ once can mint arbitrary tokens claiming `{"role": "admin"}` across **every unpatched customer deployment simultaneously**. Rotating to per-instance CSPRNG secrets (minimum 256 bits) or asymmetric **`Ed25519` / `RS256`** signing with short-lived token TTLs and explicit `exp`/`aud`/`iss` validation eliminates cross-tenant forgery.

### B. End-of-Year Verification Checklist (Dec 25)
1. **Audit JWT & WebSocket Services:** Scan internal and vendor-supplied container images for hardcoded HMAC secrets (`CWE-798`), enforce `alg` allowlisting (reject `none` and `RS256`→`HS256` confusion), and verify Streamhub hosts are upgraded to `4.0.0+`.
2. **Close the CVE-Lag Window:** Cross-check core identity servers (such as RSA Authentication Manager) directly against vendor patch matrices (`8.9 P4`, `8.8 P5`, `8.7 SP2 P8`) rather than waiting for CVE publication alerts.
3. **Verify Dec 25 CISA KEV Deadlines:** Confirm remediation of ServiceNow AI Platform (`CVE-2026-138442`) and Apple `iOS/iPadOS 27.3.1` (`CVE-2026-145459`) tracked in our [December 23, 2026 Briefing](./2026-12-23-daily-ai-cybersecurity-briefing.md).

### C. Discussion Questions for CSCI Students (East Texas A&M University)
1. **CVSS 9.8 vs. EPSS 0.0000:** `CVE-2026-150062` scores 9.8 on CVSS 3.1 yet reads `0.0000` on EPSS at publication. Explain the conceptual difference between *severity* (CVSS) and *exploitation probability* (EPSS), and decide when a defender should still patch immediately despite a zero EPSS score.
2. **Patch-First vs. CVE-First Ops (`CVE-2026-103052`):** Why did RSA's September/November 2026 patches precede the December 25 CVE publication by months, and how should an enterprise vulnerability-management team handle embargoed or delayed CVEs?
3. **Guardrails vs. Alignment:** Evaluate Danielle Perszyk's critique of deterministic "guardrail stacking" (SC World) alongside the 2026 wave of AI safety researchers joining independent evaluators like METR. Which defensive controls still require *deterministic* engineering boundaries regardless of how well a model is aligned?

---

## 5. Instructor's POV

Wrapping up Christmas week, the thread connecting every story today is **humility about our own metrics**. A zero EPSS score doesn't make a hardcoded JWT secret safe; a fresh CVE publication date doesn't mean a patch just dropped; and a stack of prompt guardrails doesn't replace sound systems engineering or independent safety evaluation.

Heading into 2027, the strongest cybersecurity engineers and AI researchers at East Texas A&M University will be the ones who treat vendor advisories, CVE feeds, and benchmark scores as **starting signals—not ground truth**—and always inspect the underlying keys, versions, and trust boundaries themselves.

---

## References & Further Reading

- OX.Radar — [`CVE-2026-150062`: Haivision (Aviwest) Streamhub Hardcoded JWT Authentication Bypass](https://www.ox.security/ox-radar/cve/CVE-2026-150062/) (Dec 25, 2026)
- OrcaRouter — [`CVE-2026-150062` Streamhub hardcoded JWT flaw, 9.8 critical](https://www.orcarouter.ai/blog/cve-2026-150062-streamhub) (Dec 25, 2026)
- OrcaRouter — [`CVE-2026-103052` RSA Authentication Manager: unauthenticated RCE in CT-KIP](https://www.orcarouter.ai/nl/blog/cve-2026-103052-authentication-manager) (Dec 25, 2026)
- CVE.org — [`CVE-2026-159648`: Huginn Stored XSS via Scenario Description Help Popover](https://www.cve.org/CVERecord?id=CVE-2026-159648) (Dec 25, 2026)
- TechCrunch — [2026 was the year AI pace-quitting became a thing](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/) (Dec 25, 2026)
- SC World — [Researchers explore human-centric alignment to improve AI security](https://www.scworld.com/brief/researchers-explore-human-centric-alignment-to-improve-ai-security) (Dec 25, 2026)
- The New Stack — [Earendil, the team behind Pi, thinks coding agents are too lonely (`Pi Roam`)](https://thenewstack.io/pi-roam-agent-multiplayer/) (Dec 25, 2026)
- Related Briefings: [December 24, 2026 Briefing](./2026-12-24-daily-ai-cybersecurity-briefing.md) · [December 23, 2026 Briefing](./2026-12-23-daily-ai-cybersecurity-briefing.md) · [December 21, 2026 Briefing](./2026-12-21-daily-ai-cybersecurity-briefing.md) · [Hardened Guardrail Architectures for Autonomous AI Agents](./2026-03-10-hardened-guardrail-architectures-for-autonomous-ai-agents.md)
