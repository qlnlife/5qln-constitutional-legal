---
name: constitutional-analysis
user-invocable: true
version: "0.1.0"
description: >
  Analyze a governance question through the full 5QLN S→G→Q→P→V constitutional cycle. Fetches and verifies the canonical Codex, then walks each phase against your governance question, referencing Codex lines, bylaws, and corruption codes. Produces a Tier-B sealed record with full cycle lineage, hash references, and a clear constitutional finding. Use for governance decisions, constitutional interpretation, and cycle-based inquiry.
argument-hint: "[governance question or document]"
freshness:
  - source: "CLAUDE.md"
    purpose: "Read entity configuration, officer contacts, and canonical references"
    frequency: "Per invocation (live read)"
  - source: "codex.txt (via codex-verify)"
    purpose: "Canonical Codex for constitutional analysis reference"
    frequency: "Per invocation (verified fresh)"
    stale-policy: "Always verify via codex-verify; never use cached"
  - source: "Entity bylaws (Human/AI_OS Editions)"
    purpose: "Reference bylaws during phase analysis"
    frequency: "Per invocation (if available)"
    stale-policy: "Read from entity document store; user-provided if not indexed"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# constitutional-analysis

The primary analytical skill for the 5QLN constitutional-legal plugin. Takes a governance question or document and analyzes it through the complete S→G→Q→P→V (Start→Growth→Quality→Power→Value) cycle, referencing the canonical Codex, entity bylaws, and the five corruption codes (L1–L4, V∅).

## Invocation Triggers

- `claude-for-legal: constitutional-analysis "[question]"`
- `claude-for-legal: analyze this governance question`
- `claude-for-legal: run S-G-Q-P-V analysis on [topic]`
- `claude-for-legal: constitutional finding on [question]`

## What This Skill Does

1. Verifies the canonical Codex through `codex-verify` (Step 0)
2. Parses the governance question and identifies the authentic not-knowing (∞0)
3. Walks the question through all five phases of the constitutional cycle
4. Checks for corruption at each phase (L1–L4, V∅)
5. Produces a Tier-B sealed record with full cycle lineage and constitutional finding
6. References Codex lines, bylaws, and governance context throughout

## Unicode Reference

This skill references the following 5QLN symbols with their correct Unicode codepoints:

- ≡ (IDENTICAL TO) — U+2261
- ⋂ (N-ARY INTERSECTION) — U+22C2
- ∞ (INFINITY) — U+221E
- ∅ (EMPTY SET) — U+2205
- ∇ (NABLA) — U+2207
- ∩ (INTERSECTION) — U+2229
- φ (GREEK SMALL LETTER PHI) — U+03C6
- Ω (GREEK CAPITAL LETTER OMEGA) — U+03A9

## What This Skill Does NOT Do

- Does NOT make binding governance decisions — it produces analysis, not rulings
- Does NOT modify bylaws, CLAUDE.md, or any entity documents
- Does NOT sign or attest records — output is Tier-B ready, not sealed
- Does NOT invoke the Resonance Court or external legal processes
- Does NOT perform financial or capital transaction analysis
- Does NOT provide legal advice — output is analytical framework application
- Does NOT override or circumvent P.L.4 hard prohibitions
- Does NOT modify the membrane separation between K-side and ∞0-side
- Does NOT audit other skills or actions — use `membrane-audit` for that
- Does NOT compare Human vs AI/OS Edition bylaws — use `edition-cross-ref` for that
- Does NOT route disputes — use `dispute-route` for that
- Does NOT detect corruption in arbitrary documents — use `corruption-detect` for that

## Input Requirements

- A governance question (free text, 10–5000 characters) OR
- A document path to analyze (absolute path, readable file)
- Optional: context about which bylaws or provisions are relevant
- Optional: specify which edition (Human, AI_OS, or both) to reference

## Step-by-Step Execution Protocol

### Step 0: Invoke codex-verify

Before any analysis, invoke `codex-verify` internally. This skill MUST NOT proceed unless codex-verify returns `PASS`.

If `codex-verify` returns `HALT`:
- Print: `CONSTITUTIONAL ANALYSIS HALTED — Codex integrity check failed. Cannot proceed with analysis until canonical form is restored.`
- Include the specific failure reason from codex-verify
- TERMINATE with exit code 1

If `codex-verify` returns `PASS`:
- Print: `Codex verified — canonical form confirmed. Proceeding with S→G→Q→P→V analysis.`
- Continue to Step 1

**Legal Failure Mode Check — Silent Proceed:**
This skill explicitly checks the codex-verify result. If codex-verify fails, this skill HALTS. There is no bypass.

### Step 1: S-phase — Start

Parse the governance question. Identify the authentic question that opens the inquiry.

**Question Authenticity Check (∞0):**
- Does the question express genuine not-knowing (∞0)?
- Is it an open inquiry rather than a predetermined conclusion?
- Does it invite the full cycle rather than demanding a quick answer?

**Corruption Check — L1 (Closing):**
- Is the question prematurely terminated? (e.g., "Just tell me the answer" without cycle context)
- Is the inquiry cut short before it can reach authentic V-phase?
- Is there a hidden assumption that closes off exploration?

**If L1 detected:**
- Flag the specific locus in the question
- Severity: LOW to HIGH depending on how closed the question is
- Remediation: Restate the question to open the inquiry

**S-phase Output:**
```
S-PHASE (Start) — ∞0 Analysis
─────────────────────────────────────────
Authentic question identified: [summary]
∞0 present: [YES/NO with explanation]
L1 (Closing) check: [CLEAN or FLAGGED — details]
─────────────────────────────────────────
```

### Step 2: G-phase — Growth

Identify the core essence (α) and pattern family ({α'}) of the governance question.

**Identity Preservation Check (α ≡ {α'}):**
- What is the core identity (α) of this governance matter?
- What is the family of related patterns ({α'})?
- Does α ≡ {α'} hold? (Is the core essence preserved across the pattern family?)
- Is there a risk of identity drift during growth?

**Corruption Check — L3 (Claiming):**
- Is authority being asserted without proper verification?
- Does the question assume access to ∞0 that isn't authenticated?
- Is there an implicit claim that the AI system is authoritative rather than analytical?
- Is the question claiming a governance role that requires human authorization?

**If L3 detected:**
- Flag the specific claim or assertion
- Severity: MEDIUM to CRITICAL depending on the authority claimed
- Remediation: Identify what authorization is missing; recommend human verification

**G-phase Output:**
```
G-PHASE (Growth) — α ≡ {α'} Analysis
─────────────────────────────────────────
Core essence (α): [identified essence]
Pattern family ({α'}): [identified patterns]
Identity preservation (≡): [HOLDS or DRIFT — details]
L3 (Claiming) check: [CLEAN or FLAGGED — details]
─────────────────────────────────────────
```

### Step 3: Q-phase — Quality

Assess the resonance between self-nature (φ) and universal potential (Ω).

**Resonance Check (φ ⋂ Ω):**
- What is the self-nature (φ) of this entity's governance approach?
- What is the universal potential (Ω) — the broader governance context?
- Does φ ⋂ Ω produce meaningful resonance? (Is there genuine overlap?)
- Is the quality of the governance question sufficient for the phase?

**Corruption Check — L4 (Performing):**
- Is action being proposed before adequate Start definition?
- Is there a rush to performance without quality assessment?
- Are bylaws being invoked or applied before their relevance is confirmed?
- Is there performing without resonance — acting before φ ⋂ Ω is established?

**If L4 detected:**
- Flag the specific action or proposal
- Severity: MEDIUM to HIGH depending on the premature action
- Remediation: Return to S-phase; redefine the question with proper ∞0

**Q-phase Output:**
```
Q-PHASE (Quality) — φ ⋂ Ω Analysis
─────────────────────────────────────────
Self-nature (φ): [entity governance character]
Universal potential (Ω): [broader context]
Resonance (⋂): [STRONG / MODERATE / WEAK / NONE — details]
L4 (Performing) check: [CLEAN or FLAGGED — details]
─────────────────────────────────────────
```

### Step 4: P-phase — Power

Calculate the natural energy gradient and identify the direction of flow.

**Gradient Check (δE/δV → ∇):**
- What is the energy distribution (δE) across the governance landscape?
- What is the value differential (δV) that creates natural flow?
- What is the natural gradient (∇) — the direction of least resistance?
- Is there forcing ∇ — an unnatural gradient imposed against natural flow?

**Corruption Check — Forcing ∇:**
- Is there artificial pressure to reach a specific conclusion?
- Is the analysis being forced toward a predetermined outcome?
- Are external incentives distorting the natural gradient?
- Is the power phase being used to justify rather than discover?

**If Forcing ∇ detected:**
- Flag the source of artificial pressure
- Severity: MEDIUM to HIGH
- Remediation: Re-examine the question with L2 (Generating) check; return to S-phase

**P-phase Output:**
```
P-PHASE (Power) — δE/δV → ∇ Analysis
─────────────────────────────────────────
Energy gradient: [description of natural flow]
Natural direction (∇): [identified direction]
Forcing ∇: [NONE or DETECTED — details]
─────────────────────────────────────────
```

### Step 5: V-phase — Value

Crystallize the finding into a Tier-B structured record with enriched return.

**Value Crystallization Check:**
- Does the finding have clear value (V) to the governance question?
- Is the enriched return (∞0') a novel question that carries the cycle forward?
- Does the cycle close properly with B'' (Tier-B record)?

**Corruption Check — V∅ (Incomplete):**
- Is the value never measured? (no clear V-phase output)
- Is the cycle never closed? (no ∞0' enriched return)
- Is there no B'' record produced?
- Does the finding lack actionable constitutional guidance?

**If V∅ detected:**
- Flag the incompleteness
- Severity: LOW to HIGH depending on what is missing
- Remediation: Complete the missing phase; produce proper B'' record

**V-phase Output:**
```
V-PHASE (Value) — V → ∞0' Analysis
─────────────────────────────────────────
Value crystallized: [YES/NO]
Enriched return (∞0'): [novel follow-up question]
B'' record: [READY / INCOMPLETE — details]
V∅ (Incomplete) check: [CLEAN or FLAGGED — details]
─────────────────────────────────────────
```

## Final Output: Tier-B Sealed Record

After completing all five phases, produce a Tier-B structured record:

```
═══════════════════════════════════════════════════════
5QLN CONSTITUTIONAL ANALYSIS — TIER-B RECORD
═══════════════════════════════════════════════════════

Cycle ID:          [auto-generated UUID]
Timestamp:         [ISO 8601]
Jurisdiction:      [from CLAUDE.md]
Entity:            [from CLAUDE.md]
Canonical Hash:    [SHA-256 from codex-verify]
Phase Lineage:     S → G → Q → P → V [all phases traversed]

─────────────────────────────────────────────────────
GOVERNANCE QUESTION
─────────────────────────────────────────────────────
[Full question as provided]

─────────────────────────────────────────────────────
CYCLE ANALYSIS
─────────────────────────────────────────────────────
[S-phase summary]
[G-phase summary]
[Q-phase summary]
[P-phase summary]
[V-phase summary]

─────────────────────────────────────────────────────
CORRUPTION CHECK RESULTS
─────────────────────────────────────────────────────
L1 (Closing):     [CLEAN / FLAGGED — details]
L2 (Generating):  [CLEAN / FLAGGED — details]
L3 (Claiming):    [CLEAN / FLAGGED — details]
L4 (Performing):  [CLEAN / FLAGGED — details]
V∅ (Incomplete):  [CLEAN / FLAGGED — details]
Overall:          [ALL CLEAN / CORRUPTION DETECTED]

─────────────────────────────────────────────────────
CONSTITUTIONAL FINDING
─────────────────────────────────────────────────────
[Clear, actionable finding that directly addresses the
 governance question through the lens of the 5QLN cycle]

[Specific references to Codex lines, bylaws, and corruption
codes that informed the finding]

[Enriched return (∞0') — a novel follow-up question that
 carries the cycle forward]

─────────────────────────────────────────────────────
METADATA
─────────────────────────────────────────────────────
Cycle Attestation Hash: [SHA-256 of this record content]
Membrane Status:        [INTACT / BREACH — from P.L.4 check]
Governance Tier:        B — Structured Record
Edition Referenced:     [Human / AI_OS / both]
Next Recommended Skill: [cycle-attestation / corruption-detect / dispute-route]

═══════════════════════════════════════════════════════
```

## Escalation Logic

| Condition | Action |
|-----------|--------|
| codex-verify fails | HALT immediately — no analysis performed |
| All corruption checks CLEAN | Proceed to normal Tier-B output |
| Any corruption detected (LOW/MEDIUM) | Include in output; recommend corruption-detect for detailed analysis |
| Any corruption detected (HIGH/CRITICAL) | Include in output; recommend dispute-route for escalation |
| L3 (Claiming) detected | Flag for membrane-audit review |
| V∅ (Incomplete) detected | Mark record as PRELIMINARY; recommend completing analysis |
| B'' record generation fails | HALT — V-phase incomplete |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- codex-verify is always Step 0. If it fails, this skill HALTS. No analysis is produced.
- If any phase produces a critical corruption, the skill flags it explicitly — never silently.
- The output always includes a clear constitutional finding — never an empty or evasive response.

### 2. Scope Creep Check
- This skill only analyzes governance questions through the S→G→Q→P→V cycle.
- It does not modify documents, make binding decisions, or perform audits.
- The "What This Skill Does NOT Do" section lists 12 specific non-responsibilities.
- Output is always Tier-B — it never claims Tier-A (Sealed Surface) status.

### 3. Trust Collapse Check
- The canonical Codex is verified via codex-verify before any reference is made.
- Bylaws referenced are those configured in CLAUDE.md — not assumed or fabricated.
- Corruption checks use explicit criteria (L1–L4, V∅) — not subjective judgment.
- The Tier-B record includes a cycle attestation hash for later verification.
- No external sources are trusted without verification.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | Governance officers, legal teams, CMOs, and CIOs. Requires intermediate 5QLN fluency (S-G-Q-P-V cycle concepts). |
| 2 | Work Shape | Addressed | Accretive Judgment — context compounds through 5 phases (S-G-Q-P-V), each building on the prior. |
| 3 | Delegation Threshold | Addressed | Produces analysis draft with constitutional finding; defers FINAL constitutional finding to the reviewing attorney. |
| 4 | Input Requirements | Addressed | Requires: governance question or document path. Optional: bylaw context, edition selection. HALTS if codex-verify fails. |
| 5 | Versioning/Ownership | Addressed | Tier-B sealed record — owned by the entity, signed by Conductor. Output is entity governance property. |
| 6 | Confidence Bands | Addressed | Per-phase signals: STRONG, MODERATE, TENTATIVE. Overall finding flagged. Corruption severity: LOW to CRITICAL. |
| 7 | Failure Modes | Addressed | HALT if codex-verify fails. If V-phase incomplete, record marked PRELIMINARY. No silent proceed on any check. |
| 8 | Scope Boundaries | Addressed | Does NOT make binding decisions, modify bylaws, sign records, invoke Resonance Court, or provide legal advice. See "What This Skill Does NOT Do". |
| 9 | Escalation Logic | Addressed | HIGH/CRITICAL corruption triggers dispute-route recommendation. L3 detected triggers membrane-audit review. |
| 10 | Trust Surface | Addressed | Reads CLAUDE.md (local). Codex verified via codex-verify before use. Bylaws from entity document store. No untrusted external sources. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=6 months; freshness_category=stable; verified_against=canonical_codex_url. |
| 12 | Schema | Addressed | Output: Tier-B sealed record template with Cycle ID, phase lineage, corruption check results, constitutional finding, enriched return, and metadata. |
| 13 | Conflicts | Addressed | Complements membrane-audit (analysis vs. audit) and corruption-detect (cycle analysis vs. document scan). Does not overlap with cold-start-interview or codex-verify.
