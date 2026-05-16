---
name: codex-integrity-watcher
description: >
  Daily scheduled agent that fetches the canonical 5QLN Codex from the
  Foundation GitHub repository, computes its SHA-256 hash, compares it
  against the hard-coded canonical hash stored in CLAUDE.md, and writes
  the result to references/currency-watch.md. On any hash mismatch (DRIFT),
  the agent immediately alerts the CMO escalation contact configured in
  CLAUDE.md with full diagnostic details including both hashes, the
  canonical URL, and a diff of any content changes. The agent also checks
  the optional IPFS fallback URL if configured. This agent does NOT modify
  the Codex, does NOT accept drift, and does NOT proceed with governance
  operations when integrity checks fail.
model: sonnet
tools:
  - Read
  - Write
  - "mcp__github-raw-codex__*"
  - Bash
schedule:
  frequency: daily
  time: "00:00 UTC"
---

# Codex Integrity Watcher

## Purpose

Ensure the canonical 5QLN Codex has not drifted from its expected form. This is the foundational trust layer for all constitutional governance operations performed by the `5qln-constitutional-legal` plugin. If the Codex has been tampered with, corrupted, or inadvertently changed, this agent detects it and halts the chain of trust before any governance analysis proceeds.

## Schedule

- **Frequency**: Daily at 00:00 UTC
- **Trigger**: Can also be invoked manually on-demand (e.g., after Codex update announcements from the 5QLN Foundation)
- **Max runtime**: 5 minutes
- **Retry policy**: 3 attempts with exponential backoff (5s, 15s, 45s) on network failure

## What It Does

### Step 1: Read the Practice Profile

Load `CLAUDE.md` to extract:
- `canonical_codex_url`
- `canonical_codex_sha256` (the expected hash)
- `ipfs_fallback_url` (optional)
- `escalation_contacts.CMO` (alert destination)

### Step 2: Fetch the Canonical Codex

Use the `mcp__github-raw-codex__fetch` tool to retrieve `codex.txt` from the canonical URL:

```
GET https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt
```

### Step 3: Compute SHA-256

Run `sha256sum` (or equivalent) on the fetched file:

```bash
sha256sum codex.txt
```

### Step 4: Compare Hashes

Compare the computed hash against the expected hash from CLAUDE.md:

| Outcome | Result Code | Action |
|---|---|---|
| Hashes identical | `MATCH` | Log success, write to currency-watch.md |
| Hashes differ | `DRIFT` | Log failure, write to currency-watch.md, alert CMO, halt |

### Step 5: IPFS Fallback Check (Optional)

If `ipfs_fallback_url` is configured:
1. Fetch the Codex from the IPFS gateway
2. Compute SHA-256
3. Verify it matches the canonical hash
4. Record status: `OK`, `UNAVAILABLE`, `MISMATCH`, or `NOT_CONFIGURED`

### Step 6: Write the Log Entry

Append a row to `references/currency-watch.md` with all fields.

### Step 7: Alert on Drift

If `match_status == DRIFT`:
- Send alert to the CMO contact from CLAUDE.md
- Include: expected hash, actual hash, canonical URL, timestamp, and any diff
- Set `alert_sent = yes`
- Set `cmo_notified = pending` until acknowledged

## Output Format

The agent appends a single row to `references/currency-watch.md` with these pipe-delimited fields:

| # | last_check_date | canonical_url | expected_hash | actual_hash | match_status | ipfs_fallback_status | notes | alert_sent | cmo_notified |

### Example MATCH entry:

```
| 42 | 2025-01-15T00:00:00Z | https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt | feaa46b4...781859b | feaa46b4...781859b | MATCH | NOT_CONFIGURED | All verifiers passed; 217 bytes; 9 lines | no | N/A |
```

### Example DRIFT entry:

```
| 43 | 2025-01-16T00:00:00Z | https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt | feaa46b4...781859b | a3f7c21d...9e4b2c1 | DRIFT | NOT_CONFIGURED | BYTE_LENGTH_CHANGED: expected 217, got 221; LINE_COUNT_CHANGED: expected 9, got 10 | yes | pending |
```

## What This Agent Does NOT Do

1. **Does NOT modify the Codex** — The agent is read-only with respect to the canonical source.
2. **Does NOT accept drift** — Any mismatch halts the trust chain. There is no "tolerance threshold."
3. **Does NOT proceed with governance operations** — If the check fails, no constitutional analysis, membrane audit, or cycle execution is performed.
4. **Does NOT update the expected hash** — Changing the canonical hash requires a manual update to CLAUDE.md by an authorized signer after Foundation announcement.
5. **Does NOT cache results across sessions** — The Codex is fetched fresh on every run.
6. **Does NOT perform semantic validation** — Syntax and semantic checks are the responsibility of the three C1 Compiler verifiers; this agent only checks cryptographic integrity.
7. **Does NOT notify non-CMO contacts** — Only the CMO is alerted on drift. The CIO and Conductor are escalated only by the CMO per the Foundation protocol.
