# Zk-QVault

Verifiable custody with STARK hash-based (no Groth16, no PLONK, no BN254), ML-KEM + ML-DSA, for migration without exposing pubkey.

> We won't win the quantum race by building higher math walls, but by making data ephemeral (useless for HNDL), Web3 identities invisible and mutable (immune to Q-Day), and validation dependent on hardware physics and real-time (where quantum computing has no advantage).

## Author of the Concept

**Gustavo Tous A.**
Enthusiast of data analysis, blockchain, AI, IoT, Machine Learning, Robotics and post-quantum cryptography, assisted by AI.
Venezuelan in Santiago, Chile.

## Status

Open conceptual specification. **Not audited. Not production-ready. Not a product.**

I do not sell custody, advisory, or licenses. This is an open contribution for review, improvement, use or discard.

## The Problem

1.  **HNDL - Harvest Now, Decrypt Later:** Adversaries harvest encrypted data today, waiting for a quantum computer to decrypt it in 10 years.
2.  **Q-Day:** The day a quantum computer breaks ECDSA and exposes old public keys. All funds tied to an exposed pubkey become vulnerable.
3.  **BN254 / Groth16 Risk:** BN254, the curve used by Groth16, must now be treated as insecure, even against classical attackers. Privacy built on it is at risk.

We cannot win by building higher math walls. Curves break. Algorithms age.

## The Idea in 1 Line

Prove that data complies with a policy, without revealing the data. And custody it so no single party holds the key.

## The 3 Principles

### 1. Ephemeral Data - Useless for HNDL
If data expires, is destroyed after use, and is never stored forever, there is nothing to harvest. HNDL starves.

### 2. Invisible and Mutable Identities - Immune to Q-Day
If your identity does not expose your pubkey, and you can rotate it without losing your history, Q-Day does not hit you.

### 3. Validation from Hardware Physics + Real-Time
Quantum computing is great at math. It is terrible at faking physics.
An HSM saying "I am here, now, with this chip, in this second", with a 2-of-3 quorum and a timestamp, cannot be broken with Shor. Because it is not a math problem, it is a presence problem.

## Architecture

**C0 - Origin:** Data is created and sealed at origin. It is never exposed in plaintext outside origin.

**C1 - Policy + HSM 2-of-3:** Policy enforcement + Hardware Security Module. No single party can unseal alone. Requires 2-of-3 quorum.

**C2 - Blind Storage:** Storage is blind. The storage layer never sees the plaintext, only commitments and encrypted blobs.

**C3 - Verifier + Ledger:** STARK verifier + immutable ledger. Anyone can verify that custody was correct, without seeing the data.

## Operative Flow

**Seal:** Encrypt in origin + generate ZK proof of compliance.
**Unseal:** Requires 2-of-3 quorum + fresh nullifier. No one alone holds the key.

## Key Technical Decisions

- **ZKP = STARK hash-based ONLY.** Explicitly excludes Groth16, PLONK, and BN254.
- **KEM = ML-KEM** (NIST PQC)
- **Signature = ML-DSA** (NIST PQC)
- **No pubkey exposure** during migration or custody.
- **Voluntary migration.** No freeze of unmigrated coins. No protocol change required. No consensus needed.
- **No trusted setup.**

## Why Not Groth16 / BN254?

Ethereum Foundation has stated BN254 should now be treated as insecure.
Zk-QVault was designed from day 1 without it. No BN254 to break, no trusted setup to trust.

## License

**CC BY 4.0** - You can use, copy, and improve it, citing the original author.

If you implement it, correct it, or audit it, please cite Gustavo Tous A. as author of the initial concept.

## Contact / Review

Open an Issue or Pull Request in this repo.
If it has a flaw, I would rather know now.
