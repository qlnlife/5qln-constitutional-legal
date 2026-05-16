---
name: cold-start-interview
user-invocable: true
version: "0.1.0"
description: >
  Run the cold-start interview — learns your 5QLN entity configuration and writes CLAUDE.md from your governance setup. Use on first run, when CLAUDE.md is missing or has placeholders, when the user says "set up the 5QLN plugin", "onboard me", "configure constitutional governance", or wants to re-run the interview. Writes the filled CLAUDE.md to ~/.claude/plugins/config/claude-for-legal/5qln-constitutional-legal/CLAUDE.md.
argument-hint: "[--redo to re-run] [--update-codex to update canonical hash]"
freshness:
  - source: "Codex upstream (raw.githubusercontent.com)"
    purpose: "Fetch current codex.txt to populate canonical hashes in CLAUDE.md"
    frequency: "On --update-codex or first-run only"
    stale-policy: "Always fetch fresh on update"
  - source: "CLAUDE.md (existing)"
    purpose: "Read existing configuration for --redo mode (pre-fill current values)"
    frequency: "On --redo only"
    stale-policy: "Read once, use for pre-fill only"
allowed-tools:
  - Read
  - Write
  - Bash
---

# cold-start-interview

The onboarding and configuration skill for the 5QLN constitutional-legal plugin. This skill interviews the user to understand their entity's governance structure and writes a complete CLAUDE.md configuration file. This is the first skill to run when setting up the plugin.

## Invocation Triggers

- First-time setup (no existing CLAUDE.md)
- `claude-for-legal: set up the 5QLN plugin`
- `claude-for-legal: onboard me`
- `claude-for-legal: configure constitutional governance`
- `claude-for-legal: cold-start-interview`
- `claude-for-legal: cold-start-interview --redo`
- `claude-for-legal: cold-start-interview --update-codex`

## What This Skill Does

1. Guides the user through a structured 10-question interview
2. Collects entity configuration, governance preferences, and contact information
3. Fetches the canonical Codex to populate hash fields (on first run or `--update-codex`)
4. Writes a complete, well-formed CLAUDE.md to the user's config path
5. Validates the written file and confirms successful configuration

## What This Skill Does NOT Do

- Does NOT modify any files outside the CLAUDE.md config path
- Does NOT create entity bylaws or legal documents — it only writes the plugin configuration
- Does NOT make governance decisions or interpret the Codex
- Does NOT store private keys — only public key identifiers for Ed25519 signers
- Does NOT modify the canonical Codex or submit changes upstream
- Does NOT create accounts or register the entity with any external service
- Does NOT verify the collected information against external sources — the user is responsible for accuracy
- Does NOT automatically invoke `codex-verify` — that skill runs independently when called by other skills
- Does NOT set up the Resonance Court, Delaware counsel, or any external legal infrastructure
- Does NOT generate or manage Ed25519 keypairs — the user must provide public key identifiers

## Step-by-Step Execution Protocol

### Step 0: Detect Mode

Check invocation arguments and existing CLAUDE.md:
- No arguments + no CLAUDE.md exists: **First-run mode**
- `--redo` or existing CLAUDE.md: **Re-run mode** (read existing CLAUDE.md to pre-fill defaults)
- `--update-codex` + existing CLAUDE.md: **Hash update mode** (only refresh canonical hashes)
- `--update-codex` + no CLAUDE.md: Error — cannot update hashes without existing configuration

### Step 1: First-Run Mode — Full Interview

Conduct a structured interview with the user. For each question, accept free-text input, provide sensible defaults, and validate critical fields.

#### Question 1: Entity Name
```
Q1. What is the name of your 5QLN entity?
    (e.g., "Acme Ventures LLC", "Open Source Collective, Inc.")
    > [user input]
```
Validation: Non-empty, at least 2 characters.

#### Question 2: Jurisdiction
```
Q2. What jurisdiction governs your entity?
    Default: Delaware (DGCL)
    Options: Delaware | Nevada | Other (specify)
    > [Delaware] ← press Enter for default
```
Validation: Must be one of the options or a custom string. Default: `Delaware (DGCL)`.

#### Question 3: Canonical Codex Source
```
Q3. Which Codex source do you want to use?
    [1] Canonical URL (default)
        https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt
    [2] Custom fork (specify URL)
    > [1] ← press Enter for default
```
If option 2, prompt for custom URL and validate it starts with `https://`.
Store as `canonical_codex_url`.

#### Question 4: Active Edition
```
Q4. Which edition(s) of bylaws are active?
    Options: Human | AI_OS | both
    Default: both
    > [both] ← press Enter for default
```
Store as `active_edition`. Must be exactly one of: `Human`, `AI_OS`, `both`.

#### Question 5: Authorized Ed25519 Signers
```
Q5. Who are the authorized Ed25519 signers for attestation?
    Enter public key identifiers (one per line), or key identifiers if keys are managed externally.
    (Leave blank if not yet configured — you can update this later.)
    > [user input, multi-line, blank line to finish]
```
Store as `authorized_signers` (array). Accept identifiers, not private keys. If blank, write as `[]`.

#### Question 6: CMO Contact
```
Q6. Chief Membrane Officer (CMO) contact:
    Name:  > [user input]
    Email: > [user input]
```
Store as `cmo_name` and `cmo_email`. Validate email format if non-empty.

#### Question 7: CIO Contact
```
Q7. Chief Integrity Officer (CIO) contact:
    Name:  > [user input]
    Email: > [user input]
```
Store as `cio_name` and `cio_email`. Validate email format if non-empty.

#### Question 8: Conductor Contact
```
Q8. Conductor contact:
    Name:  > [user input]
    Email: > [user input]
```
Store as `conductor_name` and `conductor_email`. Validate email format if non-empty.

#### Question 9: Default Governance Tier
```
Q9. Default governance tier for records?
    A — Sealed Surface (highest formality, requires Conductor attestation)
    B — Structured Record (standard, requires cycle attestation)
    C — Working Register (draft, internal use only)
    Default: B
    > [B] ← press Enter for default
```
Store as `default_governance_tier`. Must be exactly one of: `A`, `B`, `C`.

#### Question 10: IPFS Fallback URL (Optional)
```
Q10. IPFS fallback URL for offline resilience (optional):
    (Leave blank to skip — the plugin will not have offline fallback.)
    > [user input or blank]
```
Store as `ipfs_fallback_url`. If non-empty, validate it starts with `ipfs://` or `https://`.

### Step 2: Fetch Canonical Hashes (First-Run or `--update-codex`)

If in first-run mode or `--update-codex` mode:
1. Fetch codex.txt from `canonical_codex_url` using `curl -sSL --max-time 30`
2. Compute SHA-256: `sha256sum`
3. Compute SHA-512: `sha512sum`
4. Compute BLAKE2b-512: `b2sum -l 512`
5. Store all three hashes in CLAUDE.md

If the fetch fails:
- Print: `WARNING: Could not fetch Codex from canonical URL. Hash fields will be set to "PLACEHOLDER_UPDATE_MANUALLY".`
- Write placeholder values that must be updated later with `--update-codex`
- Continue with file creation — do not HALT (the user can still complete configuration)

### Step 3: Write CLAUDE.md

Write the complete CLAUDE.md file to `~/.claude/plugins/config/claude-for-legal/5qln-constitutional-legal/CLAUDE.md`.

The CLAUDE.md template structure:

```yaml
# 5QLN Constitutional-Legal Plugin Configuration
# Generated by cold-start-interview v0.1.0
# Timestamp: [ISO 8601 timestamp]

entity_name: "[Q1 answer]"
jurisdiction: "[Q2 answer]"
active_edition: "[Q4 answer]"
default_governance_tier: "[Q9 answer]"

# Canonical Codex References
canonical_codex_url: "[Q3 answer]"
canonical_codex_sha256: "[computed or PLACEHOLDER]"
canonical_codex_sha512: "[computed or PLACEHOLDER]"
canonical_codex_blake2b: "[computed or PLACEHOLDER]"

# IPFS Fallback (optional)
ipfs_fallback_url: "[Q10 answer or blank]"

# Authorized Signers (Ed25519 public key identifiers)
authorized_signers:
  [Q5 answers]

# Officer Contacts
cmo:
  name: "[Q6 name]"
  email: "[Q6 email]"

cio:
  name: "[Q7 name]"
  email: "[Q7 email]"

conductor:
  name: "[Q8 name]"
  email: "[Q8 email]"

# Plugin Metadata
plugin_version: "0.1.0"
last_updated: "[ISO 8601 timestamp]"
configured_by: "cold-start-interview"
```

### Step 4: Validate Written File

After writing:
1. Read back the written CLAUDE.md
2. Verify all required fields are present and non-empty (except optional `ipfs_fallback_url`)
3. Verify the file is valid YAML
4. Verify directory permissions: `~/.claude/plugins/config/claude-for-legal/5qln-constitutional-legal/` should be `drwx------` (0700)

If validation fails:
- Print: `ERROR: Written CLAUDE.md failed validation: [specific error]`
- Print: `Please re-run with --redo to correct.`
- HALT with exit code 1

### Step 5: Confirm Success

```
=====================================================
5QLN Constitutional-Legal Plugin Configured
=====================================================
Entity:         [entity_name]
Jurisdiction:   [jurisdiction]
Active Edition: [active_edition]
Default Tier:   [default_governance_tier]
CMO:            [cmo_name] <[cmo_email]>
CIO:            [cio_name] <[cio_email]>
Conductor:      [conductor_name] <[conductor_email]>
Codex URL:      [canonical_codex_url]
Codex SHA-256:  [canonical_codex_sha256 or PLACEHOLDER]
IPFS Fallback:  [ipfs_fallback_url or (none)]
-----------------------------------------------------
Configuration written to:
  ~/.claude/plugins/config/claude-for-legal/5qln-constitutional-legal/CLAUDE.md

Next steps:
  1. If hashes are placeholders, run: cold-start-interview --update-codex
  2. Run constitutional-analysis to test the plugin
  3. Review membrane-audit for compliance overview
=====================================================
```

## Re-Run Mode (`--redo`)

When invoked with `--redo` or when CLAUDE.md already exists:
1. Read the existing CLAUDE.md
2. For each interview question, display the current value as the default
3. The user can press Enter to keep the current value or type a new one
4. After the interview, write the updated CLAUDE.md
5. `--update-codex` can be combined: `--redo --update-codex` to re-interview AND refresh hashes

## Hash Update Mode (`--update-codex`)

When invoked with `--update-codex`:
1. Read existing CLAUDE.md
2. Fetch codex.txt from the canonical URL
3. Compute all three hashes
4. Update the hash fields in CLAUDE.md
5. Update the `last_updated` timestamp
6. Write the updated file
7. Print confirmation with new hashes

If the fetch fails:
- Print: `ERROR: Could not fetch Codex. Hash fields not updated.`
- HALT with exit code 1 — do not overwrite existing hashes with stale data

## Escalation Logic

| Condition | Action |
|-----------|--------|
| `--update-codex` with no existing CLAUDE.md | Error: explain that full interview is needed first |
| Network failure during hash fetch | Warning on first-run; error on `--update-codex` |
| Invalid user input | Re-prompt up to 3 times, then use default or skip |
| Write permission denied | HALT with file path and permission guidance |
| Validation fails after write | HALT with specific error, suggest `--redo` |
| `--redo` with no existing file | Fall back to first-run mode |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- If `--update-codex` fails to fetch, it HALTs — it does not leave stale hashes in place silently.
- If validation fails after writing, it HALTs and suggests `--redo`.
- The skill does not claim success when any step fails.

### 2. Scope Creep Check
- This skill ONLY writes CLAUDE.md. It does not create bylaws, modify entity documents, or interpret governance.
- The "What This Skill Does NOT Do" section lists 10 specific non-responsibilities.
- Private keys are never collected — only public key identifiers.

### 3. Trust Collapse Check
- Hashes are computed from fetched content, not trusted blindly.
- On fetch failure, placeholders are written (not fabricated hashes), forcing a later `--update-codex`.
- The skill does not trust user input for email format — it validates.
- The skill does not trust the file system — it validates the written file after creation.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | First-time users setting up the plugin; entity administrators. No prior 5QLN fluency required. |
| 2 | Work Shape | Addressed | Bounded Transactional — collects structured data via 10-question interview, writes a config file. |
| 3 | Delegation Threshold | Addressed | Decides what questions to ask and how to validate answers; defers ALL governance decisions to the user. |
| 4 | Input Requirements | Addressed | Minimum: user responses to interview questions. Optional: existing CLAUDE.md for --redo mode. On absent input, uses defaults or re-prompts. |
| 5 | Versioning/Ownership | Addressed | The written CLAUDE.md belongs to the entity that configured it. Output is entity property, not system output. |
| 6 | Confidence Bands | Addressed | No uncertainty bands — it is a structured data collection interview, not an analysis skill. |
| 7 | Failure Modes | Addressed | HALT on validation failure or write error. On network failure during hash fetch, writes PLACEHOLDER (does not fabricate hashes). |
| 8 | Scope Boundaries | Addressed | Does NOT create bylaws, make governance decisions, store private keys, or set up external legal infrastructure. See "What This Skill Does NOT Do". |
| 9 | Escalation Logic | Addressed | No human escalation for interview flow — invalid input triggers re-prompt (up to 3x). File/validation errors HALT with guidance. |
| 10 | Trust Surface | Addressed | Reads/writes local CLAUDE.md only. Fetches codex.txt via curl from user-specified URL. No external auth or API calls. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=30 days; freshness_category=procedural. Hash fetch is always fresh on --update-codex. |
| 12 | Schema | Addressed | Output: structured YAML CLAUDE.md file with all entity config fields. Confirmation summary printed on success. |
| 13 | Conflicts | Addressed | Complements codex-verify (writes hashes that codex-verify later reads) and all downstream skills (produces their input). No overlap.
