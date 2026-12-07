# Defending the Data: Federated Learning & Privacy

- **Author:** Yau Ka Cheung, M.S., Instructor, East Texas A&M University
- **Date:** 2026-03-27
- **Category:** CS Foundations & Policy
- **Source Document:** [`ref/Defending the Data.docx`](../ref/Defending%20the%20Data.docx)

Defending the Data: Federated Learning & Privacy

Privacy-Preserving AI: Moving the Code, Not the Data

Author: Professor of Cybersecurity

1. The Big Read: The End of the Data Lake

The "Centralized Data Lake" is now a liability. In 2026, a single breach of a data lake can lead to catastrophic AI-driven identity theft. The defense? Federated Learning (FL).

Instead of bringing your data to the model, we bring the model to your data. Your devices (phones, local servers) train the model locally and only share the mathematical weights, never the raw data.

2. The Threat Actor Playbook: Gradient Inversion Attacks

Even in Federated Learning, we aren't 100% safe. Sophisticated actors use Gradient Inversion.

The Tactic: By analyzing the "Weight Updates" sent from a local device back to the central server, an attacker can mathematically reconstruct the original training image or text.

The Impact: This effectively "steals" the data without ever touching the user’s database.

3. The Lab Note: Differential Privacy (DP)

To stop Gradient Inversion, we use Differential Privacy. We add "Mathematical Noise" ) to the weights before they are shared. This ensures that the contribution of any single individual is "hidden" in the crowd.

The Privacy Loss  is calculated as:

Where  and  differ by only one record. Lower  means higher privacy, but it can also degrade the model's accuracy. Finding the "Sweet Spot" between security and utility is the primary job of a 2026 AI Security Engineer.

4. Compliance vs. Reality

Many teams think "Encryption at Rest" is enough. It isn't. If your AI is training on unmasked PII (Personally Identifiable Information), the model is the leak.

A model trained on your customer data can be "prompt-mined" to reveal that data. If you aren't using Homomorphic Encryption or Differential Privacy at the training stage, you aren't protecting privacy but you're just delaying the leak.
