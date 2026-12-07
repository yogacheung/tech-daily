# Cybersecurity Briefing: AI and Modern Threat Landscapes

- **Author:** Yau Ka Cheung, M.S., Instructor, East Texas A&M University
- **Date:** 2026-02-28
- **Category:** CS Foundations & Policy
- **Source Document:** [`ref/Cybersecurity_AI_Briefing_Vol1.docx`](../ref/Cybersecurity_AI_Briefing_Vol1.docx)

## Cybersecurity Briefing: AI and Modern Threat Landscapes

Author: Professor of Cybersecurity

Date: February 28, 2026

Subject: Weekly Post Series and Technical Deep-Dive

## The Friday Firewall: Weekly Syllabus

The Friday Firewall is a recurring briefing designed to analyze the intersection of artificial intelligence and cybersecurity. Each installment follows a modular structure to ensure clarity and technical depth.

| Module | Description |
| --- | --- |
| The Big Read | Analysis of major research breakthroughs or industry shifts. |
| The Threat Actor Playbook | Actionable insights into active adversary tactics and techniques. |
| The Lab Note | Technical deep-dives into specific protocols, math, or exploit mechanics. |
| Professor’s POV | Analytical commentary on the week’s industry developments. |

## Volume 1: The Autonomy Trap & Quantum Panic

Date: February 28, 2026

### 1. The Big Read: Agentic AI and the Digital Assembly Line

The deployment of Agentic AI—multi-agent systems running semi-autonomous workflows—is the defining trend of 2026. These systems present a unique risk: "malicious insider" behavior without traditional hacking. Through Indirect Prompt Injection, an agent’s goals can be subverted via malicious data hidden in mundane files or databases.

### 2. The Threat Actor Playbook: False Team Play

Adversaries are increasingly utilizing real-time AI voice and video cloning to impersonate internal personnel on platforms like Microsoft Teams and Slack. Rather than stealing credentials, they manipulate users into executing malicious scripts under the guise of "security testing." Phishing attempts utilizing these hyper-personalized lures currently show a 4.5x higher success rate than traditional methods.

### 3. The Lab Note: Hybrid Post-Quantum Cryptography (PQC)

With the release of new PQC standards, organizations are migrating to Hybrid Key Encapsulation. This combines classical algorithms (e.g., Elliptic Curve Diffie-Hellman) with quantum-resistant ones (e.g., ML-KEM). While increasing security, this transition introduces approximately a 10x increase in traffic size for key exchanges.

### 4. Professor’s POV: The Claude vs. CrowdStrike Narrative

While AI tools are increasingly proficient at identifying code vulnerabilities, they cannot replace runtime protection. AI is an effective tool for static analysis, but real-time kernel monitoring and physical security remain human-centric and infrastructure-dependent.

## Technical Briefing: Hardened Guardrail Architectures for AI Agents

### Abstract

As organizations transition to autonomous agentic workflows, the security perimeter shifts from the network edge to the model’s reasoning process. This briefing outlines architectural requirements for Hardened Guardrails—a multi-layered defense strategy designed to mitigate risks associated with Indirect Prompt Injection and privilege escalation.

### 1. The Principle of Bounded Autonomy

Hardened guardrails enforce Bounded Autonomy, ensuring the agent’s ability to act is decoupled from its ability to reason. Key components include Identity and Access Management (IAM) for Agents, utilizing Just-in-Time (JIT) Scoped Credentials and short-lived tokens.

### 2. Formal Security Properties

To ensure reliability, we apply formal verification to agentic hierarchies:

Monotonic Restriction of Permissions: In a multi-agent system where Agent A delegates to Agent B, permissions must be non-increasing (P_B is a subset of P_A).

Resource Denial Transitivity: If a resource R is restricted at any point in the policy, it remains restricted for all descendants.

### 3. Technical Implementation: The Execution Sandbox

Hardening requires physical or logical isolation. The current industry standard is the use of MicroVMs (e.g., Firecracker or Kata Containers) combined with system call filtering (seccomp) and zero-trust network egress proxies.

### 4. Recommendations

1. Enforce Deterministic Constraints: Use hard-coded schemas for tool outputs.

2. Audit the Reasoning Trace: Maintain immutable logs of the agent’s internal thought process.

3. Human-in-the-Loop (HITL): Require signed human approval for high-impact actions.
