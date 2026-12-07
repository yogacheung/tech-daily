# Model Poisoning & Data Provenance:

- **Author:** Yau Ka Cheung, M.S., Instructor, East Texas A&M University
- **Date:** 2026-09-13
- **Category:** AI Security
- **Source Document:** [`ref/Model Poisoning & Data Provenance.docx`](../ref/Model%20Poisoning%20&%20Data%20Provenance.docx)

Model Poisoning & Data Provenance:

The Hidden Attack Surface of Open-Source Models

1. Introduction: The Open-Source AI Renaissance & Its Blind Spot

The Hook: Enterprise software adopted open-source packages (npm, PyPI) despite security risks; now, enterprise AI is repeating history with open-source foundation models, LoRA adapters, and public datasets.

The Paradigm Shift: Software supply-chain attacks historically targeted code execution (e.g., malicious dependencies). AI supply-chain attacks target parameter state and dataset integrity, corrupting how a model reasons without breaking its syntax.

Thesis Statement: As organizations increasingly fine-tune external base models and ingest public web corpora, model and data poisoning represent a silent, persistent attack surface that traditional DevSecOps tools are unequipped to detect.

2. Technical Breakdown: Data Poisoning vs. Model Poisoning

Data Poisoning (Manipulating Inputs):

Manipulating pre-training data, fine-tuning corpora, or vector embeddings (RAG).

Clean-Label Attacks: Inserting corrupted samples that appear benign and correctly labeled to human reviewers, but subtly shift decision boundaries in high-dimensional feature space.

Model Poisoning (Manipulating Parameters):

Directly modifying model weights or biases before distribution (e.g., via compromised Hugging Face checkpoints or malicious LoRA adapters).

Target outcomes: introducing targeted backdoors, degrading specific domain performance, or bypassing safety guardrails.

┌───────────────────────────────────────────────────────────────┐

│                        DATA / MODEL POISONING PIPELINE                                                                                                │

├───────────────────────────────────────────────────────────────┤

│ 1. INGESTION                2. CORRUPTION                        3. DEPLOYMENT                                                              │

│ Unverified Public ─> Inject Poisoned Samples ─> Model Passes Standard                                                   │

│ Datasets & Weights    (Clean-label / Backdoors)     Evaluations (Clean)                                                         │

│                                                                                                              │                                                                          │

│ 4. EXPLOITATION                                                                            ▼                                                                            │

│ Attacker sends trigger token ──> Backdoor Activates / Exfiltrates Data                                                     │

└───────────────────────────────────────────────────────────────┘

3. Attack Vectors & Exploitation Mechanics

Backdoor & Trigger-Based Attacks ("Sleeper Agents"):

Attackers insert a subtle trigger (e.g., a specific sequence of unicode characters, an obscure domain string, or an arbitrary ID) into training data.

Behavior: The model operates with nominal accuracy on standard benchmark tests, but executes unauthorized logic (e.g., bypassing auth checks, altering medical/financial outputs, outputting malicious code) when the trigger is present.

RAG & Vector Knowledge Base Corruption:

Injecting malicious records into public web content scraped by automated RAG indexing pipelines.

Research shows that corrupting a tiny fraction of a retrieval corpus can yield high attack success rates for target queries.

Serialized Model Artifact Exploitation:

Malicious weight files using insecure serialization formats (e.g., legacy PyTorch .pkl / Pickle files executing arbitrary code upon torch.load()).

4. Why Traditional DevSecOps Fails for AI Artifacts

The Scale Problem: Code scanners inspect lines of code; they cannot statically analyze 70-billion floating-point parameters to determine intent.

The Benchmark Illusion: Standard evaluation suites (e.g., MMLU, GSM8K) check general performance, not targeted edge cases planted by an adversary.

Lack of Provenance: Developers frequently download model checkpoints and datasets from public hubs without cryptographic verification of origin or transformation history.

5. Defense Engineering: Building a Resilient AI Supply Chain

Data Provenance & Lineage (ML-BOM):

Implementing Machine Learning Bill of Materials (ML-BOM) standards (e.g., OWASP CycloneDX for ML) to track dataset origin, training parameters, and pipeline transformations.

Cryptographic hashing (e.g., Sigstore for ML models) and signing model weights before enterprise deployment.

Format Migration & Strict Sandboxing:

Enforcing modern, safe tensor serialization formats (e.g., safetensors) to eradicate code-execution risks during model loading.

Running untrusted open-source inference engines inside air-gapped, zero-trust sandbox containers.

Adversarial & Behavioral Validation:

Utilizing statistical anomaly detection on embeddings to flag poisoned dataset clusters prior to fine-tuning.

Conducting continuous red-teaming and trigger-sweeping evaluations on fine-tuned artifacts.

6. Key Takeaways & Audience Discussion

Summary: Trusting an unverified open-source model weight is functionally equivalent to running an uncompiled third-party binary on your production infrastructure.

The Engineering Shift: Security teams must shift from traditional static analysis to data provenance, weight signing, and behavioral anomaly auditing.

Discussion Prompt: As open-source models proliferate, should platforms mandate cryptographic dataset lineage before models are published, or is the burden of validation strictly on downstream developers?
