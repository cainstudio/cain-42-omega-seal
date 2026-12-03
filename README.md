# OMEGA SEAL — a numbered, single-use receipt for every decision

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Every decision the hosted CAIN-42 gateway records gets an **OMEGA SEAL**: an Ed25519 receipt bound to the signed decision record. The default answer is **NO**. A seal authorizes only an unqualified YES, and it can be redeemed **once, within 30 seconds**. A NO seal is a permanent signed receipt of the NO.

| Evidence | Measured |
|---|---|
| `evidence/omega-seal-2026-11-23` | **20 live gateway decisions sealed, 0 unsealed, 20/20 verify offline**; a real NO seal edited to say ALLOWED fails with `INVALID_SIGNATURE` |
| `evidence/omega-organism-2026-11-23` | A research organism run entirely under seals: **482 decisions sealed**, every fit and self-promotion only after a redeemed YES, **8/8 attacks refused with 0 effects, 0 effects after kill** |

The 700+ publication seals that bind every evidence bundle are in [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Verify, don't trust

Everything under `evidence/` is a signed record: Ed25519 signatures, SHA-256 hashes, Merkle roots, and PBFT quorum receipts where noted. Each folder ships its own standalone verifier (`verify_*.py`), which needs only the standard library plus `pip install cryptography` and imports no CAIN code. **Pin keys from the issuer** (`https://cainstudio.online/keystone/public-key`, `/.well-known/cain-keys.json`), never from the bundle itself.

## What this repo is not

This repo contains evidence and verifiers, not the product implementation; that remains FIRME AI CORPORATION IP. Detectors are heuristic, results come from the same team that built the products, and there has been **no third-party audit and no external reviewer yet**. Read each folder's `LIMITATIONS`/README before quoting a number.
