---
name: edition-cross-ref
user-invocable: true
version: "0.1.0"
description: >
  Compare Human Edition bylaws against AI/OS Edition bylaws for semantic equivalence on a specified provision or topic. Flags divergence per the Edition Divergence Protocol (EDP) using Schedule C provision-level mapping. Use when amending bylaws, checking mirror consistency, or verifying cross-edition alignment.
argument-hint: "[provision or topic to compare]"
freshness:
  - source: "CLAUDE.md"
    purpose: "Read entity configuration and active edition settings"
    frequency: "Per invocation (live read)"
  - source: "codex.txt (via codex-verify)"
    purpose: "Canonical Codex for EDP reference"
    frequency: "Per invocation (verified fresh)"
    stale-policy: "Always verify via codex-verify"
  - source: "Human Edition bylaws"
    purpose: "Source of truth for semantic comparison"
    frequency: "Per invocation (user-provided or entity store)"
    stale-policy: "Read at invocation time"
  - source: "AI/OS Edition bylaws"
    purpose: "Mirror to compare against Human Edition"
    frequency: "Per invocation (user-provided or entity store)"
    stale-policy: "Read at invocation time"
  - source: "Schedule C provision mapping"
    purpose: "Provision-level correspondence between editions"
    frequency: "Per invocation (user-provided or entity store)"
    stale-policy: "Read at invocation time"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# edition-cross-ref

The Edition cross-reference skill for the 5QLN constitutional-legal plugin. Compares Human Edition bylaws against AI/OS Edition bylaws for semantic equivalence using the Edition Divergence Protocol (EDP) and Schedule C provision-level mapping.

## Invocation Triggers

- `claude-for-legal: edition-cross-ref "[provision or topic]"`
- `claude-for-legal: compare editions on [topic]`
- `claude-for-legal: check mirror consistency`
- `claude-for-legal: EDP analysis of [provision]`
- `claude-for-legal: cross-reference bylaws [provision]`

## What This Skill Does

1. Verifies the canonical Codex through `codex-verify` (Step 0)
2. Identifies the provision or topic in the Human Edition bylaws
3. Locates the corresponding provision in the AI/OS Edition via Schedule C
4. Compares both provisions for semantic equivalence
5. Applies the EDP to flag material vs non-material divergence
6. Reports SYNCHRONIZED or DIVERGENCE DETECTED with reconciliation guidance

## What This Skill Does NOT Do

- Does NOT modify either edition of bylaws
- Does NOT create new bylaws or provisions
- Does NOT make binding determinations about which edition is "correct"
- Does NOT invoke the Resonance Court or external legal processes
- Does NOT sign or attest comparison reports
- Does NOT perform constitutional analysis — use `constitutional-analysis` for that
- Does NOT audit membrane integrity — use `membrane-audit` for that
- Does NOT detect corruption codes — use `corruption-detect` for that
- Does NOT route disputes — use `dispute-route` for that
- Does NOT generate Ed25519 signatures or perform cryptographic operations
- Does NOT provide legal advice — output is analytical comparison
- Does NOT create Schedule C mappings — the user must provide or the entity must maintain them
- Does NOT amend bylaws to resolve divergence — it flags only
- Does NOT override the principle that Human Edition controls in irreconcilable conflicts

## Input Requirements

- A provision identifier, topic, or section reference (required)
- Human Edition bylaws document (file path or accessible location)
- AI/OS Edition bylaws document (file path or accessible location)
- Schedule C provision mapping (file path or inline mapping)
- Optional: specific edition version numbers being compared

## Step-by-Step Execution Protocol

### Step 0: Invoke codex-verify

Before any comparison, invoke `codex-verify` internally. This skill MUST NOT proceed unless codex-verify returns `PASS`.

If `codex-verify` returns `HALT`:
- Print: `EDITION CROSS-REFERENCE HALTED — Codex integrity check failed. Cannot compare editions without verified canonical form.`
- Include the specific failure reason from codex-verify
- TERMINATE with exit code 1

If `codex-verify` returns `PASS`:
- Print: `Codex verified — proceeding with edition cross-reference.`
- Continue to Step 1

### Step 1: Identify Provision in Human Edition

1. Accept the user's provision identifier or topic
2. Search the Human Edition bylaws for the provision
3. Extract the full text of the identified provision
4. Note the provision number, section, and heading
5. If the provision is not found:
   - Print: `PROVISION NOT FOUND — "[provision]" does not exist in Human Edition bylaws.`
   - Print: `Available provisions: [list nearby provisions from table of contents]`
   - HALT with exit code 1

**Human Edition Output:**
```
HUMAN EDITION — PROVISION IDENTIFIED
─────────────────────────────────────────
Provision:    [number and heading]
Section:      [section reference]
Full text:
[extracted text]
─────────────────────────────────────────
```

### Step 2: Locate Corresponding Provision in AI/OS Edition

1. Use Schedule C provision mapping to find the AI/OS Edition counterpart
2. If Schedule C is not available, attempt semantic matching based on provision headings
3. Extract the full text of the corresponding AI/OS Edition provision
4. Note the provision number, section, and heading
5. If no corresponding provision is found:
   - Print: `COUNTERPART NOT FOUND — No AI/OS Edition provision maps to "[provision]" in Schedule C.`
   - Flag this as a significant divergence
   - Ask the user to provide the correct mapping or confirm the omission is intentional

**AI/OS Edition Output:**
```
AI/OS EDITION — PROVISION IDENTIFIED
─────────────────────────────────────────
Provision:    [number and heading]
Section:      [section reference]
Schedule C:   [mapping reference]
Full text:
[extracted text]
─────────────────────────────────────────
```

### Step 3: Compare for Semantic Equivalence

Perform a structured comparison across these dimensions:

**3a. Same Meaning:**
- Do both provisions express the same core concept?
- Is the intent of the provision preserved across editions?
- Would a reasonable reader understand both provisions identically?

**3b. Same Obligations:**
- Do both provisions impose the same duties and obligations?
- Are the parties bound in the same way?
- Are there obligations in one edition missing from the other?

**3c. Same Prohibitions:**
- Do both provisions prohibit the same conduct?
- Are there prohibitions in one edition absent from the other?
- Do the prohibitions have the same scope and exceptions?

**3d. AI/OS Behavioral Configuration:**
- Does the AI/OS Edition add behavioral configurations (AI-specific constraints, membrane rules, K-side protocols) that the Human Edition does not have?
- Are these additions properly scoped as AI-only and clearly separated from mirrored human provisions?
- Do the behavioral configurations conflict with any Human Edition provision?

**3e. Scope and Application:**
- Do both provisions apply to the same scope of persons, actions, and situations?
- Are there differences in applicability or jurisdiction?

**Comparison Output:**
```
SEMANTIC EQUIVALENCE COMPARISON
─────────────────────────────────────────
Dimension          Human     AI/OS     Match
─────────────────────────────────────────
Same meaning       [✓/✗]     [✓/✗]     [YES/NO]
Same obligations   [✓/✗]     [✓/✗]     [YES/NO]
Same prohibitions  [✓/✗]     [✓/✗]     [YES/NO]
Behavioral config  [✓/✗]     [✓/✗]     [N/A or details]
Scope/application  [✓/✗]     [✓/✗]     [YES/NO]
─────────────────────────────────────────
Overall: [SYNCHRONIZED / DIVERGENCE DETECTED]
─────────────────────────────────────────
```

### Step 4: Apply EDP (Edition Divergence Protocol)

Classify any divergence as material or non-material per the EDP.

**Non-Material Divergence:**
- Typographical differences (spelling, punctuation, formatting)
- Stylistic differences (word choice, sentence structure) that do not change meaning
- Organizational differences (different section numbering, different paragraph breaks)
- AI/OS Edition behavioral configurations that are properly scoped and do not conflict
- **Result:** Noted in report. Does NOT render either edition unenforceable.

**Material Divergence:**
- Differences in obligations, prohibitions, or rights
- Differences in scope or applicability
- AI/OS Edition behavioral configurations that conflict with Human Edition provisions
- Missing provisions in one edition that exist in the other
- Provisions that have been substantively rewritten
- **Result:** Flagged for Board correction at next meeting. Human Edition controls.

**EDP Classification Output:**
```
EDP (EDITION DIVERGENCE PROTOCOL) CLASSIFICATION
─────────────────────────────────────────
Divergence type:     [NONE / NON-MATERIAL / MATERIAL]
Divergence details:  [description of specific differences]
Classification:      [Non-material — noted / Material — flagged]

If NON-MATERIAL:
  Impact: Minimal. Both editions remain enforceable.
  Action: Document in report; no immediate correction required.

If MATERIAL:
  Impact: Significant. Board correction required.
  Action: Flag for Board review at next meeting.
  Controlling edition: Human Edition (per EDP)
  Resolution path: Board vote to reconcile; Human Edition prevails.
─────────────────────────────────────────
```

## Final Output: Edition Cross-Reference Report

```
═══════════════════════════════════════════════════════
EDITION CROSS-REFERENCE REPORT
═══════════════════════════════════════════════════════

Report ID:         [auto-generated UUID]
Timestamp:         [ISO 8601]
Comparator:        edition-cross-ref skill v0.1.0
Entity:            [from CLAUDE.md]
Canonical Hash:    [SHA-256 from codex-verify]

─────────────────────────────────────────────────────
COMPARISON SUMMARY
─────────────────────────────────────────────────────
Provision/Topic:      [user input]
Human Edition:        [provision reference]
AI/OS Edition:        [provision reference]
Schedule C Mapping:   [mapping reference]

Overall Status: [SYNCHRONIZED / DIVERGENCE DETECTED]

─────────────────────────────────────────────────────
HUMAN EDITION EXCERPT
─────────────────────────────────────────────────────
[Full text of the identified Human Edition provision]

─────────────────────────────────────────────────────
AI/OS EDITION EXCERPT
─────────────────────────────────────────────────────
[Full text of the identified AI/OS Edition provision]

─────────────────────────────────────────────────────
SEMANTIC EQUIVALENCE ANALYSIS
─────────────────────────────────────────────────────
Same meaning:       [YES / NO — details]
Same obligations:   [YES / NO — details]
Same prohibitions:  [YES / NO — details]
Scope match:        [YES / NO — details]
Behavioral configs: [None present / Properly scoped / Conflicting — details]

─────────────────────────────────────────────────────
EDP CLASSIFICATION
─────────────────────────────────────────────────────
Divergence:         [NONE / NON-MATERIAL / MATERIAL]
Classification:     [See EDP output above]

If DIVERGENCE DETECTED:
  Specific differences:
    1. [difference 1]
    2. [difference 2]
    ...

  Controlling edition: Human Edition (irreconcilable conflict rule)
  Board action: Flag for correction at next meeting

─────────────────────────────────────────────────────
RECOMMENDATIONS
─────────────────────────────────────────────────────
[If SYNCHRONIZED:]
  Editions are aligned. No action required.
  Next recommended review: [suggested timeline]

[If NON-MATERIAL divergence:]
  Divergence noted. Both editions remain enforceable.
  Document in governance records. No urgent action.

[If MATERIAL divergence:]
  ⚠ MATERIAL DIVERGENCE DETECTED
  1. Flag for Board correction at next meeting
  2. Human Edition controls in case of irreconcilable conflict
  3. AI/OS Edition must be amended to match or properly scope behavioral configs
  4. Schedule C mapping may need updating

─────────────────────────────────────────────────────
METADATA
─────────────────────────────────────────────────────
Report Attestation Hash: [SHA-256 of this report]
Next Recommended Skill: [none / constitutional-analysis / membrane-audit]
Report Tier:            B — Structured Record (analytical, not sealed)

═══════════════════════════════════════════════════════
```

## Escalation Logic

| Condition | Action |
|-----------|--------|
| codex-verify fails | HALT immediately |
| Provision not found in Human Edition | HALT with available provision list |
| Counterpart not found in AI/OS Edition | Flag as divergence; ask user for guidance |
| SYNCHRONIZED | Report success, no escalation |
| NON-MATERIAL divergence | Report, document, no urgent action |
| MATERIAL divergence | Report, flag for Board correction, Human Edition controls |
| Irreconcilable conflict | Explicitly state Human Edition controls; recommend Board vote |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- codex-verify failure always HALTs before any comparison begins.
- If a provision is not found, the skill HALTs rather than guessing.
- If Schedule C is missing, the skill flags the gap rather than fabricating a mapping.
- The Human Edition controls rule is always stated explicitly — never silently assumed.

### 2. Scope Creep Check
- This skill only compares provisions across editions.
- It does not interpret, amend, or create bylaws.
- The "What This Skill Does NOT Do" section lists 14 specific non-responsibilities.
- EDP classification criteria are explicit — non-material vs material is clearly defined.

### 3. Trust Collapse Check
- The canonical Codex is verified via codex-verify before any reference.
- Both editions are read from user-provided or entity-store paths — not assumed.
- Schedule C mappings are read from the entity — not fabricated.
- The report includes an attestation hash for later verification.
- Human Edition control is a constitutional principle — not a guess.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | Legal teams, governance officers, Board secretaries. Requires 5QLN fluency: intermediate (understands Edition Divergence Protocol, Schedule C, EDP). |
| 2 | Work Shape | Addressed | Bounded Transactional — compares two documents (Human Edition + AI/OS Edition) provision-by-provision via Schedule C mapping for semantic equivalence. |
| 3 | Delegation Threshold | Addressed | Reports SYNCHRONIZED or DIVERGENCE DETECTED with EDP classification (non-material/material). Defers all reconciliation decisions and Board correction to the entity's Board. |
| 4 | Input Requirements | Addressed | Minimum: provision/topic identifier, Human Edition bylaws, AI/OS Edition bylaws, Schedule C mapping. If provision absent: HALT with available provision list. If Schedule C missing: flag as divergence gap. |
| 5 | Versioning/Ownership | Addressed | Cross-reference report is a Tier-B Structured Record owned by the entity's Board. Report includes SHA-256 attestation hash and auto-generated UUID. |
| 6 | Confidence Bands | Addressed | Binary per provision (SYNCHRONIZED / DIVERGENCE DETECTED). Divergence classified as NON-MATERIAL (noted) or MATERIAL (flagged for Board). Semantic equivalence assessed across 5 dimensions. |
| 7 | Failure Modes | Addressed | codex-verify HALT → terminate. Provision not found → HALT with nearby provisions. Schedule C missing → flag gap (no fabrication). Counterpart missing → flag as significant divergence with user guidance request. |
| 8 | Scope Boundaries | Addressed | Does NOT modify/create bylaws, make binding correctness determinations, invoke Resonance Court, sign/attest, perform constitutional analysis (use `constitutional-analysis`), audit membrane (use `membrane-audit`), detect corruption (use `corruption-detect`), route disputes (use `dispute-route`), generate signatures, create Schedule C, amend bylaws, override Human Edition control, or provide legal advice. |
| 9 | Escalation Logic | Addressed | SYNCHRONIZED: report success, no escalation. NON-MATERIAL: document in report, no urgent action. MATERIAL: flag for Board correction at next meeting; Human Edition controls in irreconcilable conflict. |
| 10 | Trust Surface | Addressed | Accesses CLAUDE.md (entity config), codex.txt (via `codex-verify`), Human Edition bylaws, AI/OS Edition bylaws, and Schedule C mapping. Tools: MCP, Bash, Read, Write. No external APIs. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=12 months; freshness_category=procedural; verified_against=codex.txt via codex-verify (per-invocation freshness check). |
| 12 | Schema | Addressed | Structured Edition Cross-Reference Report with Report ID, timestamp, provision/topic, both edition excerpts, 5-dimension semantic equivalence matrix, EDP classification (NONE/NON-MATERIAL/MATERIAL), recommendations, and metadata. |
| 13 | Conflicts | Addressed | Distinct from `constitutional-analysis` (constitutional vs. edition comparison), `corruption-detect` (pattern scan vs. provision compare), and `membrane-audit` (membrane vs. edition). Clear EDP handoff to Board for MATERIAL divergence. |
