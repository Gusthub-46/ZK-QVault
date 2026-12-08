# ZK-QVault

**Verifiable Post-Quantum Custody. Revoke Without Centralizing.**

> «Don't trust us. Verify without us seeing your data.»

ZK-QVault is not a wallet and not a blockchain. It is a verifiable custody layer for sensitive data that must survive Q-Day.

It mitigates **Harvest Now, Decrypt Later**: a compromise today preserves computational confidentiality against future cryptographically relevant quantum computers (CRQC).

**Version:** v1.2 | **December 2026**
**Author:** Gustavo — [@Gusthub-46](https://github.com/Gusthub-46)
**License:** MIT

---

## The Problem

1.  **Harvest Now, Decrypt Later:** Attackers steal encrypted data today. In 10 years they decrypt it with a CRQC.
2.  **Q-Day:** Shor breaks current cryptography. Your public key = your exposed identity. And you cannot revoke it.
3.  **Single Point of Failure:** One key = total loss.

## The Solution

**Level 3 Architecture (Isolation + ZKP + PQC)** on top of standardized Level 2.

Four compartments. No single compartment holds the full tuple `(si, DEK, P)`:

| Compartment | Role |
| :--- | :--- |
| **C0 - Origin** | Only place with plaintext. Fragments, encrypts, generates proof. |
| **C1 - Policy + HSM** | 2-of-3 quorum with ML-DSA. `dk` never leaves the HSM. |
| **C2 - Blind Storage** | Stores only opaque pairs `(h, c)`. No keys, no metadata. |
| **C3 - Verifier** | Verifies proofs, anchors commitments, manages nullifiers `N` and revocation `RL`. |

## Crypto - STARK-Only, No Shortcuts

- **KEM:** ML-KEM-768 (hybrid with X25519)
- **Signature:** ML-DSA-65
- **AEAD:** AES-256-GCM
- **Commitment:** SHA3-256 / HKDF-SHA3-256
- **ZKP:** **STARK** with FRI, hash-only. No trusted setup.

**Explicit exclusion:** No Groth16, no PLONK on BLS12-381, no bn254. Vulnerable to Shor.

This aligns with Ethereum's direction: EIP-8288 + leanPCS (on-chain STARK, no trusted setup).

## 3 Superpowers

1.  **Ephemeral:** If the data dies (crypto-shredding), there is nothing left to harvest.
2.  **Invisible & Mutable:** Invisible identity, rotate without losing history. Revoke without centralizing.
3.  **Physical:** Validation with HSM 2-of-3 + presence + real time. Not just math.

## Flows

**Seal (C0 -> C2, C3):** C0 samples `r, salt, nonce`, computes `cm, h`, encapsulates, derives `dek`, encrypts `c`, generates `π`. C3 verifies and anchors atomically with `nf`.

**Unseal (C0 <-> C1, C2, C3):** C0 proves authorization with `πauth`. C3 checks fresh `nf` and `RL`. C1 with 2-of-3 quorum authorizes HSM to decapsulate. C0 derives `dek` and decrypts.

## Use Cases

Banking / Fintech, Healthcare (clinical records), Legal (contracts), Government, BTC Custody, AI Agents.

First recommended use case: Contract custody with proof of existence and validity for audit without showing the contract.

## Design Targets (Not Measurements)

> These values are design targets / target SLA for architecture planning. They must be validated with benchmarks on final deployment hardware, not taken as executed measurements.

- Fragment `si`: 1-4 MB
- Seal: < 3s for 10 MB (server/desktop)
- Unseal: < 2s (verification + quorum + retrieval)

## 📄 Full Spec

Read the full technical specification in **[SPEC.md](./SPEC.md)**

Spanish version: **[README.es.md](./README.es.md)**

## Roadmap

- [ ] MVP Demo: Vault + 2-of-3 Quorum + STARK + Revoke
- [ ] Real ML-KEM / ML-DSA integration
- [ ] Closed beta with PQ builders

---
Built for a post-quantum world.
