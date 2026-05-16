---
name: dispute-route
user-invocable: true
version: "0.1.0"
description: >
  Route a dispute or corruption finding through the graduated 5QLN escalation pathway. Applies CIO indicators-and-response first, then Resonance Court (Z→?→∇→α→Z′), then Delaware Court of Chancery as sole and exclusive forum per bylaws V.L.6(f). Enforces severity timelines. Use for disputes, appeals, and escalation decisions.
argument-hint: "[dispute description or corruption finding]"
freshness:
  - source: "CLAUDE.md"
    purpose: "Read entity configuration, officer contacts (CMO, CIO, Conductor), and jurisdiction"
    frequency: "Per invocation (live read)"
  - source: "codex.txt (via codex-verify)"
    purpose: "Canonical Codex for escalation pathway reference"
    frequency: "Per invocation (verified fresh)"
    stale-policy: "Always verify via codex-verify"
  - source: "Dispute or corruption finding input"
    purpose: "The dispute or finding being routed"
    frequency: "Per invocation (provided by user)"
    stale-policy: "User-provided at invocation time"
  - source: "Entity bylaws (Human Edition)"
    purpose: "Reference V.L.6(f) and escalation provisions"
    frequency: "Per invocation (if available)"
    stale-policy: "Read from entity document store"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# dispute-route

The dispute routing skill for the 5QLN constitutional-legal plugin. Routes disputes, corruption findings, and governance conflicts through the graduated escalation pathway: CIO indicators-and-response → Resonance Court → Delaware Court of Chancery.

## Invocation Triggers

- `claude-for-legal: dispute-route "[dispute or finding]"`
- `claude-for-legal: escalate this finding`
- `claude-for-legal: route dispute`
- `claude-for-legal: file appeal`
- `claude-for-legal: emergency escalation`

## What This Skill Does

1. Verifies the canonical Codex through `codex-verify` (Step 0)
2. Assesses the severity of the dispute or finding
3. Routes the matter through the appropriate escalation level
4. Enforces severity timelines per the timeline matrix
5. Identifies the responsible officer or body
6. Produces a routing decision with clear next steps

## What This Skill Does NOT Do

- Does NOT make binding dispute resolutions — it routes only
- Does NOT replace legal counsel — it provides procedural routing
- Does NOT file lawsuits or court documents
- Does NOT invoke the Resonance Court directly — it prepares the routing decision
- Does NOT override CIO, CMO, or Conductor authority
- Does NOT modify bylaws or governance documents
- Does NOT sign or attest routing decisions
- Does NOT perform constitutional analysis — use `constitutional-analysis` for that
- Does NOT audit membrane integrity — use `membrane-audit` for that
- Does NOT detect corruption codes — use `corruption-detect` for that
- Does NOT compare Human vs AI/OS Edition bylaws — use `edition-cross-ref` for that
- Does NOT prepare Tier-B attestation records — use `cycle-attestation` for that
- Does NOT provide legal advice — output is procedural routing guidance
- Does NOT create or modify governance documents
- Does NOT access private keys or perform cryptographic operations
- Does NOT override the fail-closed policy — if routing is ambiguous, it escalates

## Input Requirements

- A dispute description or corruption finding (required)
- Source of the finding (which skill produced it, or user-provided)
- Optional: specific provisions or bylaws referenced
- Optional: parties involved in the dispute
- CLAUDE.md must have CMO, CIO, and Conductor contacts configured

## Step-by-Step Execution Protocol

### Step 0: Invoke codex-verify

Before any routing, invoke `codex-verify` internally. This skill MUST NOT proceed unless codex-verify returns `PASS`.

If `codex-verify` returns `HALT`:
- Print: `DISPUTE ROUTE HALTED — Codex integrity check failed. Cannot route disputes without verified canonical form.`
- Include the specific failure reason from codex-verify
- TERMINATE with exit code 1

If `codex-verify` returns `PASS`:
- Print: `Codex verified — proceeding with dispute routing.`
- Continue to Step 1

### Step 1: Assess Severity

Analyze the dispute or finding and classify its severity.

**Severity Criteria:**

**LOW Severity:**
- Minor procedural divergence (e.g., slightly incorrect phase ordering)
- Non-material Edition difference (typographical, stylistic)
- Single minor P.L.4 indicator with no ongoing impact
- Isolated, low-impact corruption code (L1–L4, V∅ at LOW level)
- Routine governance clarification needed

**MEDIUM Severity:**
- Single P.L.4 indicator triggered with moderate impact
- Isolated corruption code at MEDIUM level
- Material Edition divergence flagged by `edition-cross-ref`
- Membrane audit finding at LOW or MEDIUM level
- Governance question requiring structured resolution

**HIGH Severity:**
- Multiple P.L.4 prohibition violations
- Systematic audit trail gaps across multiple AI actions
- Corruption codes at HIGH level (multiple or systematic)
- Membrane breach with unauthorized K-side/∞0 crossing
- Significant governance dispute between parties

**CRITICAL Severity:**
- Active membrane breach with ongoing unauthorized activity
- Unauthorized autonomous action (P1 violation — autonomous capital transaction)
- Constitutional block disregard (codex-verify overridden or bypassed)
- AI system claiming ∞0 authority (L3 at CRITICAL level)
- Emergency requiring immediate intervention

**Severity Assessment Output:**
```
SEVERITY ASSESSMENT
─────────────────────────────────────────
Input:           [summary of dispute or finding]
Source:          [which skill or user]
Severity:        [LOW / MEDIUM / HIGH / CRITICAL]
Classification:  [criteria matched]
Rationale:       [explanation of severity assignment]
─────────────────────────────────────────
```

### Step 2: Route Per Graduated Escalation

Route the matter through the appropriate escalation level based on severity and prior resolution attempts.

#### Level 1: CIO Indicators-and-Response (Internal, All Severities)

All disputes and findings start at Level 1 unless CRITICAL urgency overrides.

**Process:**
1. CIO reviews the indicators (corruption codes, P.L.4 violations, membrane status)
2. CIO applies the response protocol:
   - LOW: Document, schedule routine review, ≤30 days
   - MEDIUM: Prioritize review, notify relevant officers, ≤15 days
   - HIGH: Urgent review, escalate to Conductor, ≤7 days
   - CRITICAL: Immediate response, emergency protocol, ≤24 hours
3. CIO produces a resolution decision
4. If CIO resolves the matter, the escalation ends at Level 1

**Level 1 Output:**
```
ESCALATION LEVEL 1 — CIO INDICATORS-AND-RESPONSE
─────────────────────────────────────────
Responsible Officer: CIO [name from CLAUDE.md]
Contact:             [email from CLAUDE.md]
Timeline:            [≤30d / ≤15d / ≤7d / ≤24h]

Indicators:
  [list of corruption codes, P.L.4 violations, or dispute factors]

CIO Response Protocol:
  [LOW: Routine review and documentation]
  [MEDIUM: Prioritized review with officer notification]
  [HIGH: Urgent review with Conductor escalation]
  [CRITICAL: Emergency response protocol]

Resolution: [PENDING — CIO action required]
If resolved: Escalation ends at Level 1.
If unresolved: Proceed to Level 2.
─────────────────────────────────────────
```

#### Level 2: Resonance Court (Z→?→∇→α→Z′)

If CIO resolution fails or the parties dispute the CIO's decision, escalate to Resonance Court.

**Process:**
1. All parties to the dispute must traverse S→G→Q→P→V
2. The Resonance Court conducts structured deliberation through the creative line:
   - Z (Zero point — the dispute is framed)
   - ? (Question — the authentic inquiry is opened)
   - ∇ (Gradient — the natural flow is identified)
   - α (Essence — the core identity is preserved)
   - Z′ (Enriched zero — the dispute is resolved or advanced)
3. Each party presents their cycle traversal
4. The Resonance Court produces a finding

**Level 2 Output:**
```
ESCALATION LEVEL 2 — RESONANCE COURT (Z→?→∇→α→Z′)
─────────────────────────────────────────
Status:              [PENDING / CONVENED / CONCLUDED]
Trigger:             [CIO resolution failed / parties disputed CIO decision]

Creative Line:
  Z  (Zero point):   [dispute framing]
  ?  (Question):     [authentic inquiry]
  ∇  (Gradient):     [natural flow]
  α  (Essence):      [core identity]
  Z′ (Enriched):     [resolution or advancement]

Requirements:
  - All parties must traverse S→G→Q→P→V
  - All cycles must be documented
  - Resonance Court finding must reference Codex and bylaws

Timeline: Variable — determined by Resonance Court schedule

If resolved: Escalation ends at Level 2.
If unresolved: Proceed to Level 3 (or Level 3 directly if CRITICAL).
─────────────────────────────────────────
```

#### Level 3: Delaware Court of Chancery

Sole and exclusive forum per bylaws V.L.6(f). For derivative actions, fiduciary duty claims, DGCL claims, and internal affairs doctrine claims.

**Conditions for Level 3:**
- Resonance Court has been attempted and failed, OR
- CRITICAL urgency requiring immediate judicial intervention, OR
- Matter falls under DGCL jurisdiction (derivative actions, fiduciary duty, internal affairs)

**Process:**
1. Delaware Court of Chancery is the sole and exclusive forum
2. All prior escalation levels must be documented (except CRITICAL override)
3. Entity counsel files the appropriate pleading
4. Court proceeding follows Delaware procedural rules

**Level 3 Output:**
```
ESCALATION LEVEL 3 — DELAWARE COURT OF CHANCERY
─────────────────────────────────────────────────
Forum:               Delaware Court of Chancery
Basis:               Bylaws V.L.6(f) — sole and exclusive forum
Jurisdiction:        Delaware General Corporation Law (DGCL)

Applicable Claims:
  - Derivative actions
  - Fiduciary duty claims
  - DGCL statutory claims
  - Internal affairs doctrine claims

Prerequisites:
  [Resonance Court attempted: YES/NO]
  [CRITICAL urgency override: YES/NO]
  [Prior escalation documented: YES/NO]

Counsel:             [entity counsel — from CLAUDE.md or user-provided]
Next Steps:          File appropriate pleading in Delaware Court of Chancery
─────────────────────────────────────────────────
```

### Step 3: Identify Responsible Officer or Body

Based on the severity and escalation level, identify who is responsible:

**Severity-to-Responsibility Mapping:**

| Severity | Level 1 Responsible | Level 2 Responsible | Level 3 Responsible |
|----------|-------------------|-------------------|-------------------|
| LOW | CIO | N/A (resolved at L1) | N/A |
| MEDIUM | CIO | Resonance Court if CIO fails | N/A |
| HIGH | CIO + Conductor notified | Resonance Court | Delaware Court if RC fails |
| CRITICAL | Conductor immediate + CIO | Resonance Court (expedited) or skip to L3 | Delaware Court (direct) |

**Responsible Party Output:**
```
RESPONSIBLE OFFICER / BODY
─────────────────────────────────────────
Severity:         [LOW / MEDIUM / HIGH / CRITICAL]
Escalation Level: [1 / 2 / 3]

Primary:          [CIO / Conductor / Resonance Court / Delaware Court]
Contact:          [from CLAUDE.md or user-provided]
Timeline:         [≤30d / ≤15d / ≤7d / ≤24h]
Notification:     [immediate / scheduled / routine]
─────────────────────────────────────────
```

## Severity Timeline Enforcement

| Severity | Response Timeline | Escalation Deadline | Next Level Trigger |
|----------|-------------------|---------------------|-------------------|
| LOW | ≤30 days | 30 days | Auto-escalate if unresolved |
| MEDIUM | ≤15 days | 15 days | Auto-escalate if unresolved |
| HIGH | ≤7 days | 7 days | Auto-escalate to Level 2 if CIO unresolved |
| CRITICAL | ≤24 hours | 24 hours | Immediate Level 2 or 3 |

## Final Output: Routing Decision

```
═══════════════════════════════════════════════════════
DISPUTE ROUTING DECISION
═══════════════════════════════════════════════════════

Route ID:          [auto-generated UUID]
Timestamp:         [ISO 8601]
Router:            dispute-route skill v0.1.0
Entity:            [from CLAUDE.md]
Canonical Hash:    [SHA-256 from codex-verify]

─────────────────────────────────────────────────────
DISPUTE / FINDING SUMMARY
─────────────────────────────────────────────────────
[Summary of the dispute or corruption finding]

Source: [which skill or user]
Input:  [user input or finding reference]

─────────────────────────────────────────────────────
SEVERITY CLASSIFICATION
─────────────────────────────────────────────────────
Severity:        [LOW / MEDIUM / HIGH / CRITICAL]
Classification:  [criteria that matched this severity]
Rationale:       [explanation]

─────────────────────────────────────────────────────
ROUTING DECISION
─────────────────────────────────────────────────────
Escalation Level: [1 / 2 / 3]

Level 1 — CIO Indicators-and-Response:
  Status:          [APPLIED / SKIPPED / PENDING]
  Responsible:     CIO [name from CLAUDE.md]
  Timeline:        [≤30d / ≤15d / ≤7d / ≤24h]
  Outcome:         [RESOLVED / ESCALATED / PENDING]

Level 2 — Resonance Court:
  Status:          [APPLIED / SKIPPED / PENDING]
  Trigger:         [CIO failure / party dispute / CRITICAL]
  Requirements:    [all parties traverse S→G→Q→P→V]
  Outcome:         [RESOLVED / ESCALATED / PENDING]

Level 3 — Delaware Court of Chancery:
  Status:          [APPLIED / SKIPPED / PENDING]
  Basis:           [Bylaws V.L.6(f)]
  Prerequisites:   [Resonance Court attempted: YES/NO]
  Claims:          [derivative / fiduciary / DGCL / internal affairs]

─────────────────────────────────────────────────────
RESPONSIBILITY ASSIGNMENT
─────────────────────────────────────────────────────
Primary Responsible:   [officer or body]
Contact:               [email or reference]
Backup Responsible:    [next in chain]
Timeline Enforcement:  [specific deadline]

─────────────────────────────────────────────────────
NEXT STEPS
─────────────────────────────────────────────────────
[Specific, prioritized action items]

[If Level 1:]
  1. CIO reviews indicators within timeline
  2. CIO produces resolution decision
  3. If resolved, document and close
  4. If unresolved, auto-escalate to Level 2

[If Level 2:]
  1. Convene Resonance Court
  2. All parties prepare S→G→Q→P→V traversals
  3. Conduct structured deliberation (Z→?→∇→α→Z′)
  4. Produce Resonance Court finding

[If Level 3:]
  1. Engage Delaware counsel
  2. Prepare filing documentation
  3. File in Delaware Court of Chancery
  4. Follow Delaware procedural rules

─────────────────────────────────────────────────────
METADATA
─────────────────────────────────────────────────────
Route Attestation Hash: [SHA-256 of this decision]
Next Recommended Skill: [constitutional-analysis / membrane-audit / none]
Decision Tier:          B — Structured Record (analytical, not sealed)

═══════════════════════════════════════════════════════
```

## Escalation Logic

| Condition | Action |
|-----------|--------|
| codex-verify fails | HALT immediately |
| LOW severity | Route to Level 1 (CIO), ≤30d timeline |
| MEDIUM severity | Route to Level 1 (CIO), ≤15d timeline; auto-escalate to L2 if unresolved |
| HIGH severity | Route to Level 1 (CIO + Conductor), ≤7d; auto-escalate to L2 |
| CRITICAL severity | Immediate Level 2 or direct Level 3, ≤24h |
| P1 violation (autonomous capital) | Always CRITICAL — route to Level 3 with urgency |
| CIO resolves at Level 1 | Close escalation, document resolution |
| CIO fails at Level 1 | Auto-escalate to Level 2 |
| Resonance Court resolves at Level 2 | Close escalation, document finding |
| Resonance Court fails at Level 2 | Route to Level 3 (Delaware Court) |
| CRITICAL urgency | Skip Level 2 if necessary; go direct to Level 3 |
| No CIO configured in CLAUDE.md | HALT; recommend running `cold-start-interview` |
| Routing ambiguity | Fail-closed — escalate to the higher level |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- codex-verify failure always HALTs before any routing.
- If severity assessment is ambiguous, the skill escalates to the higher severity — never silently downgrades.
- If a responsible officer is not configured in CLAUDE.md, the skill HALTs rather than guessing.
- The fail-closed policy: when in doubt, escalate up, never suppress.

### 2. Scope Creep Check
- This skill only routes disputes through the escalation pathway.
- It does not resolve disputes, file court documents, or make binding decisions.
- The "What This Skill Does NOT Do" section lists 15 specific non-responsibilities.
- Routing levels are explicit — the skill does not invent new escalation levels.

### 3. Trust Collapse Check
- The canonical Codex is verified via codex-verify before any reference.
- Officer contacts are read from CLAUDE.md — not fabricated.
- Severity criteria are explicit — not subjective.
- The routing decision includes an attestation hash for later verification.
- Delaware Court jurisdiction is from bylaws V.L.6(f) — not assumed.
- The fail-closed policy prevents routing to lower levels to avoid responsibility.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | CMOs, CIOs, Conductors, legal counsel. Requires 5QLN fluency: advanced (understands graduated escalation, Resonance Court creative line, DGCL jurisdiction, P.L.4, fail-closed policy). |
| 2 | Work Shape | Addressed | Accretive Judgment — escalation path depends on severity assessment (LOW→MEDIUM→HIGH→CRITICAL), prior resolution history, and entity officer configuration. Multi-factor routing decision. |
| 3 | Delegation Threshold | Addressed | Recommends routing through Level 1 (CIO), Level 2 (Resonance Court), or Level 3 (Delaware Court of Chancery). Defers final routing decision and all binding resolutions to the entity's CMO. |
| 4 | Input Requirements | Addressed | Minimum: dispute description or corruption finding. Optional: source skill, referenced provisions, parties involved. CLAUDE.md must have CMO, CIO, and Conductor contacts. If officers unconfigured → HALT; recommend `cold-start-interview`. |
| 5 | Versioning/Ownership | Addressed | Routing decision is a Tier-B Structured Record owned by the entity's CMO. Report includes SHA-256 attestation hash, auto-generated UUID, and severity-to-responsibility mapping. |
| 6 | Confidence Bands | Addressed | Per-level routing (Level 1/2/3) with timeline enforcement: LOW ≤30d, MEDIUM ≤15d, HIGH ≤7d, CRITICAL ≤24h. Severity classification includes rationale. Fail-closed: ambiguous → escalate to higher level. |
| 7 | Failure Modes | Addressed | codex-verify HALT → terminate. Unconfigured officers → HALT; recommend `cold-start-interview`. Ambiguous severity → escalate to higher level (fail-closed). Routing ambiguity → escalate up, never suppress. |
| 8 | Scope Boundaries | Addressed | Does NOT make binding dispute resolutions, replace legal counsel, file court documents, invoke Resonance Court directly, override officer authority, modify bylaws, sign/attest, perform constitutional analysis (use `constitutional-analysis`), audit membrane (use `membrane-audit`), detect corruption (use `corruption-detect`), compare editions (use `edition-cross-ref`), prepare attestation records (use `cycle-attestation`), provide legal advice, or override fail-closed policy. |
| 9 | Escalation Logic | Addressed | LOW → Level 1 (CIO), ≤30d. MEDIUM → Level 1, ≤15d; auto-escalate to L2 if unresolved. HIGH → Level 1 + Conductor, ≤7d; auto-escalate to L2. CRITICAL → immediate L2 or direct L3, ≤24h. P1 violation → always CRITICAL. Fail-closed on ambiguity. |
| 10 | Trust Surface | Addressed | Accesses CLAUDE.md (entity config, officer contacts, jurisdiction), codex.txt (via `codex-verify`), user-provided dispute/finding, and entity bylaws (Human Edition for V.L.6(f)). Tools: MCP, Bash, Read, Write. No external APIs. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=6 months; freshness_category=procedural; verified_against=codex.txt via codex-verify (per-invocation freshness check). |
| 12 | Schema | Addressed | Structured Dispute Routing Decision with Route ID, dispute summary, severity classification, escalation levels (L1/L2/L3 with status), responsibility assignment, timeline enforcement, next steps, and metadata. |
| 13 | Conflicts | Addressed | Distinct from `corruption-detect` (receives its HIGH/CRITICAL findings). Complements `cycle-attestation` (attestation record vs. dispute routing). Clear graduated handoff: L1 (CIO) → L2 (Resonance Court) → L3 (Delaware Court). Fail-closed prevents overlap with lower-level skills. |
