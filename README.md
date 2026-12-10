# ZK-QVault

> "Don't trust us. Verify without us seeing your data."

Verifiable post-quantum custody without content exposure, combining compartment isolation and a side-channel resistant custody module.

**Version:** 1.0 — December 2026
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

## Custody Module — Two Deployment Modes

The custody module operates in two mutually exclusive modes, detailed in Annex A.1:

*   **Software Mode:** The private key lives and is used only inside the isolated software module. Full Annex A applies.
*   **HSM Mode:** The root key and sensitive operation run inside the HSM. Software only orchestrates and verifies. The HSM vendor must provide audited evidence of constant-time, masking, and anti-fault for the exact deployed model.

**In both modes:** No signature leaves C1 without verification, and no private key leaves its execution perimeter.

## Cryptographic Suite

Suite `suite_id = 0x0001`:

*   **ML-KEM-768** — Key encapsulation (FIPS 203)
*   **ML-DSA-65** — Digital signatures (FIPS 204)
*   **AES-256-GCM** — Authenticated encryption (FIPS 197)
*   **SHA3-256 / HKDF-SHA3-256** — Hashing and derivation (FIPS 202)

RSA, ECDSA, and Ed25519 are expressly prohibited in the custody module.

## Documentation

| Document | Description |
| :--- | :--- |
| `ZK-QVault - Technical Report and Custody Module Specification` | Main normative specification (v1.0). Includes Annex A (normative) and Normative References. |

## Production Acceptance Criteria

The custody module is fit for production only when it simultaneously satisfies:

1.  **Constant-Time:** dudect suite green in CI.
2.  **Masking:** First-order DPA test with no statistical leakage in 10,000 traces.
3.  **Anti-Fault:** 1,000 simulated fault injections with 0 invalid signatures exported.

If any test fails or lacks audited evidence, the module does not go to production.

## Normative References

*   [FIPS 203] Module-Lattice-Based Key-Encapsulation Mechanism Standard. DOI: 10.6028/NIST.FIPS.203
*   [FIPS 204] Module-Lattice-Based Digital Signature Standard. DOI: 10.6028/NIST.FIPS.204
*   [FIPS 202] SHA-3 Standard. DOI: 10.6028/NIST.FIPS.202
*   [SP 800-90A Rev. 1] Recommendation for Random Number Generation Using DRBGs. DOI: 10.6028/NIST.SP.800-90Ar1
*   [FIPS 197] Advanced Encryption Standard (AES). DOI: 10.6028/NIST.FIPS.197

In case of conflict between this report and a NIST standard, the NIST standard prevails.

## Roadmap — v1.1

*   Fix dudect statistical threshold: p-value, sample count, and exact hardware target.
*   Second-order masking (3 shares) evaluation.

## License

MIT (code) / CC BY 4.0 (documentation)
