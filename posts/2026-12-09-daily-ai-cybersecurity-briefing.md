# Tech Daily — AI & Cybersecurity Teaching Briefing (December 9, 2026)

**Author:** Yau Ka Cheung, M.S.  
**Title:** Instructor, East Texas A&M University  
**Date:** Wednesday, December 9, 2026  
**Topics:** Microsoft December Patch Tuesday (1,541 CVEs), `iis2bleed` (`CVE-2026-145705`), Azure APIM Zero-Day (`CVE-2026-139934`), Global OT/Water Facility Hacks, White House AI Security Roundtable

> **Series Context:** Today's briefing unpacks Microsoft's historic 1,541-CVE December Patch Tuesday, examines how an `HTTP.sys` information leak chains into full IIS remote code execution in 39 requests, and reviews new Dragos research showing global industrial control system compromises alongside today's White House AI cybersecurity roundtable.

---

## 1. The Big Read: Microsoft's Record 1,541-CVE Patch Tuesday & AI-Accelerated Vulnerability Discovery

Microsoft closed 2026 with a record-breaking December Patch Tuesday on December 8–9, resolving **1,541 vulnerabilities** across its product stack (including 1,329+ core monthly updates) and pushing Microsoft's 2026 total past **6,600 CVEs**—more than five times its previous annual record set in 2020 ([Infosecurity Magazine](https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/), [BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/), [Krebs on Security](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)). Microsoft credited advancements in artificial intelligence for the surge, with Tenable researchers projecting **12,000 to 15,000 Microsoft CVEs in 2027** if the recent ~1,269 CVEs/month pace continues.

- **Four Zero-Days Addressed or Flagged:**
  - **`CVE-2026-139934` (CVSS 9.8 — Actively Exploited, Patched):** Elevation of privilege in **Azure API Management (APIM) Classic tiers** allowing unauthenticated attackers to perform administrative operations and steal Named Values, IdP/OIDC client secrets, subscription keys, and Azure Key Vault secrets ([Forbes](https://www.forbes.com/sites/daveywinder/2026/12/09/microsoft-exchange-and-azure-under-active-attack-from-2-zero-days/), [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/)).
  - **`CVE-2026-145693` (CVSS 9.3 — Actively Exploited, Unpatched):** Exchange Server SE OWA XSS flaw still relying on Microsoft's emergency mitigation (`EOMT.ps1`).
  - **`CVE-2026-20961` (Publicly Disclosed, Patched):** Microsoft **Entra Connect Sync** ("SyncJacking") elevation of privilege turning on-premises account permissions into Entra ID cloud administrator control—requiring an Entra Connect installer or auto-upgrade rather than Windows Update ([Petri](https://petri.com/microsoft-december-2026-patch-tuesday-updates/)).
  - **`CVE-2026-135312` (Publicly Disclosed, Patched):** Windows Narrator elevation of privilege allowing physical-access authentication bypass on Windows 11 and Windows Server 2025.
- **17 Zero-Click, Unauthenticated Network RCEs (CVSS 9.8):** TrendAI's Zero Day Initiative flagged a cluster of 17 zero-click, unauthenticated RCEs—including **ASP.NET / .NET Framework (`CVE-2026-142748`)** enabling unauthenticated single-HTTP-request RCE on tested Exchange servers and authenticated RCE on SharePoint ([The Hacker News](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html)), Windows OLE (`CVE-2026-135353`), Windows Kerberos (`CVE-2026-132566`), and OpenSSH for Windows (`CVE-2026-125570`).

**Curriculum Connection:**  
AI-driven bug hunting is turning what used to be an entire year's patch workload into a single Tuesday—directly validating the runtime-fuzzing trajectory examined in [*Interpreter Security & AI-Driven Fuzzing*](./2026-10-24-interpreter-security.md) and [*PHP2Shell Core Vulnerabilities*](./2026-10-24-php2shell-core-vulnerabilities.md).

---

## 2. The Threat Actor Playbook: `iis2bleed` (`CVE-2026-145705`) & High-Impact Patch Tuesday Chains

A standout lesson from December 8–9 is why defenders cannot triage strictly by vendor CVSS base scores. Microsoft rated **`CVE-2026-145705`** (*HTTP.sys Information Disclosure*) as Important with a **CVSS 7.5**. Yet researchers at **Equixly** published **`iis2bleed`**, demonstrating how an unauthenticated attacker sending just **39 HTTP/2 requests** can leak `web.config` secrets—specifically the ASP.NET `machineKey`—and immediately chain that disclosure into **remote code execution as the IIS application pool** (demonstrated against DNN 10.4.1; researchers assess real-world severity at **CVSS 9.8**) ([Equixly](https://equixly.com/blog/2026/12/08/iis2bleed-cve-2026-145705-how-an-http-sys-crash-became-rce-on-iis/), [Krebs on Security](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)).

| CVE / Alias | Affected Component | Severity & Status | Attack Mechanic & Defender Action |
| --- | --- | --- | --- |
| **`CVE-2026-139934`** | Azure API Management (Classic) | CVSS 9.8 · Actively exploited (CISA KEV) | Unauthenticated network request extracts Named Values & IdP/OIDC secrets (exploited against Equinor & Skagerak Energi). **Action:** Audit APIM Classic logs and rotate all exposed secrets. |
| **`CVE-2026-145705` (`iis2bleed`)** | Windows `HTTP.sys` / IIS | CVSS 7.5 vendor (9.8 chained RCE) · Patched | Unauthenticated HTTP/2 leak extracts `machineKey` from `web.config` → forged `__VIEWSTATE` RCE in 39 requests. **Action:** Patch immediately and rotate IIS `machineKey` values. |
| **`CVE-2026-142748`** | .NET Framework / ASP.NET | CVSS 9.8 · Patched (WAF rules available) | Chain of logic flaws in legacy path handling enables single-HTTP-request RCE on Exchange / auth RCE on SharePoint. **Action:** Verify `.NET Framework` component KBs and restart IIS/ASP.NET services. |
| **`CVE-2026-20961`** | Microsoft Entra Connect Sync | Publicly disclosed · Patched | Improper authorization check ("SyncJacking") escalates on-prem permissions to Entra ID cloud admin. **Action:** Update via Entra Connect installer/auto-upgrade (not Windows Update). |

**Key Defender Takeaways:**
1. **Treat `machineKey` exposure as full RCE:** Any server running internet-facing IIS/ASP.NET should apply the December `HTTP.sys` patch immediately and rotate `machineKey` secrets if exposure is suspected.
2. **Verify component-level KBs, not just OS KBs:** For `CVE-2026-142748`, Microsoft warned that administrators must confirm the underlying `.NET Framework` component packages installed and restart affected services—not rely solely on the top-level OS KB or interim Azure WAF rules.
3. **Rotate cloud gateway credentials after mitigation:** Even though Microsoft mitigated `CVE-2026-139934` in Azure APIM Classic, any secrets stolen prior to remediation remain valid until explicitly rotated.

**Curriculum Connection:**  
`iis2bleed` echoes the memory-and-secret leakage principles in [*Modern CPUs Need Branch Prediction*](./2026-09-13-modern-cpus-need-branch-prediction.md) and [*PHP2Shell Core Vulnerabilities*](./2026-10-24-php2shell-core-vulnerabilities.md), while Azure APIM secret theft reinforces the credential-isolation rules in [*Model Context Protocol (MCP) Supply Chain Compromise*](./2026-11-26-model-context-protocol.md).

---

## 3. Critical Infrastructure & Enterprise AI Watch

### Dragos: Summer Water Facility Hacks Hit Thousands of OT Devices Across 24+ Countries (Dec 9, 2026)
New industrial-security research from **Dragos** (reported by [NPR / GPB](https://www.gpb.org/news/2026/12/09/hacks-on-water-facilities-more-widespread-previously-thought-new-research-finds)) revealed that the hackers who compromised hundreds of U.S. water treatment facilities over the summer actually penetrated **thousands of internet-exposed industrial control devices across more than two dozen countries** spanning water/wastewater, oil and gas, and manufacturing. Across two July waves, attackers deployed new malware communicating directly with internet-exposed OT controllers to lock out human operators and quietly alter physical machinery settings.

### White House AI Task Force Convenes Wall Street & Infrastructure CEOs (Dec 9, 2026)
Following a Monday White House memo pushing agencies to expand private-sector cyber threat sharing, the White House AI Task Force—co-chaired by Director of National Intelligence Jay Clayton and OPM Director Scott Kupor, with Vice President JD Vance attending—is hosting a cybersecurity roundtable today with CEOs from **JPMorgan Chase (Jamie Dimon), Goldman Sachs (David Solomon), IBM (Arvind Krishna), FedEx, Southern Company, Prologis, Eastman Chemical, and California Water Service Group** to strengthen public-private defense against AI-enabled cyberattacks ([Quartz](https://qz.com/white-house-ai-task-force-cybersecurity-roundtable-ceos-120926)).

---

## 4. The Lab Note: Classroom Exercises & Technical Deep-Dive

### A. Why Leaking `machineKey` Turns Information Disclosure (`CVE-2026-145705`) into RCE
In ASP.NET WebForms, the server serializes page state into the hidden `__VIEWSTATE` form field and signs it with a symmetric HMAC key (`validationKey`) defined in `web.config`'s `<machineKey>` element. Normally, `__VIEWSTATE` deserialization is protected because attackers cannot forge a valid MAC.

$$\text{MAC} = \text{HMAC}\!\left(K_{\text{validation}},\; \text{Base64}(\text{SerializedObject})\right)$$

Once an `HTTP.sys` leak (`iis2bleed`) discloses `validationKey` (and `decryptionKey`), an unauthenticated attacker can craft a malicious .NET deserialization gadget chain, sign it with the stolen `machineKey`, and submit a single `POST` request that the IIS worker process (`w3wp.exe`) trusts and executes—escalating an information leak directly into application-pool RCE.

### B. Post-Patch Tuesday & OT Hardening Checklist
1. **IIS / ASP.NET Verification:** Confirm December `HTTP.sys` (`CVE-2026-145705`) and `.NET Framework` (`CVE-2026-142748`) component packages are installed, restart `w3wp.exe` / IIS services, and rotate `<machineKey>` values on internet-facing hosts.
2. **Hybrid Identity & API Gateway Audit:** Upgrade Entra Connect Sync directly via its installer (`CVE-2026-20961`) and rotate Azure APIM Classic Named Values, subscription keys, and OIDC/IdP client secrets (`CVE-2026-139934`).
3. **OT Attack-Surface Reduction:** Audit Shodan/Censys exposure for internet-facing PLCs, HMIs, and SCADA controllers; enforce VPN/jump-host isolation and deny-by-default egress on OT VLANs.

### C. Discussion Questions for CSCI Students (East Texas A&M University)
1. **CVSS vs. Exploit Chaining:** Why did Microsoft assign `CVE-2026-145705` (`iis2bleed`) a CVSS 7.5 while Equixly demonstrated full RCE in 39 requests? What information does CVSS 3.1 fail to capture when an information disclosure leaks cryptographic signing keys?
2. **AI-Scale Patch Management:** If AI-assisted vulnerability discovery drives Microsoft Patch Tuesday above 1,200+ CVEs per month in 2027, how must enterprise vulnerability management shift away from "patch everything monthly" toward reachability and exploitability prioritization?
3. **OT/ICS Exposure:** Why do thousands of water, oil, and manufacturing controllers remain directly reachable from the open internet despite decades of ICS security guidance, and what architectural controls can protect legacy PLCs that cannot be patched?

---

## 5. Instructor's POV

December 9 highlights the defining paradox of modern cybersecurity: **we are simultaneously discovering more software bugs than ever before via AI and still getting burned by decades-old architectural mistakes.** On one hand, Microsoft's 1,541-CVE Patch Tuesday shows AI-assisted auditing uncovering flaws faster than traditional IT teams can test and reboot servers. On the other hand, `iis2bleed` turns a classic symmetric-key leak into RCE in 39 requests, and thousands of industrial water and energy controllers are still sitting exposed on the public internet.

For East Texas A&M University students, the engineering mandate is two-fold: **prioritize exploitability over raw CVE counts** (focusing first on internet-facing RCEs, secret-bearing gateways, and identity-sync bridges like Entra Connect), and **isolate legacy systems by architecture**—because when an OT controller or legacy web server cannot be patched overnight, network segmentation is the only line holding the perimeter.

---

## References & Further Reading

- Infosecurity Magazine — [Microsoft Ends Year with Patches for 1541 CVEs Including Four Zero Day](https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/) (Dec 9, 2026)
- BleepingComputer — [Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four zero days](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/) (Dec 8, 2026)
- The Hacker News — [Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html) (Dec 9, 2026)
- Equixly — [iis2bleed (`CVE-2026-145705`): How an http.sys crash became RCE on IIS](https://equixly.com/blog/2026/12/08/iis2bleed-cve-2026-145705-how-an-http-sys-crash-became-rce-on-iis/) (Dec 8, 2026)
- Krebs on Security — [Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/) (Dec 8, 2026)
- Forbes — [Microsoft Exchange And Azure Under Active Attack From 2 Zero-Days](https://www.forbes.com/sites/daveywinder/2026/12/09/microsoft-exchange-and-azure-under-active-attack-from-2-zero-days/) (Dec 9, 2026)
- BleepingComputer — [CISA warns of actively exploited Microsoft Azure vulnerability (`CVE-2026-139934`)](https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/) (Dec 7, 2026)
- NPR / GPB — [Hacks on water facilities more widespread than previously thought, new research finds](https://www.gpb.org/news/2026/12/09/hacks-on-water-facilities-more-widespread-previously-thought-new-research-finds) (Dec 9, 2026)
- Quartz — [White House to host Dimon, Solomon and CEOs for AI security roundtable](https://qz.com/white-house-ai-task-force-cybersecurity-roundtable-ceos-120926) (Dec 9, 2026)
- Related Briefings: [December 6, 2026 Briefing](./2026-12-06-daily-ai-cybersecurity-briefing.md) · [Interpreter Security & AI-Driven Fuzzing](./2026-10-24-interpreter-security.md) · [PHP2Shell Core Vulnerabilities](./2026-10-24-php2shell-core-vulnerabilities.md) · [Modern CPUs Need Branch Prediction](./2026-09-13-modern-cpus-need-branch-prediction.md) · [Model Context Protocol (MCP)](./2026-11-26-model-context-protocol.md)
