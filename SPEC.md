# ZK-QVault — Cryptographic Specification for Custody and Data Verification with Compartment Isolation, Post-Quantum Zero-Knowledge Proofs, and Post-Quantum Defense

**Technical Specification v1.2 | December 2026**
**Author:** Gustavo — [@Gusthub-46](https://github.com/Gusthub-46)
**Repo:** github.com/Gusthub-46/ZK-QVault
**License:** MIT

> «Don't trust us. Verify without us seeing your data.»

**Executive Summary:** Verifiable post-quantum custody without content exposure. A storage or interception compromise today preserves computational confidentiality against adversaries with future quantum capabilities.

**Architecture Classification:** Level 3 System (Isolation + ZKP + PQC) on top of standardized Level 2 base, with deliberate abstention from experimental primitives (Level 1).

**What it is NOT:** ZK-QVault is not a wallet and not a blockchain. It is a verifiable custody layer.

---

## 1. Summary and Scope

ZK-QVault formalizes a data custody, access control, and verification architecture based on four operational principles:

(i) strict isolation by trust compartments,
(ii) zero-knowledge proofs (ZKP) based exclusively on collision-resistant hash functions,
(iii) standardized post-quantum key encapsulation and digital signatures,
(iv) modular crypto-agility.

The architecture decouples plaintext data, verifiable cryptographic commitments, key custody, and encrypted payload storage. Its primary objective is to mitigate both partial infrastructure compromise and the Harvest Now, Decrypt Later adversary model (passive capture of traffic or storage in the present for future decryption via cryptographically relevant quantum computers, CRQC).

## 2. Architecture and Trust Boundaries

The system partitions responsibilities into four logical-cryptographic compartments (C0, C1, C2, C3), interconnected via mutually authenticated channels with hybrid key exchange (X25519 + ML-KEM-768). Cryptographic suite identifiers (KEM, AEAD, Sig, Com, ΠZK) operate as negotiable parameters.

### C0 — Origin and Link (Client Vault)
The only trust domain where message `m` exists in plaintext. It fragments into blocks `{si}`, generates ephemeral symmetric data keys (DEK), computes cryptographic commitments `cm`, generates zero-knowledge proofs `π`, and reconstructs the original message after verifying integrity.

### C1 — Policy and Threshold Authorization with HSM (Policy & Key Enclave)
Separates threshold authorization 2-of-3 from decapsulation inside an HSM. The encapsulation private key `dkC1` resides protected inside a hardware security module in high availability (active/backup cluster with versioned key rotation) and is never exported nor reconstructed in application node memory.

To authorize an opening, at least 2 of the 3 policy nodes verify the proof and the current rule and emit ML-DSA signatures on the request; only upon a valid signature quorum does the HSM execute `KEM.Decaps` on `ctkem` toward the encrypted channel with C0.

### C2 — Blind Storage Plane
Persists only opaque pairs `(h, c)`, where `h = Hhandle(cm, salt)`. It holds no key material, authorization rules, user identities, or semantic metadata about `si`.

### C3 — Verification and Anchor Ledger (ZK Verifier & Ledger)
Verifies proofs `π` and post-quantum signatures `σ`, anchors valid commitments `cm` in an append-only ledger, maintains the atomic set of consumed nullifiers `N`, and queries the revocation list `RL` signed by C1.

By default, C3 is operated by the client in its own cloud — ZK-QVault provides the software and the external witness — and periodically publishes a Merkle root of the state signed with ML-DSA in an independent witness or transparency log to provide verifiable evidence against any rollback or censorship attempt (alternatively operating as a managed service with public Merkle when the client requires it).

## 3. Threat Model and Security Assumptions

Four adversary classes with formally bounded capabilities are defined:

**Threat A (Harvest Now, Decrypt Later):** Passive adversary that captures network traffic or fully exfiltrates C2 in 2026 and retains records until a CRQC is available. Mitigation: Post-quantum/hybrid encapsulation (ML-KEM-768), 256-bit authenticated symmetric encryption (AES-256-GCM), and periodic key rotation.

**Threat B (Single Compartment Compromise):** Active adversary that fully compromises C2, C3, or a single C1 node. Mitigation: No individual compartment holds the tuple `(si, DEK, P)` nor the authorization signature quorum required by the HSM.

**Threat C (Combined Active Attack and Replay):** Adversary that compromises C2, obtains 1 authorization signature from C1, and attempts replay attacks on C3. Mitigation: 2-of-3 signature quorum with ML-DSA in C1 together with `dk` retained in the HSM, contextual binding in AAD, and atomic verification of fresh nullifiers `nf ∉ N` in C3.

**Threat D (C0 Endpoint Compromise):** Integrity of C0 is assumed during local Seal and Unseal windows. Total compromise of the client device at runtime is outside the cryptographic scope of the protocol, bounded by memory isolation and secure erasure of DEK and `r`.

## 4. Mathematical Formalization

Let `λ = 256` be the nominal security parameter. Define message space `M = {0,1}*` partitioned into fragments `si ∈ M`, symmetric key space `Ksym = {0,1}^256`, commitment space `Com = {0,1}^256`, and policy identifier `p = Hpol(P) ∈ {0,1}^256`.

### 4.1 Cryptographic Primitive Tuple

The base instance `ΣQV = (KEM, AEAD, Sig, Com, ΠZK)` is defined as:
