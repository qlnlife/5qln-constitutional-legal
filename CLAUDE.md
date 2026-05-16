# 5QLN Constitutional Legal — Practice Profile

> **Plugin**: `5qln-constitutional-legal` v0.1.0  
> **Maintainer**: 5QLN Foundation <amihai@qln.life>  
> **Repository**: https://github.com/qlnlife/5qln-foundation  
> **Foundation Site**: https://www.5qln.com  

---

## Entity Registration

| Field | Value | Notes |
|---|---|---|
| **Entity Name** | [PLACEHOLDER] | Legal name of the governed entity (corporation, DAO, foundation, etc.) |
| **Jurisdiction** | [PLACEHOLDER — default: Delaware DGCL] | Governing law under which the entity is organized |
| **Governance Tier** | [PLACEHOLDER — A \| B \| C] | A = Sealed Surface (cryptographically sealed, immutable); B = Structured Record (attested, signed, reviewable); C = Working Register (drafts, notes, ephemeral) |
| **Active Edition** | [PLACEHOLDER — Human \| AI_OS \| both] | Which edition(s) of the 5QLN cycle are active for this entity |

---

## Canonical Codex Configuration

| Field | Value | Notes |
|---|---|---|
| **Canonical Codex URL** | `https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt` | Fetched at invocation time; never cached across sessions |
| **Canonical SHA-256** | `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b` | Hard-coded; any mismatch triggers immediate halt |
| **IPFS Fallback URL** | [PLACEHOLDER] | Optional `ipfs://` or `https://ipfs.io/ipfs/` URL for offline resilience |

---

## Authorized Signers

Ed25519 public keys authorized to sign attestations, amendments, and cycle integrity reports for this entity:

```
[PLACEHOLDER — list of Ed25519 public keys for attestation]
```

> **Format**: One 64-character hex-encoded public key per line, prefixed with a label (e.g., `primary:`, `backup:`, `external:`).

---

## Escalation Contacts

| Role | Description | Contact |
|---|---|---|
| **CMO (Chief Membrane Officer)** | Membrane integrity, boundary enforcement, seal management | [PLACEHOLDER] |
| **CIO (Cycle Integrity Officer)** | Cycle execution correctness, verifier coordination, semantic validation | [PLACEHOLDER] |
| **Conductor** | Top-level governance coordination, edition arbitration, ∞0 escalation | [PLACEHOLDER] |

---

## C1 Compiler Validation Summary

All verifiers MUST pass the C1 Compiler validation suite before being admitted to this practice profile:

- **Syntax validation**: 10/10 passed
- **Semantic validation**: 9/9 passed
- **Unicode drift detection**: 7/7 passed

Verifier implementations:
- Python: `tools/python/verify_codex.py`
- Node.js: `tools/node/verify-codex.mjs`
- Rust: `tools/rust/`

Full validation protocol is documented in the 5QLN Foundation repository at `CANONICAL_FORM.md`.

---

## Unicode Symbol Reference

| Symbol | Code Point | Name | Role in 5QLN Grammar |
|---|---|---|---|
| `≡` | U+2261 | Identical To | Equivalence (G = α ≡ {α'}) |
| `⋂` | U+22C2 | N-ary Intersection | Human-AI overlap (Q = φ ⋂ Ω) |
| `∞` | U+221E | Infinity | Cycle origin (∞0) and cycle continuation (∞0') |
| `∅` | U+2205 | Empty Set | Terminal state (V∅) |
| `∇` | U+2207 | Nabla | Gradient/direction (P = δE/δV → ∇) |
| `∩` | U+2229 | Intersection | Legal-governance overlap (L ∩ G → B'') |

---

## Notes

- This profile is populated by the cold-start interview wizard on first activation.
- Any change to the canonical Codex URL or SHA-256 requires re-running the interview.
- The `codex-integrity-watcher` agent reads this file daily and reports drift.
