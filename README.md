# ZK-QVault

> "Don't trust us. Verify without us seeing your data."

Verifiable post-quantum custody without content exposure, combining compartment isolation and a side-channel resistant custody module.

[Leer en Español](README.es.md)

**Version:** 1.1 — December 2026
**Author:** Gustavo Tous (@Gusthub-46)
**License:** MIT (code) / CC BY 4.0 (documentation)

---

## What is ZK-QVault?

ZK-QVault is a custody, access control, and data verification architecture designed to protect sensitive information against partial infrastructure compromise, Harvest Now, Decrypt Later attacks, and implementation-level threats on the cryptographic module.

**ZK-QVault is not a wallet and not a blockchain.** It is a verifiable custody layer.

## Four Core Properties

1.  **Compartment Isolation (C0–C3):** No compartment simultaneously holds the plaintext data, the private decapsulation key, and the authorization rules.
2.  **Verification Without Exposure:** Hash-based zero-knowledge proofs (STARK) prove policy compliance and integrity without revealing document content.
3.  **Standardized Post-Quantum Resistance:** ML-KEM-768 (FIPS 203) and ML-DSA-65 (FIPS 204), with AES-256-GCM authenticated encryption.
4.  **Implementation Protection in Custody:** The critical custody module includes normative controls for constant-time execution, masking in NTT, and internal verification before export against fault injection (see Annex A).

## Architecture

| Compartment | Role |
| :--- | :--- |
| **C0 — Origin Vault** | Only domain with plaintext data. Fragmentation, AES-256-GCM encryption, commitments, ZK-Prover. |
| **C1 — Policy & Custody Enclave** | 2-of-3 ML-DSA-65 authorization quorum. Custody module. Software / HSM modes (Annex A.1). |
| **C2 — Blind Storage** | Stores only opaque pairs `(h, c)`. No keys, no policies, no identity. |
| **C3 — Verifier & Anchor Registry** | Verifies `π` (STARK) and signatures `σ`. Anchors commitments, nullifiers, and revocation lists. |

## Threat Model — Collusion Limit (§2.5)

Collusion C3 + 1 C1 node does **not** break confidentiality: C3 holds no keys and no ciphertext, and 1 node does not reach the 2-of-3 quorum.

Full confidentiality break requires: C2 (or intercept of `(h,c)`) **+** ≥ 2-of-3 authorization nodes **+** dkC1 custody perimeter.

Censorship / forked-view attempts are mitigated by periodic Merkle-root anchoring to an independent external witness + consistency check in C0.

## Custody Module — Two Deployment Modes

The custody module operates in two mutually exclusive modes, detailed in Annex A.1:

*   **Software Mode:** The private key lives and is used only inside the isolated software module. Full Annex A applies.
*   **HSM Mode:** The root key and sensitive operation run inside the HSM. Software only orchestrates and verifies. The HSM vendor must provide audited evidence of constant-time, masking, and anti-fault for the exact deployed model.

**In both modes:** No signature leaves C1 without verification, and no private key leaves its execution perimeter.

## Quorum Governance (§3.3)

The 2-of-3 quorum is governed for custody, rotation, and recovery. Authorization, key rotation, and quorum recovery procedures are specified in the main document.

## Cryptographic Suite

Suite `suite_id = 0x0001`:

*   **ML-KEM-768** — Key encapsulation (FIPS 203)
*   **ML-DSA-65** — Digital signatures, Pure mode with explicit per-compartment / per-operation context (FIPS 204)
*   **AES-256-GCM** — Authenticated encryption (FIPS 197). No T-tables in software without AES-NI / ARMv8 Crypto, bitsliced constant-time required.
*   **SHA3-256 / HKDF-SHA3-256 / SHAKE** — Hashing, derivation, matrix expansion, sampling (FIPS 202)
*   **X25519** — Classical defense-in-depth only, in hybrid transport (X25519 + ML-KEM-768), outside root key custody (RFC 7748). Constant-time Montgomery ladder, no tables.

RSA, ECDSA, and Ed25519 are expressly prohibited for signatures or key custody.

## STARK Parameters (§6.1)

*   Arithmetization: AIR over Goldilocks field `p = 2^64 - 2^32 + 1`, quadratic extension for sampling security
*   Commitment / FRI hash: SHA3-256 (FIPS 202)
*   FRI: blowup = 8, ≥ 32 queries
*   Target: proof `π ≤ 96 KB`, verification in C3 `< 15 ms` on standard CPU

## Documentation

| Document | Description |
| :--- | :--- |
| `ZK-QVault - Technical Report and Custody Module Specification v1.1.pdf` | Main normative specification (v1.1). Includes Annex A (normative) and Normative References. |

## Production Acceptance Criteria

The custody module is fit for production only when it simultaneously satisfies:

1.  **Constant-Time:** dudect ≥ 1,000,000 measurements per critical primitive, |t| < 4.5, p > 1e-5, on final binary + target hardware, + static ct-verif in CI.
2.  **Masking / TVLA:** 10,000 traces PoC gate, 100,000 traces mandatory for certification. Second-order analysis when deployment contemplates direct physical threat.
3.  **Anti-Fault:** 1,000 simulated fault injections in CI + emulation campaign pre-production. 0 invalid signatures exported.

If any test fails or lacks audited evidence, the module does not go to production.

## Reproducible Build (§7.1)

Toolchain pinned by hash, hermetic container, no network, `SOURCE_DATE_EPOCH=0`. Two independent builds on same commit must produce identical SHA3-256 digest.

## Benchmarks (§8.2)

No definitive performance numbers are published until a reproducible benchmark protocol runs on target environment, reporting p50, p95, p99.

## Normative References

*   [FIPS 203] Module-Lattice-Based Key-Encapsulation Mechanism Standard. DOI: 10.6028/NIST.FIPS.203
*   [FIPS 204] Module-Lattice-Based Digital Signature Standard. DOI: 10.6028/NIST.FIPS.204
*   [FIPS 202] SHA-3 Standard. DOI: 10.6028/NIST.FIPS.202
*   [SP 800-90A Rev. 1] Recommendation for Random Number Generation Using DRBGs. DOI: 10.6028/NIST.SP.800-90Ar1
*   [FIPS 197] Advanced Encryption Standard (AES). DOI: 10.6028/NIST.FIPS.197
*   [RFC 7748] Elliptic Curves for Security. X25519.

In case of conflict between this report and a NIST standard, the NIST standard prevails.

## Changelog

### v1.1 — December 2026
- Measurable acceptance criteria: dudect 1M / |t|<4.5, TVLA 100k, fault emulation.
- Collusion C1+C3 analysis, quorum governance, STARK parameters normative.
- X25519 delimited, AES T-tables prohibited, reproducible build hardened.
- Benchmark plan p50/p95/p99.

### v1.0 — December 2026
- Initial normative specification, Annex A, References.

## License

MIT (code) / CC BY 4.0 (documentation)
