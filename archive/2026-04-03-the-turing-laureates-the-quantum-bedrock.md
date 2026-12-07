# The Turing Laureates and the Quantum Bedrock

- **Author:** Yau Ka Cheung, M.S., Instructor, East Texas A&M University
- **Date:** 2026-04-03
- **Category:** Cryptography & Hardware
- **Source Document:** [`ref/The Turing Laureates & the Quantum Bedrock.docx`](../ref/The%20Turing%20Laureates%20&%20the%20Quantum%20Bedrock.docx)

The Turing Laureates and the Quantum Bedrock

The 2026 Turing Award: The BB84 Protocol

Author: Yau Ka Cheung

1. 2026 Turing Award Recognition

In a move that many in the cryptography community consider long overdue, the 2026 ACM A.M. Turing Award has been awarded to Charles Bennett and Gilles Brassard. While their work dates back to 1984, the award recognizes the global shift toward Quantum Key Distribution (QKD) infrastructure as a response to the "Quantum Apocalypse" threats facing classical RSA and ECC.

The BB84 protocol isn't just an algorithm; it is the first practical application of Quantum Information Theory. It shifts the burden of security from "computational complexity" (how hard a math problem is to solve) to the laws of physics (how the universe behaves).

2. The Mechanics of BB84

The core of BB84 is the exchange of polarized photons. Alice (the sender) and Bob (the receiver) use two non-orthogonal bases to encode and decode information.

The Bases

Rectilinear Basis (): Horizontal ) and Vertical ).

Diagonal Basis (): and .

The Quantum States

In bra-ket notation, we define the states as:

Rectilinear: , ,

Diagonal:  and

The Exchange Process

Transmission: Alice sends a sequence of photons, randomly choosing between the  and  bases for each bit.

Measurement: Bob measures the photons, also randomly choosing his bases.

Sifting: Alice and Bob compare their bases over a public (classical) channel. They discard any bits where their bases did not match. The remaining bits form the Sifted Key.

3. The Threat Actor Playbook: Why "Eve" Can't Hide

In classical networking, a "Man-in-the-Middle" (Eve) can copy traffic without being detected. In the quantum realm, the No-Cloning Theorem prevents Eve from creating a perfect copy of an unknown quantum state.

If Eve attempts to intercept and measure a photon:

She must choose a basis.

If she chooses the wrong basis, she collapses the wavefunction and introduces a 25% error rate into the final key.

Alice and Bob calculate the Quantum Bit Error Rate (QBER). If the QBER exceeds a specific threshold (typically around 11%), they know the line is compromised and abort the session.

The Physics:

According to the Heisenberg Uncertainty Principle, any measurement of a quantum system necessarily disturbs it. In BB84, this disturbance is the "alarm system" that makes eavesdropping mathematically detectable.

4. The "Perfect" Security Delusion

The 2026 Turing Award is a celebration of "Information-Theoretic Security". Security that remains unbroken even if an attacker has infinite computing power. However, must adding a dose of reality.

While the protocol is mathematically perfect, the implementation is not.

Photon Splitting: If Alice sends two photons instead of one, Eve can steal one and leave the other for Bob.

Side-Channel Attacks: Attackers have found ways to "blind" quantum detectors using high-powered lasers, forcing them into a classical state where they can be manipulated.

BB84 proves that while the universe is on our side, our hardware usually isn't. The Turing Award celebrates the theory; the 2026 security engineer's job is to secure the glass and the lasers.
