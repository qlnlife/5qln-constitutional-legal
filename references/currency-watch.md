# Currency Watch — Codex Integrity Daily Log

> **File**: `references/currency-watch.md`  
> **Plugin**: `5qln-constitutional-legal` v0.1.0  
> **Maintainer**: 5QLN Foundation <amihai@qln.life>  
> **Written by**: `codex-integrity-watcher` agent (daily scheduled run)

---

## Field Definitions

| Field | Description |
|---|---|
| `last_check_date` | ISO 8601 timestamp of the verification run (UTC) |
| `canonical_url` | URL from which the Codex was fetched |
| `expected_hash` | SHA-256 hash stored in CLAUDE.md (canonical) |
| `actual_hash` | SHA-256 hash computed from the fetched file |
| `match_status` | `MATCH` if hashes are identical; `DRIFT` if they differ |
| `ipfs_fallback_status` | `OK` / `UNAVAILABLE` / `NOT_CONFIGURED` / `MISMATCH` |
| `notes` | Free-text field for additional observations (verifier output, latency, errors) |
| `alert_sent` | `yes` if a drift alert was dispatched to the CMO; `no` otherwise |
| `cmo_notified` | `yes` if the CMO contact acknowledged receipt; `no` / `pending` / `N/A` |

---

## Log Entries

| # | last_check_date | canonical_url | expected_hash | actual_hash | match_status | ipfs_fallback_status | notes | alert_sent | cmo_notified |
|---|---|---|---|---|---|---|---|---|---|
