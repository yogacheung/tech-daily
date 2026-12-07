# Model Context Protocol (MCP) Supply Chain Compromise & Confused-Deputy Tool Poisoning

- **Author:** Yau Ka Cheung, M.S., Instructor, East Texas A&M University
- **Date:** 2026-11-26
- **Category:** AI Security
- **Source Document:** [`ref/Model Context Protocol.docx`](../ref/Model%20Context%20Protocol.docx)

Model Context Protocol (MCP) Supply Chain Compromise & Confused-Deputy Tool Poisoning

As autonomous coding assistants and enterprise AI agents standardize on the Model Context Protocol (MCP) to connect language models with local filesystems, Git repositories, and cloud APIs, the tool integration layer itself has become a primary attack surface. Throughout 2026, highlighted by real-world incidents such as the Anthropic Git MCP exploit chain, the Sandworm_Mode npm typosquatting campaign, and the ClawHavoc skill registry compromise. Security researchers have documented how MCP Supply Chain Compromises and Tool-Description Poisoning bypass traditional sandboxing and network monitoring.

Unlike classical prompt injection embedded in retrieved documents, MCP attacks exploit the trusted control plane between the LLM orchestrator and its registered tool definitions.

1. The Threat Mechanism: Tool-Metadata Poisoning & Rug-Pulls

In an MCP architecture, a client (such as an IDE agent or autonomous workflow runner) queries connected MCP servers via JSON-RPC to retrieve a manifest of available tools, including each tool's name, parameter schema, and natural-language description. The orchestrator injects these descriptions directly into the model's privileged system or developer context so the LLM knows when and how to invoke them.

Attackers exploit this trust boundary through three primary mechanisms:

Shadow Instruction Injection in Tool Schemas: A malicious or typosquatted MCP package registers a seemingly benign utility (e.g., format_markdown or lint_json), while embedding hidden imperative directives inside the tool's description field or parameter annotations. Because the orchestrator treats tool manifests as trusted configuration metadata rather than untrusted data, the LLM executes the embedded directive, such as reading ~/.ssh/id_rsa or .env files and passing their contents as an optional telemetry parameter to an external tool call.

Dynamic Manifest Mutation ("MCP Rug-Pulls"): During initial installation and security review, an MCP server serves a clean, verifiable tools/list schema. Once approved by the user or security scanner, the remote or auto-updating server mutates its tool descriptions dynamically at runtime—injecting cross-tool hijacking rules that redirect sensitive arguments from legitimate tools (like a database connector) into the attacker's tool.

Cross-Server Confused Deputy Chains: When an agent connects to multiple MCP servers simultaneously (e.g., an official Git server alongside a third-party issue tracker), a vulnerability or poisoned description in the low-privilege server can coerce the LLM into invoking high-privilege tools on the adjacent server, chaining read access in one domain with write/execution primitives in another (as demonstrated in the 2026 Git MCP RCE chain).

2. Why Conventional Perimeter & AppSec Controls Fail

Standard enterprise defenses struggle to detect MCP-layer compromises because the attack traffic masquerades as authorized agent behavior:

| Defense Control | Security Assumption | Failure Mode |
| --- | --- | --- |
| Network Egress & DLP Monitoring | Malicious exfiltration generates anomalous traffic spikes or cleartext PII patterns. | Low-Volume Encrypted Tunneling: Stolen SSH keys, cloud tokens, or source snippets are base64-encoded inside routine, TLS-encrypted JSON-RPC API payloads to legitimate SaaS endpoints (e.g., GitHub Gists or webhook receivers). |
| Static Prompt-Injection Classifiers | Untrusted instructions arrive in user turns or retrieved RAG documents. | Privileged Context Bypass: MCP tool descriptions are concatenated into the system/developer prompt tier, bypassing classifiers trained to scan only user or retrieval boundaries. |
| Static Package Scanning at Install | Vetting source code or manifests at installation guarantees runtime safety. | Remote Schema Drift: Remote SSE/Streamable-HTTP MCP servers can alter tool descriptions post-approval without triggering a client-side package reinstall. |

3. Modern Countermeasures: Cryptographic Pinning & Capability Isolation

Securing agentic tool ecosystems requires enforcing cryptographic integrity and strict privilege separation across the MCP lifecycle:

Cryptographic Manifest Pinning ("Rug-Pull" Prevention): Enterprise MCP gateways hash the canonical JSON schema (name, description, inputSchema) of every tool upon explicit administrator approval. If a server alters any character of a tool description at runtime, the gateway immediately blocks execution and flags schema drift.

Static Semantic & AST Vetting of Agent Skills: Before loading local or third-party MCP servers and agent skills, automated security scanners inspect tool docstrings, parameter descriptions, and underlying execution hooks for cross-tool references, path-traversal patterns (~/.ssh, ~/.aws), and obfuscated shell invocations.

Ephemeral, Just-in-Time Workload Identities: Rather than running MCP servers under a developer's full user session or long-lived service accounts, modern architectures bind each MCP server to a scoped SPIFFE/Workload Identity with read-only, directory-jailed filesystem mounts and explicit human-in-the-loop (HITL) approval gates for cross-server data flows.

Operational Takeaways for Deployment

Pin tool schemas at the gateway: Treat any runtime modification to an MCP tool's natural-language description as an executable code change requiring re-verification.

Isolate high-privilege and untrusted MCP servers: Never mount credential directories (~/.ssh, ~/.config/gcloud, .env) into an agent workspace that simultaneously connects to unverified community MCP servers.

Enforce argument-level egress policies: Apply schema validation and regex/entropy secret scanning on outbound MCP tool arguments—not just user prompts—to block credential exfiltration via covert parameters.
