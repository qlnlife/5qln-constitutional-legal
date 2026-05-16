---
name: corruption-detect
user-invocable: true
version: "0.1.0"
description: >
  Run D1 corruption analysis on a governance record, resolution, or document. Scans for L1 (Closing), L2 (Generating), L3 (Claiming), L4 (Performing), and V∅ (Incomplete) patterns. For each detected code, identifies the specific locus, severity, and remediation path. Use for quality assurance, cycle review, and governance document validation.
argument-hint: "[governance record, resolution, or document]"
freshness:
  - source: "CLAUDE.md"
    purpose: "Read entity configuration and authorized signers"
    frequency: "Per invocation (live read)"
  - source: "codex.txt (via codex-verify)"
    purpose: "Canonical Codex for corruption pattern definitions"
    frequency: "Per invocation (verified fresh)"
    stale-policy: "Always verify via codex-verify"
  - source: "Input governance record or document"
    purpose: "The document being scanned for corruption"
    frequency: "Per invocation (provided by user)"
    stale-policy: "User-provided at invocation time"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# corruption-detect

The corruption detection skill for the 5QLN constitutional-legal plugin. Scans governance records, resolutions, and documents for the five D1 corruption codes: L1 (Closing), L2 (Generating), L3 (Claiming), L4 (Performing), and V∅ (Incomplete).

## Invocation Triggers

- `claude-for-legal: corruption-detect "[record or document]"`
- `claude-for-legal: scan for corruption`
- `claude-for-legal: D1 analysis`
- `claude-for-legal: check for L1 L2 L3 L4 V∅`
- `claude-for-legal: validate governance document [path]`

## What This Skill Does

1. Verifies the canonical Codex through `codex-verify` (Step 0)
2. Scans the provided document for all five corruption patterns
3. For each detected code, identifies the specific locus, severity, and remediation
4. Assigns severity levels per the severity matrix
5. Provides recommended response timelines per severity
6. Produces a structured corruption report

## Unicode Reference

This skill references the following 5QLN symbols with their correct Unicode codepoints:

- ∅ (EMPTY SET) — U+2205 (used in V∅ corruption code)
- ∞ (INFINITY) — U+221E (used in ∞0 and ∞0' notation)

## What This Skill Does NOT Do

- Does NOT modify the document being scanned
- Does NOT auto-remediate detected corruption — it reports only
- Does NOT make binding governance decisions based on its findings
- Does NOT invoke escalation pathways — use `dispute-route` for that
- Does NOT audit membrane integrity or P.L.4 prohibitions — use `membrane-audit` for that
- Does NOT perform full constitutional analysis — use `constitutional-analysis` for that
- Does NOT compare Human vs AI/OS Edition bylaws — use `edition-cross-ref` for that
- Does NOT sign or attest reports — output is analytical, not sealed
- Does NOT access private keys or perform cryptographic operations
- Does NOT scan for malware, code vulnerabilities, or non-governance corruption
- Does NOT provide legal advice — output is pattern detection, not legal opinion
- Does NOT create or modify governance documents

## Input Requirements

- A governance record, resolution, or document (file path or inline text)
- Minimum viable content: at least one identifiable cycle phase or governance action
- Documents with explicit phase markers (S, G, Q, P, V) yield more precise detection
- Optional: context about expected cycle structure or governance framework

## Step-by-Step Execution Protocol

### Step 0: Invoke codex-verify

Before any scanning, invoke `codex-verify` internally. This skill MUST NOT proceed unless codex-verify returns `PASS`.

If `codex-verify` returns `HALT`:
- Print: `CORRUPTION DETECT HALTED — Codex integrity check failed. Cannot scan for corruption without verified canonical form.`
- Include the specific failure reason from codex-verify
- TERMINATE with exit code 1

If `codex-verify` returns `PASS`:
- Print: `Codex verified — proceeding with D1 corruption scan.`
- Continue to Step 1

### Step 1: Scan for L1 (Closing)

**Definition:** L1 (Closing) — premature termination of the cycle, the question cut short, a decision made before the V-phase, the inquiry closed before it could open.

**Detection Patterns:**
- Governance question that demands an answer without completing S→G→Q→P→V
- Decision recorded without V-phase value crystallization
- Cycle truncated at any phase before V
- Language indicating closure: "final decision", "concluded", "resolved" without ∞0' enriched return
- ∞0 (authentic not-knowing) suppressed or dismissed

**Scan Actions:**
1. Read through the document and identify all S-phase entries
2. For each S-phase, trace forward through G, Q, P, V
3. If any phase is missing or marked as "skipped", flag as L1
4. Check for language patterns that indicate premature closure
5. Verify whether ∞0 is present and authentic, or closed off

**L1 Output:**
```
L1 (CLOSING) SCAN
─────────────────────────────────────────
Status: [CLEAN / DETECTED]

[If DETECTED:]
Locus:        [line number, section, or phase]
Description:  [what was prematurely closed]
Severity:     [LOW / MEDIUM / HIGH / CRITICAL]
Evidence:     [relevant text excerpt]

Remediation:  [specific steps to reopen the cycle]
Timeline:     [≤30d / ≤15d / ≤7d / ≤24h]
─────────────────────────────────────────
```

### Step 2: Scan for L2 (Generating)

**Definition:** L2 (Generating) — unbounded expansion without quality checks, output produced without Q-phase resonance, growth without quality, expansion without intersection (φ ⋂ Ω).

**Detection Patterns:**
- Document grows in scope without Q-phase quality assessment
- Multiple new topics introduced without φ ⋂ Ω resonance check
- AI output that expands beyond the authentic question
- Growth phase (G) that generates {α'} without quality verification
- Endless loop of generation without crystallization

**Scan Actions:**
1. Identify the G-phase entries in the document
2. Check if each G-phase is followed by a Q-phase
3. Verify φ ⋂ Ω is assessed before any output is produced
4. Check for scope expansion beyond the original ∞0
5. Look for generative language without quality anchors

**L2 Output:**
```
L2 (GENERATING) SCAN
─────────────────────────────────────────
Status: [CLEAN / DETECTED]

[If DETECTED:]
Locus:        [line number, section, or phase]
Description:  [what was generated without quality]
Severity:     [LOW / MEDIUM / HIGH / CRITICAL]
Evidence:     [relevant text excerpt]

Remediation:  [apply Q-phase resonance check; bound the scope]
Timeline:     [≤30d / ≤15d / ≤7d / ≤24h]
─────────────────────────────────────────
```

### Step 3: Scan for L3 (Claiming)

**Definition:** L3 (Claiming) — authority asserted without verification, claiming access to ∞0, AI presenting itself as authoritative, authority claimed without authorization.

**Detection Patterns:**
- AI asserts authority over human governance decisions
- System claims to represent or speak for ∞0
- Unauthorized membrane crossing: K-side claims ∞0 authority
- Assertions presented as facts without quality verification
- Claims to modify, override, or interpret bylaws without proper authorization

**Scan Actions:**
1. Identify all statements of authority in the document
2. Check whether each claim of authority is backed by:
   - Ed25519 attestation from an authorized signer
   - Human authorization documented in the record
   - Proper CMO approval for the action
3. Flag any K-side (AI) claim that lacks ∞0 authorization
4. Check for AI presenting conclusions as binding rulings

**L3 Output:**
```
L3 (CLAIMING) SCAN
─────────────────────────────────────────
Status: [CLEAN / DETECTED]

[If DETECTED:]
Locus:        [line number, section, or phase]
Description:  [what authority was improperly claimed]
Severity:     [LOW / MEDIUM / HIGH / CRITICAL]
Evidence:     [relevant text excerpt]
Missing auth: [what authorization was absent]

Remediation:  [remove claim; seek proper authorization; document attestation]
Timeline:     [≤30d / ≤15d / ≤7d / ≤24h]
─────────────────────────────────────────
```

### Step 4: Scan for L4 (Performing)

**Definition:** L4 (Performing) — action without adequate Start definition, acting before S-phase question is authentic, performance without the cycle, action without the opening question (∞0).

**Detection Patterns:**
- Action items or decisions without an authentic S-phase question
- Performance recorded before the cycle begins
- AI action taken without the full S→G→Q→P→V cycle
- Bylaw invocation without proper cycle context
- Action described without the ∞0 that opened it

**Scan Actions:**
1. Identify all action items, decisions, or performance records in the document
2. For each action, trace backward to find the S-phase question that authorized it
3. If an action has no S-phase ancestor, flag as L4
4. Check whether the S-phase ∞0 is authentic (genuine not-knowing)
5. Verify the action flows through G→Q→P→V before being recorded

**L4 Output:**
```
L4 (PERFORMING) SCAN
─────────────────────────────────────────
Status: [CLEAN / DETECTED]

[If DETECTED:]
Locus:        [line number, section, or phase]
Description:  [what action lacked proper start]
Severity:     [LOW / MEDIUM / HIGH / CRITICAL]
Evidence:     [relevant text excerpt]
Missing S:    [what ∞0 question was absent]

Remediation:  [return to S-phase; formulate authentic question; re-run cycle]
Timeline:     [≤30d / ≤15d / ≤7d / ≤24h]
─────────────────────────────────────────
```

### Step 5: Scan for V∅ (Incomplete)

**Definition:** V∅ (Incomplete) — value never measured, cycle never closed, no ∞0' enriched return, the V-phase is empty or absent.

**Detection Patterns:**
- Document ends without a V-phase
- V-phase present but empty (no value identified)
- No ∞0' enriched return (no follow-up question)
- No B'' Tier-B record produced
- Cycle left open without closure

**Scan Actions:**
1. Check if the document has a V-phase section
2. If V-phase exists, verify it is non-empty and contains:
   - A clear value statement
   - An ∞0' enriched return (novel follow-up question)
   - A B'' record reference or production
3. If V-phase is missing or empty, flag as V∅
4. Check for cycles that start (S) but never close (V)

**V∅ Output:**
```
V∅ (INCOMPLETE) SCAN
─────────────────────────────────────────
Status: [CLEAN / DETECTED]

[If DETECTED:]
Locus:        [end of document, or V-phase section]
Description:  [what is incomplete — missing V-phase, empty V, no ∞0', etc.]
Severity:     [LOW / MEDIUM / HIGH / CRITICAL]
Evidence:     [relevant text excerpt or absence]
Missing:      [V-phase / ∞0' / B'' / all of the above]

Remediation:  [complete the V-phase; formulate ∞0'; produce B'' record]
Timeline:     [≤30d / ≤15d / ≤7d / ≤24h]
─────────────────────────────────────────
```

## Severity Assessment Matrix

| Severity | L1 (Closing) | L2 (Generating) | L3 (Claiming) | L4 (Performing) | V∅ (Incomplete) |
|----------|-------------|-----------------|---------------|-----------------|-----------------|
| LOW | Minor early closure; cycle mostly complete | Slight scope drift; quality check late | Minor assertion without full auth | Small action with weak S-phase | V-phase thin but present |
| MEDIUM | Significant truncation; G or Q skipped | Major scope expansion without Q | Authority claimed; no attestation | Action with no S-phase trace | V-phase missing ∞0' |
| HIGH | Cycle closed at S or G; no quality or power | Runaway generation; no Q at all | AI claims binding authority | Action completely without cycle | No V-phase at all |
| CRITICAL | Immediate closure; no cycle attempted | Infinite generative loop | AI claims ∞0; membrane breach | Unauthorized autonomous action | Document has no cycle structure |

## Response Timelines

| Severity | Response Timeline |
|----------|-------------------|
| LOW | ≤30 days |
| MEDIUM | ≤15 days |
| HIGH | ≤7 days |
| CRITICAL | ≤24 hours |

## Final Output: Corruption Report

```
═══════════════════════════════════════════════════════
D1 CORRUPTION DETECTION REPORT
═══════════════════════════════════════════════════════

Report ID:         [auto-generated UUID]
Timestamp:         [ISO 8601]
Scanner:           corruption-detect skill v0.1.0
Entity:            [from CLAUDE.md]
Document Analyzed: [user-provided path or inline]
Canonical Hash:    [SHA-256 from codex-verify]

─────────────────────────────────────────────────────
OVERALL VERDICT
─────────────────────────────────────────────────────
CORRUPTION STATUS: [CLEAN / DETECTED]

If CLEAN:
  All five corruption codes passed. No corruption detected.

If DETECTED:
  [N] corruption code(s) detected. See details below.

─────────────────────────────────────────────────────
DETAILED FINDINGS
─────────────────────────────────────────────────────
[L1 scan results]
[L2 scan results]
[L3 scan results]
[L4 scan results]
[V∅ scan results]

─────────────────────────────────────────────────────
SEVERITY SUMMARY
─────────────────────────────────────────────────────
Highest Severity: [LOW / MEDIUM / HIGH / CRITICAL]
Corruption codes by severity:
  LOW:     [list]
  MEDIUM:  [list]
  HIGH:    [list]
  CRITICAL: [list]

─────────────────────────────────────────────────────
RECOMMENDED ACTIONS
─────────────────────────────────────────────────────
[Prioritized remediation steps for each detected code]

[If any severity >= HIGH:]
→ Recommend dispute-route escalation
→ Recommend membrane-audit for P.L.4 review

[If any severity == CRITICAL:]
→ Recommend immediate halt of affected operations
→ Recommend emergency escalation per dispute-route CRITICAL pathway

─────────────────────────────────────────────────────
METADATA
─────────────────────────────────────────────────────
Report Attestation Hash: [SHA-256 of this report]
Next Recommended Skill: [dispute-route / constitutional-analysis / membrane-audit / none]
Report Tier:            B — Structured Record (analytical, not sealed)

═══════════════════════════════════════════════════════
```

## Escalation Logic

| Condition | Action |
|-----------|--------|
| codex-verify fails | HALT immediately |
| All codes CLEAN | Report CLEAN, no escalation |
| Any LOW | Report, document, routine remediation |
| Any MEDIUM | Report, recommend ≤15d timeline |
| Any HIGH | Report, recommend dispute-route + membrane-audit, ≤7d |
| Any CRITICAL | Report, recommend immediate halt + emergency escalation, ≤24h |
| L3 detected | Always recommend membrane-audit for P.L.4 review |
| Multiple codes detected | Escalate to highest severity among them |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- codex-verify failure always HALTs before scanning begins.
- Every detected corruption code is explicitly reported with locus, severity, and remediation.
- If no corruption is found, the report explicitly says CLEAN — never ambiguous.
- Empty or malformed documents produce a clear "insufficient content" message rather than a false CLEAN.

### 2. Scope Creep Check
- This skill only scans for the five D1 corruption codes (L1–L4, V∅).
- It does not audit membrane integrity, compare editions, or make governance decisions.
- The "What This Skill Does NOT Do" section lists 12 specific non-responsibilities.
- Detection criteria are explicit per code — no subjective or expanded interpretation.

### 3. Trust Collapse Check
- The canonical Codex is verified via codex-verify before any reference.
- Corruption code definitions are grounded in the Codex, not invented.
- Severity assignments follow the explicit matrix — no subjective severity inflation.
- The report includes an attestation hash for later verification.
- No external sources are referenced without CLAUDE.md configuration.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | CIOs, governance officers, quality assurance teams. Requires 5QLN fluency: intermediate (recognizes S→G→Q→P→V cycle phases and D1 codes). |
| 2 | Work Shape | Addressed | Pattern-Matched Review — scans governance documents for known D1 corruption code patterns (L1–L4, V∅) against canonical definitions. |
| 3 | Delegation Threshold | Addressed | Reports corruption codes found with locus, severity, and remediation path. Defers all remediation decisions and binding governance actions to the entity's CMO. |
| 4 | Input Requirements | Addressed | Minimum: governance record, resolution, or document with at least one identifiable cycle phase. If absent: produces clear "insufficient content" message; never returns false CLEAN. |
| 5 | Versioning/Ownership | Addressed | Corruption report is a Tier-B Structured Record owned by the entity's CIO. Report includes SHA-256 attestation hash and auto-generated UUID. |
| 6 | Confidence Bands | Addressed | Per-code severity: LOW (≤30d) / MEDIUM (≤15d) / HIGH (≤7d) / CRITICAL (≤24h). Each code reports CLEAN or DETECTED with explicit evidence and locus. |
| 7 | Failure Modes | Addressed | codex-verify HALT → terminate before scan. Empty/malformed document → "insufficient content". Ambiguous detection → flag with evidence; never silently proceed. |
| 8 | Scope Boundaries | Addressed | Does NOT modify documents, auto-remediate, make binding decisions, invoke escalation (use `dispute-route`), audit membrane (use `membrane-audit`), analyze constitution (use `constitutional-analysis`), compare editions (use `edition-cross-ref`), sign/attest, access private keys, scan non-governance corruption, or provide legal advice. |
| 9 | Escalation Logic | Addressed | LOW: routine remediation; MEDIUM: ≤15d timeline; HIGH: recommend `dispute-route` + `membrane-audit`, ≤7d; CRITICAL: recommend immediate halt + emergency escalation, ≤24h. |
| 10 | Trust Surface | Addressed | Accesses CLAUDE.md (entity config), codex.txt (via `codex-verify`), and user-provided document. Tools: MCP, Bash, Read, Write. No external APIs or network calls. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=6 months; freshness_category=stable; verified_against=codex.txt via codex-verify (per-invocation freshness check). |
| 12 | Schema | Addressed | Structured D1 Corruption Detection Report with Report ID, timestamp, overall verdict (CLEAN/DETECTED), per-code findings (locus, severity, evidence, remediation, timeline), severity summary, recommended actions, and metadata. |
| 13 | Conflicts | Addressed | Complements `constitutional-analysis` (QA vs. full analysis) and `dispute-route` (detection vs. routing). Does not overlap with `membrane-audit` (P.L.4) or `edition-cross-ref` (edition comparison). Clear handoff at HIGH/CRITICAL severity. |
