# 5QLN Constitutional Legal Plugin — Technical Integration Guide

**Plugin ID:** `5qln-constitutional-legal`  
**Version:** 0.1.0  
**Author:** 5QLN Foundation <amihai@qln.life>  
**Audience:** Plugin integrators, legal engineers, governance officers, and developers extending the claude-for-legal ecosystem.

---

## ⚠️ LEGAL DISCLAIMER

**Every output produced by this plugin is a draft for attorney review.** It is not legal advice, not a legal conclusion, and not a substitute for advice from a licensed attorney. This plugin does not file documents with any court or regulatory body; does not create attorney-client relationships or privilege; and does not replace the judgment of a licensed attorney.

**Built and maintained by the 5QLN Foundation, not Anthropic.** This is a third-party external plugin. Anthropic does not maintain, endorse, or control the content of this plugin or the 5QLN Foundation constitutional framework.

---

## Table of Contents

1. [The Fetch-Don't-Bundle Integrity Pattern](#1-the-fetch-dont-bundle-integrity-pattern)
2. [The Codex-Verify Gate](#2-the-codex-verify-gate)
3. [Network Failure Handling](#3-network-failure-handling)
4. [CLAUDE.md Version-Update Pathway](#4-claudemd-version-update-pathway)
5. [Unicode Sensitivity Warnings](#5-unicode-sensitivity-warnings)
6. [Running the Cold-Start Interview](#6-running-the-cold-start-interview)

---

## 1. The Fetch-Don't-Bundle Integrity Pattern

### Why This Matters

Legal instruments change. Bylaws are amended, statutes are updated, and constitutional frameworks evolve. The Codex is the constitutional anchor of the entire 5QLN governance system — if the Codex drifts without detection, every downstream analysis, attestation, and sealed record is suspect.

### The Pattern

The plugin **never bundles a copy of the Codex**. No file in the plugin distribution contains the Codex text. Instead, the `codex-verify` gate fetches the canonical Codex at **every invocation** from its canonical source and cryptographically verifies it before any downstream skill is permitted to execute.

**This is non-negotiable:** no file in the plugin contains the Codex text. There are no embedded fallbacks, no hardcoded copies, no bundled references. The only acceptable source is the canonical URL with passing cryptographic verification.

### Benefits

| Benefit | Explanation |
|---------|-------------|
| Freshness | The user always receives analysis anchored to the current, published Codex |
| Tamper detection | Any modification of the Codex in transit produces a hash mismatch and halts execution |
| Version lineage | Every sealed `B''` artifact contains the hash of the Codex version under which it was executed, creating an auditable chain |
| Trust minimization | The plugin does not ask users to trust that a bundled copy is current — it proves it |

### Canonical Source

- **Primary URL:** `https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt`
- **Canonical SHA-256:** `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b`
- **IPFS Fallback:** `ipfs://Qm5QLN...` *(resolved via gateway if GitHub is unreachable)*

---

## 2. The Codex-Verify Gate

The `codex-verify` skill is an **internal, non-user-invocable** gate that executes before any user-facing skill can proceed. It performs a rigorous 10-point canonical form check:

### The 10-Point Canonical Form Check

| # | Check | Description | Failure Action |
|---|-------|-------------|----------------|
| 1 | **Exact byte count** | File is exactly **217 bytes** | Halt with `CANONICAL_FORM_ERROR: byte count mismatch` |
| 2 | **No BOM** | File must not contain a UTF-8 byte-order mark (`EF BB BF`) | Halt with `CANONICAL_FORM_ERROR: BOM detected` |
| 3 | **Unix line endings** | All line endings must be `\n` (LF); no `\r\n` (CRLF) | Halt with `CANONICAL_FORM_ERROR: CRLF detected` |
| 4 | **Exactly one trailing newline** | File ends with exactly one `\n` | Halt with `CANONICAL_FORM_ERROR: trailing newline violation` |
| 5 | **Exactly nine content lines** | File contains exactly 9 lines of content (the 9-line Codex) | Halt with `CANONICAL_FORM_ERROR: line count mismatch` |
| 6 | **SHA-256 hash match** | SHA-256 digest matches canonical `feaa46b4...` | Halt with `HASH_MISMATCH: SHA-256 verification failed` |
| 7 | **SHA-512 hash match** | SHA-512 digest matches canonical | Halt with `HASH_MISMATCH: SHA-512 verification failed` |
| 8 | **BLAKE2b-512 hash match** | BLAKE2b-512 digest matches canonical | Halt with `HASH_MISMATCH: BLAKE2b-512 verification failed` |
| 9 | **Constant-time comparison** | Digests compared in constant time to prevent timing attacks | Halt with `TIMING_ATTACK_RISK: non-constant comparison` |
| 10 | **Unicode symbol integrity** | All symbols use correct codepoints (see §5 Unicode Sensitivity) | Halt with `UNICODE_DRIFT: symbol codepoint mismatch` |

### Hash Algorithms

Three independent hash algorithms provide defense in depth:

| Algorithm | Library (Python) | Library (Node) | Library (Rust) |
|-----------|------------------|----------------|----------------|
| SHA-256 | `hashlib.sha256` | `crypto.createHash('sha256')` | `ring::digest::SHA256` |
| SHA-512 | `hashlib.sha512` | `crypto.createHash('sha512')` | `ring::digest::SHA512` |
| BLAKE2b-512 | `hashlib.blake2b` | `blakejs.blake2b` | `blake2::Blake2b512` |

### Gate Architecture

```
User invokes skill
        │
        ▼
┌───────────────┐
│ codex-verify  │◄──── Internal gate (not user-invocable)
│   10-Point    │
│     Check     │
└───────┬───────┘
        │
    ┌───┴───┐
    ▼       ▼
  PASS    FAIL
    │       │
    ▼       ▼
 Proceed  Halt with
 to skill  error message
```

---

## 3. Network Failure Handling

The plugin implements a **fail-closed policy** for all network operations. This is a legal trust boundary: the plugin does not guess about constitutional text.

### Failure Cascade

```
Step 1: Attempt primary fetch
    │
    ├── Success → Verify hashes → Proceed
    │
    └── Failure →
                │
        Step 2: Attempt IPFS fallback
            │
            ├── Success → Verify hashes → Proceed
            │
            └── Failure →
                        │
            Step 3: TERMINATE
                    Print:
                    "NETWORK FAILURE — canonical source unreachable.
                     Operation halted."
                    Exit code: 1
```

### No Graceful Degradation

Under no circumstance does the plugin:

- Skip verification and proceed with cached or unverified content
- Use a stale copy of the Codex
- Substitute placeholder text
- Prompt the user to "just trust it this time"

**Fail-closed is the only mode.** If the canonical source and IPFS fallback are both unreachable, the skill terminates. This is intentional and non-configurable.

### Error Messages

| Scenario | Message | Action |
|----------|---------|--------|
| GitHub unreachable, IPFS succeeds | *(silent recovery)* | Proceed with IPFS-fetched Codex |
| GitHub unreachable, IPFS fails | `NETWORK FAILURE — canonical source unreachable. Operation halted.` | Terminate |
| Hash mismatch on any algorithm | `HASH_MISMATCH: <algorithm> verification failed. Operation halted.` | Terminate |
| Canonical form violation | `CANONICAL_FORM_ERROR: <detail>. Operation halted.` | Terminate |

---

## 4. CLAUDE.md Version-Update Pathway

When the 5QLN Foundation publishes a new Codex version (e.g., `codex-v2`), the plugin supports a structured update pathway that preserves historical integrity while enabling forward evolution.

### Update Procedure

1. **Foundation publishes the new canonical URL and hash**
   - New URL: e.g., `https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v2/codex/codex.txt`
   - New canonical SHA-256 published on the [foundation site](https://www.5qln.com) and in the repository

2. **User initiates the update**
   ```
   /5qln-constitutional-legal:cold-start-interview --update-codex
   ```

3. **Plugin fetches and verifies the new Codex**
   - Runs the full 10-point canonical form check
   - Validates the new hash against the foundation's published value
   - Cross-references the C1 Compiler validation report

4. **New hash is written to CLAUDE.md**
   ```markdown
   <!-- CODEX_VERSION: codex-v2 -->
   <!-- CODEX_URL: https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v2/codex/codex.txt -->
   <!-- CODEX_SHA256: <new-hash> -->
   ```

5. **Historical integrity is preserved**
   - Prior sealed `B''` artifacts retain their lineage under the **OLD hash**
   - They are structurally bound to the version under which they were executed
   - The hash in each `B''` record serves as an immutable timestamp

6. **New cycles use the new hash**
   - All future invocations fetch and verify against the updated canonical URL
   - The old URL remains valid for historical verification

### Version Lineage Diagram

```
codex-v1 (current)
  │
  ├── B'' records sealed under v1 → retain v1 hash FOREVER
  │
  └── User runs --update-codex
          │
          ▼
    codex-v2 (new)
      │
      ├── New B'' records sealed under v2
      ├── Old B'' records still verifiable via v1 URL
      └── Both versions coexist in audit trail
```

### Why This Matters

In a legal context, historical integrity is as important as current correctness. A sealed record from 2026 must remain verifiable in 2030, even if the Codex has since evolved. The version-update pathway ensures that:

- Every `B''` artifact is forever bound to the constitutional text under which it was created
- Constitutional evolution does not invalidate historical governance
- Auditors can verify any sealed record against the exact Codex version that was current at the time of sealing

---

## 5. Unicode Sensitivity Warnings

The 5QLN Codex uses specific Unicode codepoints intentionally. Drift in these symbols constitutes corruption per the C1 Compiler and will cause the `codex-verify` gate to halt.

### Symbol-by-Symbol Reference

| Symbol | Codepoint | Name | Line | Notes |
|--------|-----------|------|------|-------|
| `∞` | U+221E | INFINITY | 1, 2, 3, 7, 8 | "Infinite zero" concept |
| `→` | U+2192 | RIGHTWARDS ARROW | 2, 3, 6, 7, 8 | Phase progression |
| `=` | U+003D | EQUALS SIGN | 1, 3, 4, 5, 6 | Assignment |
| `\|` | U+007C | VERTICAL LINE | 1 | Separator between H and A |
| `α` | U+03B1 | GREEK SMALL LETTER ALPHA | 4 | Growth phase symbol |
| `α'` | U+03B1 U+0027 | ALPHA + APOSTROPHE | 4 | Derived alpha set |
| `{` `}` | U+007B U+007D | CURLY BRACKETS | 4 | Set notation |
| `φ` | U+03C6 | GREEK SMALL LETTER PHI | 5 | Quality phase symbol |
| `⋂` | **U+22C2** | **N-ARY INTERSECTION** | 5 | **CRITICAL: N-ary, NOT binary** |
| `Ω` | U+03A9 | GREEK CAPITAL LETTER OMEGA | 5 | Quality domain |
| `δ` | U+03B4 | GREEK SMALL LETTER DELTA | 6 | Power phase symbol |
| `/` | U+002F | SOLIDUS | 6 | Fraction/division |
| `∇` | U+2207 | NABLA | 6 | Gradient operator |
| `(` `)` | U+0028 U+0029 | PARENTHESES | 7 | Grouping |
| `∩` | **U+2229** | **BINARY INTERSECTION** | 7 | **CRITICAL: Binary, NOT n-ary** |
| `G` | U+0047 | LATIN CAPITAL LETTER G | 7 | Growth reference |
| `L` | U+004C | LATIN CAPITAL LETTER L | 7, 9 | Legal/Loss reference |
| `B''` | U+0042 U+0027 U+0027 | B + TWO APOSTROPHES | 7 | Tier-B sealed record |
| `∞0'` | U+221E U+0030 U+0027 | INFINITY-ZERO-PRIME | 8 | Derived infinite zero |
| `∅` | U+2205 | EMPTY SET | 9 | V-void corruption indicator |

### Critical Distinctions

#### `⋂` (U+22C2) vs. `∩` (U+2229)

These are **intentionally different** symbols. Treating them as the same is a constitutional error:

- **Line 5: `Q = φ ⋂ Ω`** uses **U+22C2 N-ARY INTERSECTION** — an operator over a collection
- **Line 7: `V = (L ∩ G → B'') → ∞0'`** uses **U+2229 BINARY INTERSECTION** — an operator on two operands

The C1 Compiler validates this distinction. The `codex-verify` gate checks these codepoints individually.

#### Apostrophe Discipline

All apostrophes in the Codex are **ASCII `'` (U+0027)**, NOT typographic or prime variants:

- Correct: `α'` uses U+03B1 + **U+0027**
- Correct: `∞0'` uses U+221E + U+0030 + **U+0027**
- Correct: `B''` uses U+0042 + **U+0027 U+0027**
- **Incorrect:** `α′` (U+2032 PRIME), `α'` (U+2019 RIGHT SINGLE QUOTATION MARK)

### The `V∅` (U+2205) in Line 9

Line 9 reads `L1  L2  L3  L4  V∅`. The `∅` is **U+2205 EMPTY SET**, signifying incomplete or void value (V-void corruption). This is distinct from:

- `0` (U+0030 DIGIT ZERO) — incorrect
- `O` (U+004F LATIN CAPITAL LETTER O) — incorrect
- `Ø` (U+00D8 LATIN CAPITAL LETTER O WITH STROKE) — incorrect

### C1 Compiler Unicode Validation

The C1 Compiler performs 7 independent Unicode drift checks:

| Check | Result | Description |
|-------|--------|-------------|
| 1 | ✅ PASS | All Greek letters use correct codepoints |
| 2 | ✅ PASS | Mathematical operators verified (⋂ vs ∩) |
| 3 | ✅ PASS | No zero-width characters detected |
| 4 | ✅ PASS | No invisible control characters |
| 5 | ✅ PASS | All ASCII apostrophes (U+0027) |
| 6 | ✅ PASS | Empty set symbol verified (U+2205) |
| 7 | ✅ PASS | Arrow and infinity symbols verified |

**Overall: 7/7 Unicode drift checks passed.**

---

## 6. Running the Cold-Start Interview

The cold-start interview configures the plugin for your entity and produces a filled `CLAUDE.md` practice profile.

### Prerequisites

1. The plugin is installed (see [README.md § Installation](./README.md#installation))
2. You have identified your entity's governance structure
3. You know which edition (Human or AI/OS) your entity operates under

### Procedure

**Step 1:** Run the cold-start interview

```
/5qln-constitutional-legal:cold-start-interview
```

**Step 2:** Answer the interview questions

| Question | Purpose | Example |
|----------|---------|---------|
| **Entity name** | Identifies the governed entity | "AcmeDAO Foundation" |
| **Jurisdiction** | Determines applicable law and forum | "Delaware" |
| **Canonical vs. Custom fork** | Whether to use the canonical Codex or a custom derivative | "Canonical" |
| **Authorized signers** | Lists public keys or identifiers of signatories | "0xABC..., 0xDEF..." |
| **CMO contact** | Chief Membrane Officer — responsible for membrane integrity | "cmo@acmedao.org" |
| **CIO contact** | Chief Information Officer — responsible for information systems | "cio@acmedao.org" |
| **Conductor contact** | Final governance authority — signs Tier-B records | "conductor@acmedao.org" |
| **Governance tier** | A (Sealed Surface), B (Structured Record), or C (Working Register) | "Tier B" |

**Step 3:** Review the filled `CLAUDE.md`

The interview writes the completed practice profile to:

```
~/.claude/plugins/config/claude-for-legal/5qln-constitutional-legal/CLAUDE.md
```

This config **survives plugin updates** — reinstalling or updating the plugin does not overwrite your configuration.

### Example Filled CLAUDE.md

```markdown
# 5QLN Constitutional Practice Profile

## Entity
- **Name:** AcmeDAO Foundation
- **Jurisdiction:** Delaware
- **Type:** Nonprofit Corporation

## Codex
- **Edition:** Canonical (Human Edition)
- **Version:** codex-v1
- **SHA-256:** feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b

## Governance Roles
- **CMO:** cmo@acmedao.org
- **CIO:** cio@acmedao.org
- **Conductor:** conductor@acmedao.org

## Signers
- 0xABC123... (Signer 1)
- 0xDEF456... (Signer 2)

## Governance Tier
- **Current Tier:** B (Structured Record)
- **Target Tier:** A (Sealed Surface)

## Forum
- **Primary:** Delaware Court of Chancery (V.L.6(f))
- **Escalation:** Internal → CMO → CIO → Conductor → Court

## Membrane Protocol
- **Status:** Active (P.L.4)
- **Last Audit:** 2026-01-15
```

### Post-Interview

Once the cold-start interview is complete, all user-invocable skills become fully operational:

- `/5qln-constitutional-legal:constitutional-analysis`
- `/5qln-constitutional-legal:membrane-audit`
- `/5qln-constitutional-legal:corruption-detect`
- `/5qln-constitutional-legal:edition-cross-ref`
- `/5qln-constitutional-legal:cycle-attestation`
- `/5qln-constitutional-legal:dispute-route`

The `codex-verify` gate runs automatically before each invocation — no additional configuration is required.

---

## Reference: C1 Compiler Validation Report

The Codex has passed full validation by the C1 Compiler:

| Check Category | Tests | Passed | Status |
|----------------|-------|--------|--------|
| Syntax | 10 | 10 | ✅ PASS |
| Semantic | 9 | 9 | ✅ PASS |
| Unicode Drift | 7 | 7 | ✅ PASS |

**Overall: 26/26 checks passed.**

### Three-Language Verifier Suite

| Language | Library | Algorithms |
|----------|---------|------------|
| Python | `hashlib` | SHA-256, SHA-512, BLAKE2b-512 |
| Node.js | `crypto`, `blakejs` | SHA-256, SHA-512, BLAKE2b-512 |
| Rust | `ring`, `blake2` | SHA-256, SHA-512, Blake2b512 |

All three implementations produce identical digests for the canonical Codex, confirming cross-platform integrity.

---

*Technical Integration Guide for 5QLN Constitutional Legal Plugin v0.1.0*
*© 2026 5QLN Foundation. Built and maintained by the 5QLN Foundation, not Anthropic.*
