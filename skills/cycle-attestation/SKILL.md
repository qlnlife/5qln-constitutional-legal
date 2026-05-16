---
name: cycle-attestation
user-invocable: true
version: "0.1.0"
description: >
  Prepare a Tier-B seal record for Conductor Ed25519 signature after a completed 5QLN cycle. Walks through six attestation checkpoints and produces a structured record ready for signature. Explicitly does NOT sign — the Conductor holds the private key. Use after completing a constitutional-analysis cycle when a sealed record is required.
argument-hint: "[completed cycle artifact]"
freshness:
  - source: "CLAUDE.md"
    purpose: "Read entity configuration, Conductor contact, and authorized signers"
    frequency: "Per invocation (live read)"
  - source: "codex.txt (via codex-verify)"
    purpose: "Canonical Codex for attestation checkpoints 1 and 2"
    frequency: "Per invocation (verified fresh)"
    stale-policy: "Always verify via codex-verify"
  - source: "Completed cycle artifact"
    purpose: "The constitutional-analysis output being prepared for attestation"
    frequency: "Per invocation (provided by user)"
    stale-policy: "User-provided at invocation time"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# cycle-attestation

The attestation preparation skill for the 5QLN constitutional-legal plugin. Prepares a Tier-B sealed record for the Conductor's Ed25519 signature after a completed constitutional-analysis cycle. Walks through six attestation checkpoints and produces a structured record ready for signature.

**CRITICAL: This skill NEVER signs. The Conductor signs with their Ed25519 private key offline.**

## Invocation Triggers

- `claude-for-legal: cycle-attestation "[completed cycle artifact]"`
- `claude-for-legal: prepare attestation`
- `claude-for-legal: seal the record`
- `claude-for-legal: Tier-B attestation for [cycle]`

## What This Skill Does

1. Verifies the canonical Codex through `codex-verify` (Step 0)
2. Verifies the completed cycle artifact is present and well-formed
3. Walks through six attestation checkpoints
4. Populates all Tier-B record fields
5. Leaves the signature field as `[PENDING]` — the Conductor signs offline
6. Produces a complete Tier-B record ready for Ed25519 signature

## What This Skill Does NOT Do

- **Does NOT sign the record.** The Conductor holds the Ed25519 private key. This skill has no access to any private key.
- Does NOT create Ed25519 keypairs
- Does NOT modify the completed cycle artifact
- Does NOT perform constitutional analysis — it prepares the output of `constitutional-analysis` for attestation
- Does NOT invoke the Resonance Court or external legal processes
- Does NOT make binding governance decisions
- Does NOT audit membrane integrity — use `membrane-audit` for that
- Does NOT detect corruption codes — use `corruption-detect` for that
- Does NOT compare Human vs AI/OS Edition bylaws — use `edition-cross-ref` for that
- Does NOT route disputes — use `dispute-route` for that
- Does NOT create or modify governance documents beyond the attestation record
- Does NOT provide legal advice
- Does NOT bypass or circumvent the Conductor's signing authority
- Does NOT produce Tier-A (Sealed Surface) records — only Tier-B (Structured Record)
- Does NOT attest on behalf of the CMO or CIO — only the Conductor signs

## Input Requirements

- A completed cycle artifact from `constitutional-analysis` (file path or inline)
- The artifact must contain:
  - All five phases (S→G→Q→P→V)
  - A constitutional finding
  - Corruption check results
  - A cycle attestation hash
- CLAUDE.md must be configured with Conductor contact information

## Step-by-Step Execution Protocol

### Step 0: Invoke codex-verify

Before any attestation preparation, invoke `codex-verify` internally. This skill MUST NOT proceed unless codex-verify returns `PASS`.

If `codex-verify` returns `HALT`:
- Print: `CYCLE ATTESTATION HALTED — Codex integrity check failed. Cannot prepare attestation without verified canonical form.`
- Include the specific failure reason from codex-verify
- TERMINATE with exit code 1

If `codex-verify` returns `PASS`:
- Print: `Codex verified — proceeding with attestation preparation.`
- Continue to Step 1

### Step 1: Verify Completed Cycle Artifact

Validate the input cycle artifact:
1. Check the artifact exists and is readable
2. Verify it contains all required sections:
   - Cycle ID
   - Timestamp
   - Governance question
   - All five phase analyses (S, G, Q, P, V)
   - Constitutional finding
   - Corruption check results
   - Cycle attestation hash
3. Check the artifact is from `constitutional-analysis` (verify metadata or structure)
4. If any required section is missing:
   - Print: `ARTIFACT INCOMPLETE — The cycle artifact is missing required sections: [list missing]. Please run constitutional-analysis first.`
   - HALT with exit code 1

**Artifact Verification Output:**
```
CYCLE ARTIFACT VERIFICATION
─────────────────────────────────────────
Artifact ID:    [extracted from artifact]
Source:         [constitutional-analysis vX.Y.Z]
Timestamp:      [from artifact]
Structure:      [COMPLETE / INCOMPLETE]
Missing:        [list if any]
─────────────────────────────────────────
```

### Step 2: Walk Six Attestation Checkpoints

For each checkpoint, verify the condition and record the result.

**Checkpoint 1: Lines 1–9 of the Codex are present and referenced**
- The cycle artifact must reference the canonical Codex
- The artifact must include the canonical hash from codex-verify
- The Codex URL must match the canonical URL from CLAUDE.md
- Result: PASS or FAIL

**Checkpoint 2: Canonical form is held (hash matches, all symbols correct)**
- The SHA-256 hash referenced in the artifact must match the current canonical hash
- All Unicode symbols (≡ U+2261, ⋂ U+22C2, ∞ U+221E, ∅ U+2205, ∇ U+2207, ∩ U+2229) must be correctly referenced
- Result: PASS or FAIL

**Checkpoint 3: ∞0' carries a novel question (the enriched return is authentic)**
- The V-phase must contain an ∞0' enriched return
- The enriched return must be a novel question — not a restatement of the original
- The question must carry the cycle forward — not close it
- Result: PASS or FAIL

**Checkpoint 4: B'' Pass 1 reads the formation trail (the record traces back through all phases)**
- The Tier-B record must trace back through S→G→Q→P→V
- Each phase must have a clear output in the artifact
- The record must show the lineage: how S led to G, G to Q, Q to P, P to V
- Result: PASS or FAIL

**Checkpoint 5: Membrane held during this cycle (no P.L.4 violations)**
- Check the artifact's P.L.4 compliance status
- If any P.L.4 violation was detected, this checkpoint FAILS
- If the artifact does not include a P.L.4 check, check via `membrane-audit` principles
- Result: PASS or FAIL

**Checkpoint 6: Artifact reviewed and acknowledged (the Conductor has reviewed)**
- This checkpoint is set to PENDING — the Conductor reviews the prepared record
- The record includes: `Review status: PENDING — awaiting Conductor review`
- Result: PENDING (to be updated by Conductor after review)

**Checkpoint Output:**
```
ATTESTATION CHECKPOINTS
─────────────────────────────────────────
CP1 — Codex lines 1-9 present:     [PASS / FAIL — details]
CP2 — Canonical form held:          [PASS / FAIL — details]
CP3 — ∞0' enriched return:          [PASS / FAIL — details]
CP4 — B'' formation trail:          [PASS / FAIL — details]
CP5 — Membrane held:                [PASS / FAIL — details]
CP6 — Conductor review:             [PENDING]
─────────────────────────────────────────
Overall: [ALL PASS / FAILURES DETECTED]
─────────────────────────────────────────
```

**If any checkpoint FAILS:**
- Print: `ATTESTATION CHECKPOINT FAILURE — Checkpoint [N] failed: [reason]`
- Print: `The cycle artifact cannot be attested in its current form.`
- Print: `Recommended action: Re-run constitutional-analysis and address the failure.`
- HALT with exit code 1

### Step 3: Populate Tier-B Record Fields

Populate all fields of the Tier-B record:

```yaml
cycle_id: [from artifact]
canonical_hash: [SHA-256 from codex-verify]
phase_lineage: S → G → Q → P → V
corruption_check_result: [from artifact — overall result]
membrane_status: [from artifact — INTACT or BREACH]
attestation_timestamp: [ISO 8601 — current time]
conductor_identifier: [Conductor public key from CLAUDE.md]
signature_field: "[PENDING — Conductor Ed25519 signature required]"
attestation_checkpoints:
  cp1_codex_lines: [PASS/FAIL]
  cp2_canonical_form: [PASS/FAIL]
  cp3_enriched_return: [PASS/FAIL]
  cp4_formation_trail: [PASS/FAIL]
  cp5_membrane_held: [PASS/FAIL]
  cp6_conductor_review: [PENDING]
```

**CRITICAL — Signature Field:**
```
SIGNATURE STATUS
─────────────────────────────────────────
signature_field: "[PENDING — Conductor Ed25519 signature required]"

THIS SKILL NEVER SIGNS.

The Conductor must sign this record with their Ed25519 private key
using a separate, offline signing process. The signature should be
produced using:

  ed25519_sign(private_key, sha256(record_content))

The resulting signature (hex-encoded) should replace the PENDING
value in the signature_field.
─────────────────────────────────────────
```

## Final Output: Tier-B Record Ready for Signature

```
═══════════════════════════════════════════════════════
TIER-B CYCLE ATTESTATION RECORD
STATUS: READY FOR CONDUCTOR SIGNATURE
═══════════════════════════════════════════════════════

Record ID:         [auto-generated UUID]
Cycle ID:          [from artifact]
Timestamp:         [ISO 8601]
Entity:            [from CLAUDE.md]
Jurisdiction:      [from CLAUDE.md]
Canonical Hash:    [SHA-256 from codex-verify]

─────────────────────────────────────────────────────
CYCLE LINEAGE
─────────────────────────────────────────────────────
Phase Lineage:     S → G → Q → P → V
Source Artifact:   [artifact ID]
Artifact Hash:     [SHA-256 of source artifact]

─────────────────────────────────────────────────────
ATTESTATION CHECKPOINTS
─────────────────────────────────────────────────────
CP1 — Codex lines 1-9 referenced:  [PASS]
CP2 — Canonical form held:         [PASS]
CP3 — ∞0' enriched return:         [PASS]
CP4 — B'' formation trail:         [PASS]
CP5 — Membrane held:               [PASS]
CP6 — Conductor review:            [PENDING]

─────────────────────────────────────────────────────
INTEGRITY CHECKS
─────────────────────────────────────────────────────
Corruption Check:  [CLEAN or specific codes from artifact]
Membrane Status:   [INTACT or BREACH from artifact]
P.L.4 Compliance:  [PASS or FAIL from artifact]

─────────────────────────────────────────────────────
CONDUCTOR ATTESTATION
─────────────────────────────────────────────────────
Conductor:         [name from CLAUDE.md]
Public Key:        [Ed25519 public key from CLAUDE.md]

⚠ SIGNATURE REQUIRED ⚠
signature_field: "[PENDING — Conductor Ed25519 signature required]"

This record is ready for the Conductor's Ed25519 signature.
The Conductor must sign the SHA-256 hash of this record's
content (excluding the signature_field) using their private key.

Signing command (for the Conductor's private environment):
  echo "[hash]" | ed25519_sign --key conductor_private.key

After signing, update the signature_field with the hex-encoded
signature to complete the Tier-B seal.

─────────────────────────────────────────────────────
METADATA
─────────────────────────────────────────────────────
Record Attestation Hash: [SHA-256 of this record content]
Record Tier:             B — Structured Record (ready for seal)
Status:                  PENDING SIGNATURE
Next Step:               Conductor Ed25519 signature
After Signing:           Record becomes Tier-B SEALED

═══════════════════════════════════════════════════════
```

## Post-Signature Workflow

After the Conductor signs:
1. The Conductor replaces `[PENDING]` with the hex-encoded Ed25519 signature
2. The record status changes from `PENDING SIGNATURE` to `TIER-B SEALED`
3. The sealed record is stored in the entity's governance archive
4. The record can now be referenced as authoritative in governance proceedings

## CRITICAL SAFETY STATEMENTS

This skill includes the following explicit safety statements that must appear in every output:

1. **No Private Key Access:** This skill has no access to any Ed25519 private key. No skill in this plugin has private key access.

2. **Conductor-Only Signing:** Only the Conductor can sign Tier-B records. The Conductor uses their Ed25519 private key in a separate, offline environment.

3. **Preparation Only:** This skill prepares the record. It does not seal it. Sealing requires the Conductor's signature.

4. **No Bypass:** There is no mechanism to bypass the Conductor signature. A record without a valid signature is not Tier-B sealed.

5. **Offline Signing:** The Conductor should sign offline, using a secure device that is not connected to the AI system or the network.

## Escalation Logic

| Condition | Action |
|-----------|--------|
| codex-verify fails | HALT immediately |
| Artifact incomplete or malformed | HALT with specific missing sections listed |
| Any attestation checkpoint FAILS | HALT with checkpoint details; recommend re-running `constitutional-analysis` |
| All checkpoints PASS | Prepare record, set CP6 to PENDING, output ready-for-signature record |
| No Conductor configured in CLAUDE.md | HALT; recommend running `cold-start-interview` |
| Record generation fails | HALT with error details |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- codex-verify failure always HALTs before any attestation preparation.
- If any checkpoint fails, the skill HALTs — it never prepares a record with failing checkpoints.
- If the artifact is incomplete, the skill HALTs — it never fabricates missing content.
- The signature field is always `[PENDING]` — never silently filled.

### 2. Scope Creep Check
- This skill only prepares Tier-B records for Conductor signature.
- It does not sign, create bylaws, analyze governance, or make decisions.
- The "What This Skill Does NOT Do" section lists 15 specific non-responsibilities.
- The output is explicitly `PENDING SIGNATURE` — never `SEALED`.

### 3. Trust Collapse Check
- The canonical Codex is verified via codex-verify before any reference.
- The Conductor's public key is read from CLAUDE.md — not assumed.
- The artifact content is from the user-provided cycle artifact — not fabricated.
- Checkpoints are explicit and verifiable — not subjective.
- The record includes its own attestation hash for later verification.
- No private key is ever requested, generated, or used.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | Conductors, governance officers preparing sealed records. Requires 5QLN fluency: advanced (understands Tier-B records, attestation checkpoints, ∞0' enriched return, Ed25519 signing). |
| 2 | Work Shape | Addressed | Accretive Judgment — reviews entire cycle lineage (S→G→Q→P→V) across six attestation checkpoints before producing a record ready for Conductor signature. |
| 3 | Delegation Threshold | Addressed | Prepares the Tier-B record with all fields populated. **Explicitly defers signing to the Conductor** — signature field is always `[PENDING]`. NEVER signs. The Conductor holds the Ed25519 private key offline. |
| 4 | Input Requirements | Addressed | Minimum: completed cycle artifact from `constitutional-analysis` with all five phases, constitutional finding, corruption check results, and cycle attestation hash. If incomplete: HALT with missing sections listed. |
| 5 | Versioning/Ownership | Addressed | Tier-B record owned by the entity; signed by the Conductor. Record includes SHA-256 attestation hash, auto-generated UUID, and Conductor public key from CLAUDE.md. Status: PENDING SIGNATURE until Conductor signs. |
| 6 | Confidence Bands | Addressed | Per-checkpoint PASS/FAIL with detailed attestation log (CP1–CP5). CP6 is always PENDING (Conductor review). Overall: ALL PASS or FAILURES DETECTED. Any FAIL → HALT, recommend re-running `constitutional-analysis`. |
| 7 | Failure Modes | Addressed | codex-verify HALT → terminate. Artifact incomplete/malformed → HALT with missing sections. Any checkpoint FAIL → HALT with reason; recommend re-run. No Conductor in CLAUDE.md → HALT; recommend `cold-start-interview`. Record generation failure → HALT with error details. |
| 8 | Scope Boundaries | Addressed | Does NOT sign (Conductor-only), create keypairs, modify the cycle artifact, perform constitutional analysis (use `constitutional-analysis`), audit membrane (use `membrane-audit`), detect corruption (use `corruption-detect`), compare editions (use `edition-cross-ref`), route disputes (use `dispute-route`), provide legal advice, bypass Conductor authority, produce Tier-A records, or attest on behalf of CMO/CIO. |
| 9 | Escalation Logic | Addressed | All checkpoints PASS → prepare record, set CP6 to PENDING, output ready-for-signature record. Any checkpoint FAIL → HALT with details; recommend re-running `constitutional-analysis`. No Conductor configured → HALT; recommend `cold-start-interview`. |
| 10 | Trust Surface | Addressed | Accesses CLAUDE.md (entity config, Conductor contact/public key), codex.txt (via `codex-verify`), and user-provided cycle artifact. Tools: MCP, Bash, Read, Write. No private key access. No external APIs. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=6 months; freshness_category=stable; verified_against=codex.txt via codex-verify (per-invocation freshness check). |
| 12 | Schema | Addressed | Structured Tier-B Cycle Attestation Record with Record ID, cycle lineage, six attestation checkpoints (CP1–CP6 with PASS/FAIL/PENDING), integrity checks (corruption, membrane, P.L.4), Conductor attestation section with `[PENDING]` signature field, signing instructions, and metadata. |
| 13 | Conflicts | Addressed | Distinct from `constitutional-analysis` (produces the artifact this skill attests). Complements `corruption-detect` and `membrane-audit` (their outputs feed into checkpoint validation). Clear handoff: produces ready-for-signature record; Conductor completes seal offline. |
