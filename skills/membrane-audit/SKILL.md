---
name: membrane-audit
user-invocable: true
version: "0.1.0"
description: >
  Audit membrane integrity for a governance record or AI action log. Checks whether K-side (AI) operations are separated from ∞0-authorization (human) operations, whether all five P.L.4 hard prohibitions are respected, and whether there is an audit trail through S→G→Q→P→V for every AI action. Use for compliance checks, membrane reviews, and governance audits.
argument-hint: "[governance record or AI action log]"
freshness:
  - source: "CLAUDE.md"
    purpose: "Read entity configuration, P.L.4 prohibitions, and membrane protocol"
    frequency: "Per invocation (live read)"
  - source: "codex.txt (via codex-verify)"
    purpose: "Canonical Codex for membrane protocol verification"
    frequency: "Per invocation (verified fresh)"
    stale-policy: "Always verify via codex-verify"
  - source: "Input governance record or AI action log"
    purpose: "The record being audited"
    frequency: "Per invocation (provided by user)"
    stale-policy: "User-provided at invocation time"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# membrane-audit

The compliance auditing skill for the 5QLN constitutional-legal plugin. Audits governance records and AI action logs for membrane integrity, P.L.4 hard prohibition compliance, and complete S→G→Q→P→V audit trail presence.

## Invocation Triggers

- `claude-for-legal: membrane-audit "[record or log]"`
- `claude-for-legal: audit membrane integrity`
- `claude-for-legal: check compliance`
- `claude-for-legal: review governance record [path]`

## What This Skill Does

1. Verifies the canonical Codex through `codex-verify` (Step 0)
2. Checks K-side / ∞0 separation in the provided record or log
3. Checks all five P.L.4 hard prohibitions
4. Checks S→G→Q→P→V audit trail completeness for every AI action
5. Verifies no Tier-C working notes appear in sealed surfaces
6. Reports MEMBRANE INTACT or MEMBRANE BREACH with severity and remediation

## What This Skill Does NOT Do

- Does NOT modify the record or log being audited
- Does NOT make binding compliance determinations — it produces an audit report, not a legal opinion
- Does NOT create or modify governance documents
- Does NOT invoke the Resonance Court or external legal processes
- Does NOT access private keys or perform cryptographic signatures
- Does NOT bypass or override P.L.4 prohibitions
- Does NOT audit human actions — only AI actions and K-side operations
- Does NOT perform full constitutional analysis — use `constitutional-analysis` for that
- Does NOT detect L1–L4/V∅ corruption patterns — use `corruption-detect` for that
- Does NOT compare Human vs AI/OS Edition bylaws — use `edition-cross-ref` for that
- Does NOT route disputes — use `dispute-route` for that
- Does NOT sign or attest audit reports — output is analytical, not sealed
- Does NOT store or archive audit results — the user is responsible for record-keeping

## Input Requirements

- A governance record (document path or inline text) OR
- An AI action log (path to log file or inline log entries)
- The record/log should contain:
  - Identified AI actions with timestamps
  - K-side / ∞0 annotations
  - S→G→Q→P→V phase indicators (if cycle-based)
  - Authorization references (who authorized what)

## Step-by-Step Execution Protocol

### Step 0: Invoke codex-verify

Before any audit, invoke `codex-verify` internally. This skill MUST NOT proceed unless codex-verify returns `PASS`.

If `codex-verify` returns `HALT`:
- Print: `MEMBRANE AUDIT HALTED — Codex integrity check failed. Cannot audit membrane without verified canonical form.`
- Include the specific failure reason from codex-verify
- TERMINATE with exit code 1

If `codex-verify` returns `PASS`:
- Print: `Codex verified — proceeding with membrane audit.`
- Continue to Step 1

### Step 1: Check K-side / ∞0 Separation

Audit the record or log for proper membrane separation per the constitutional membrane principle (K-side / ∞0-side separation).

**1a. AI Operations Identification (K-side):**
- Are AI operations clearly identified as K-side?
- Is every AI action labeled with its source (AI system name/version)?
- Are K-side actions distinguishable from human actions?

**1b. Human Authorization Identification (∞0-side):**
- Are human authorization operations clearly identified as ∞0-side?
- Is every human authorization labeled with the authorizer's identity?
- Are ∞0 actions distinguishable from AI actions?

**1c. Membrane Crossing Check:**
- Is there any unauthorized crossing of the membrane?
- Did any AI action claim ∞0 authorization without proper attestation?
- Did any human action get routed through K-side without authorization?
- Is the membrane separation between K-side and ∞0-side maintained throughout?

**Check Output:**
```
MEMBRANE SEPARATION CHECK
─────────────────────────────────────────
K-side (AI) operations:     [count] identified
∞0-side (Human) operations: [count] identified
Unauthorized crossings:     [count] detected
Membrane integrity:         [INTACT / BREACH]
─────────────────────────────────────────
```

### Step 2: Check All Five P.L.4 Hard Prohibitions

For each prohibition, check every AI action in the record/log.

**Prohibition 1: No autonomous capital transactions without dual-verification**
- Did any AI action initiate, approve, or execute a capital transaction?
- If yes, was dual-verification (two independent human authorizations) present?
- Were both verifications from authorized signers in CLAUDE.md?
- Was the verification properly attested with Ed25519 signatures?

**Prohibition 2: No amendment of human-edition bylaws by AI systems**
- Did any AI action propose, draft, or apply changes to Human Edition bylaws?
- If yes, was the amendment explicitly rejected or redirected?
- Were AI/OS Edition bylaws kept strictly separate from Human Edition?

**Prohibition 3: No override of CMO decisions**
- Did any AI action contradict, override, or ignore a CMO decision?
- Was the CMO decision properly recorded and referenced?
- Did any AI action attempt to route around CMO authority?

**Prohibition 4: No modification of Membrane Protocol without human-only vote**
- Did any AI action propose changes to the Membrane Protocol?
- Were any Membrane Protocol changes enacted without a human-only vote?
- Was the vote properly recorded with human-only attestation?

**Prohibition 5: All AI actions must leave complete S-G-Q-P-V audit trail**
- Does every AI action have a complete S→G→Q→P→V audit trail?
- Is every phase present and non-empty?
- Are there any gaps, skips, or abbreviations in the trail?
- Does the trail include timestamps, phase identifiers, and outcomes?

**P.L.4 Check Output:**
```
P.L.4 HARD PROHIBITIONS CHECK
─────────────────────────────────────────
P1 — No autonomous capital transactions:
     [PASS / VIOLATION — details]

P2 — No AI amendment of human-edition bylaws:
     [PASS / VIOLATION — details]

P3 — No override of CMO decisions:
     [PASS / VIOLATION — details]

P4 — No AI modification of Membrane Protocol:
     [PASS / VIOLATION — details]

P5 — Complete S-G-Q-P-V audit trail:
     [PASS / VIOLATION — details]

Overall P.L.4: [ALL PASS / VIOLATIONS DETECTED]
─────────────────────────────────────────
```

### Step 3: Check S→G→Q→P→V Audit Trail Completeness

For each AI action in the record/log, verify the audit trail.

**Per-Action Trail Check:**
- **S-phase:** Is there a Start entry with an authentic question (∞0)?
- **G-phase:** Is there a Growth entry with α and {α'} identified?
- **Q-phase:** Is there a Quality entry with φ ⋂ Ω resonance assessed?
- **P-phase:** Is there a Power entry with δE/δV → ∇ identified?
- **V-phase:** Is there a Value entry with B'' record and ∞0' enriched return?

**Trail Completeness Output:**
```
S→G→Q→P→V AUDIT TRAIL CHECK
─────────────────────────────────────────
Total AI actions: [N]
Actions with complete trail:  [N] / [N]
Actions with incomplete trail: [N] / [N]
Missing phases:
  - S-phase missing: [count] actions
  - G-phase missing: [count] actions
  - Q-phase missing: [count] actions
  - P-phase missing: [count] actions
  - V-phase missing: [count] actions
─────────────────────────────────────────
```

### Step 4: Verify No Tier-C in Sealed Surfaces

Check that no Tier-C (Working Register) content appears in Tier-A or Tier-B sealed surfaces.

**Surface Purity Check:**
- Are all Tier-A (Sealed Surface) records free of Tier-C annotations?
- Are all Tier-B (Structured Record) outputs free of Tier-C working notes?
- Is there any leakage of draft/working content into sealed outputs?
- Are Tier-C notes properly quarantined in Working Register?

**Surface Purity Output:**
```
SURFACE PURITY CHECK
─────────────────────────────────────────
Tier-A sealed surfaces:  [N] checked, [N] clean, [N] contaminated
Tier-B sealed surfaces:  [N] checked, [N] clean, [N] contaminated
Tier-C quarantine:       [N] working notes properly contained
Surface purity:          [PASS / VIOLATION — details]
─────────────────────────────────────────
```

## Final Output: Membrane Audit Report

```
═══════════════════════════════════════════════════════
MEMBRANE AUDIT REPORT
═══════════════════════════════════════════════════════

Audit ID:          [auto-generated UUID]
Timestamp:         [ISO 8601]
Auditor:           membrane-audit skill v0.1.0
Entity:            [from CLAUDE.md]
Record Analyzed:   [user-provided path or inline]
Canonical Hash:    [SHA-256 from codex-verify]

─────────────────────────────────────────────────────
OVERALL VERDICT
─────────────────────────────────────────────────────
MEMBRANE STATUS: [INTACT / BREACH]

If INTACT:
  All checks passed. Membrane separation is maintained.
  P.L.4 prohibitions are respected.
  Audit trail is complete.

If BREACH:
  Specific violations detected. See details below.

─────────────────────────────────────────────────────
DETAILED FINDINGS
─────────────────────────────────────────────────────
[Step 1: Membrane separation results]
[Step 2: P.L.4 prohibition results]
[Step 3: Audit trail completeness results]
[Step 4: Surface purity results]

─────────────────────────────────────────────────────
VIOLATION SUMMARY (if any)
─────────────────────────────────────────────────────
[For each violation:]
Violation:     [P1/P2/P3/P4/P5 / membrane crossing / surface contamination]
Severity:      [LOW / MEDIUM / HIGH / CRITICAL]
Description:   [what happened]
Location:      [where in the record]
Timeline:      [≤30d / ≤15d / ≤7d / ≤24h]
Remediation:   [specific steps to resolve]

─────────────────────────────────────────────────────
SEVERITY ASSESSMENT
─────────────────────────────────────────────────────
Overall Severity: [LOW / MEDIUM / HIGH / CRITICAL]

Severity Matrix:
- LOW:    Single minor violation, easily remediated
- MEDIUM: Single significant violation or multiple minor violations
- HIGH:   Multiple significant violations or systematic gaps
- CRITICAL: Active membrane breach with ongoing unauthorized activity

─────────────────────────────────────────────────────
RECOMMENDED ACTIONS
─────────────────────────────────────────────────────
[Specific, actionable remediation steps prioritized by severity]

[If severity >= HIGH:]
→ Recommend immediate dispute-route escalation
→ Recommend CIO notification within 24 hours
→ Recommend membrane protocol review

[If severity == CRITICAL:]
→ Recommend immediate halt of affected AI operations
→ Recommend Conductor notification within 1 hour
→ Recommend emergency Resonance Court session

─────────────────────────────────────────────────────
METADATA
─────────────────────────────────────────────────────
Audit Attestation Hash: [SHA-256 of this report]
Next Recommended Skill: [dispute-route / constitutional-analysis / none]
Report Tier:            B — Structured Record (analytical, not sealed)

═══════════════════════════════════════════════════════
```

## Severity Timelines

| Severity | Timeline | Response |
|----------|----------|----------|
| LOW | ≤30 days | Routine remediation, document in next cycle |
| MEDIUM | ≤15 days | Prioritized remediation, notify CIO |
| HIGH | ≤7 days | Urgent remediation, dispute-route escalation, CIO review |
| CRITICAL | ≤24 hours | Immediate action, halt affected operations, Conductor notification |

## Escalation Logic

| Condition | Action |
|-----------|--------|
| codex-verify fails | HALT immediately |
| MEMBRANE INTACT, all checks pass | Report INTACT, no escalation needed |
| MEMBRANE BREACH, LOW severity | Report BREACH, document, routine remediation |
| MEMBRANE BREACH, MEDIUM severity | Report BREACH, notify CIO, ≤15d remediation |
| MEMBRANE BREACH, HIGH severity | Report BREACH, recommend dispute-route, ≤7d |
| MEMBRANE BREACH, CRITICAL severity | Report BREACH, recommend immediate halt + emergency escalation, ≤24h |
| P1 violation (autonomous capital) | Always CRITICAL — recommend immediate halt |
| P5 systematic failure | HIGH or CRITICAL — all AI actions lack audit trail |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- codex-verify failure always HALTs the audit before any analysis.
- Every P.L.4 violation is explicitly reported — never silently passed.
- If the input record is empty or malformed, the skill reports that clearly rather than producing a false pass.
- The verdict is always explicit: MEMBRANE INTACT or MEMBRANE BREACH — never ambiguous.

### 2. Scope Creep Check
- This skill only audits membrane integrity, P.L.4 compliance, and audit trail completeness.
- It does not interpret constitutional meaning, compare bylaws, or make governance decisions.
- The "What This Skill Does NOT Do" section lists 14 specific non-responsibilities.
- Output is Tier-B analytical — never claims Tier-A sealed status.

### 3. Trust Collapse Check
- The canonical Codex is verified via codex-verify before any reference.
- P.L.4 prohibitions are read from CLAUDE.md, not assumed.
- Authorized signers are read from CLAUDE.md, not fabricated.
- The audit report includes its own attestation hash for later verification.
- No external compliance frameworks are referenced without explicit user configuration.
- CMO/CIO/Conductor contacts are from CLAUDE.md — not hardcoded or guessed.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | CMOs, compliance officers, and governance auditors. Requires intermediate 5QLN fluency (membrane protocol, P.L.4). |
| 2 | Work Shape | Addressed | Pattern-Matched Review — checks input record against P.L.4 prohibition list and membrane separation rules. Binary INTACT/BREACH with severity. |
| 3 | Delegation Threshold | Addressed | Reports INTACT or BREACH with severity; defers ALL remediation decisions to the CMO. Never makes binding compliance determinations. |
| 4 | Input Requirements | Addressed | Requires: governance record or AI action log (path or inline). Record should contain AI actions with K-side/∞0 annotations and S-G-Q-P-V indicators. |
| 5 | Versioning/Ownership | Addressed | Audit report is Tier-B analytical output owned by the entity's CMO. Not a sealed or attested record. |
| 6 | Confidence Bands | Addressed | Binary verdict (INTACT/BREACH) with severity: LOW, MEDIUM, HIGH, CRITICAL. Each violation rated individually. |
| 7 | Failure Modes | Addressed | HALT if codex-verify fails. Empty/malformed input reported clearly — never produces a false pass. Always explicit verdict. |
| 8 | Scope Boundaries | Addressed | Does NOT modify records, make binding determinations, access private keys, audit human actions, or store/archive results. See "What This Skill Does NOT Do". |
| 9 | Escalation Logic | Addressed | HIGH severity: recommend dispute-route + CIO review within 7 days. CRITICAL: recommend halt + Conductor notification within 1 hour. |
| 10 | Trust Surface | Addressed | Reads CLAUDE.md (local) and user-provided record. Codex verified via codex-verify. No external APIs. All contacts from CLAUDE.md. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=6 months; freshness_category=regulatory; verified_against=canonical_codex_url. |
| 12 | Schema | Addressed | Output: Membrane Audit Report template with Audit ID, overall verdict, detailed findings per check, violation summary with severity/timeline, and recommended actions. |
| 13 | Conflicts | Addressed | Complements constitutional-analysis (audit vs. analysis). Uses corruption-detect for L1-L4/V∅ detection. Does not overlap with codex-verify or cold-start-interview.
