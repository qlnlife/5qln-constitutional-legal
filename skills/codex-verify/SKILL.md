---
name: codex-verify
user-invocable: false
version: "0.1.0"
description: >
  The integrity gate. Fetches codex.txt from the canonical URL stored in CLAUDE.md, computes SHA-256, compares to the stored hash, runs the 10-point canonical form check, and either passes or refuses. Called by other skills before doing anything else. Never invoked directly by users.
argument-hint: ""
freshness:
  - source: "CLAUDE.md"
    purpose: "Read canonical_codex_url and canonical_codex_sha256 for verification"
    frequency: "Every invocation (live read)"
  - source: "codex.txt"
    purpose: "Fetch canonical Codex for hash verification and canonical form check"
    frequency: "Every invocation (live fetch)"
    stale-policy: "Always fetch fresh; never cache"
  - source: "IPFS fallback URL"
    purpose: "Offline resilience when canonical URL is unreachable"
    frequency: "On network failure only"
    stale-policy: "Accept if canonical URL fails"
allowed-tools:
  - mcp
  - Bash
  - Read
  - Write
---

# codex-verify

The integrity gate for the entire 5QLN constitutional-legal plugin. Every other skill in this plugin MUST invoke `codex-verify` as Step 0 and proceed ONLY on pass. This skill is never invoked directly by users — it is called automatically by other skills.

## What This Skill Does

1. Reads the local CLAUDE.md configuration file
2. Extracts the canonical Codex URL and expected SHA-256 hash
3. Fetches the canonical codex.txt from the upstream source
4. Runs a comprehensive 10-point canonical form verification
5. Returns either `PASS` (allowing the calling skill to proceed) or `HALT` (terminating the calling skill with a failure reason)

## What This Skill Does NOT Do

- Does NOT interpret Codex content — only verifies its integrity
- Does NOT modify CLAUDE.md or any configuration files
- Does NOT cache codex.txt between invocations — always fetches fresh
- Does NOT fall back to a stale cached copy — the IPFS fallback is a distinct URL, not a cache
- Does NOT continue on hash mismatch — always fail-closed (HALT on any failure)
- Does NOT sign or attest anything — pure verification only
- Does NOT verify the semantic meaning of the Codex — only its canonical form

## Delegation Threshold

This skill runs autonomously without human intervention. It has a binary output: `PASS` or `HALT`. There is no partial pass, no override mechanism, and no human override pathway at this stage. If `codex-verify` fails, the calling skill must stop.

## Step-by-Step Execution Protocol

### Step 0: Read CLAUDE.md

Read `~/.claude/plugins/config/claude-for-legal/5qln-constitutional-legal/CLAUDE.md`.

If the file does not exist:
- Print: `HALT — CLAUDE.md not found. Run cold-start-interview to configure the 5QLN plugin.`
- TERMINATE with exit code 1

### Step 1: Extract Canonical References

Parse CLAUDE.md and extract:
- `canonical_codex_url` — the HTTPS URL to fetch codex.txt
- `canonical_codex_sha256` — the expected SHA-256 hash (64 hex characters)
- `canonical_codex_sha512` — the expected SHA-512 hash (128 hex characters)
- `canonical_codex_blake2b` — the expected BLAKE2b-512 hash (128 hex characters)
- `ipfs_fallback_url` — optional fallback URL for offline resilience

If any required field (`canonical_codex_url`, `canonical_codex_sha256`) is missing or malformed:
- Print: `HALT — CLAUDE.md missing required canonical references. Re-run cold-start-interview.`
- TERMINATE with exit code 1

### Step 2: Fetch codex.txt

Fetch codex.txt from `canonical_codex_url` using `curl -sSL --max-time 30`.

Save the fetched content to a temporary file and compute its SHA-256 hash using `sha256sum`.

### Step 3: Run the 10-Point Canonical Form Check

Execute all 10 checks in sequence. Any single check failure triggers HALT.

**Check 1 — File Size**
Verify the fetched file is exactly 217 bytes.
```bash
stat -c%s /tmp/codex.txt
```
If not 217 bytes: `HALT — Check 1 FAILED: File size is [N] bytes, expected 217.`

**Check 2 — No Byte-Order Mark (BOM)**
Verify the file does not begin with a UTF-8 BOM (`EF BB BF`).
```bash
head -c3 /tmp/codex.txt | xxd -p
```
If BOM detected: `HALT — Check 2 FAILED: Byte-order mark detected.`

**Check 3 — Unix-Style Line Endings Only (LF, no CR)**
Verify no carriage return characters (`\r`, hex `0D`) are present.
```bash
grep -Pq '\r' /tmp/codex.txt
```
If `\r` found: `HALT — Check 3 FAILED: File contains CR (DOS-style line endings).`

**Check 4 — Exactly One Trailing Newline**
Verify the file ends with exactly one `\n` (LF) and not multiple trailing newlines.
```bash
tail -c2 /tmp/codex.txt | xxd -p
```
Expected: `0a` as the final byte, with the penultimate byte not being `0a`.
If multiple trailing newlines or no trailing newline: `HALT — Check 4 FAILED: Trailing newline count != 1.`

**Check 5 — Exactly Nine Content Lines**
Count the non-empty content lines (excluding the final empty trailing-newline).
```bash
grep -c '^' /tmp/codex.txt
```
Expected: exactly 9 lines.
If not 9: `HALT — Check 5 FAILED: Expected 9 content lines, got [N].`

**Check 6 — SHA-256 Hash Match**
Compare the computed SHA-256 of the fetched file against `canonical_codex_sha256` from CLAUDE.md using constant-time comparison.
```bash
sha256sum /tmp/codex.txt
```
Use a constant-time comparison function to prevent timing attacks. Do NOT use string equality (`==`).
If mismatch: `HALT — Check 6 FAILED: SHA-256 mismatch. Expected [stored], got [actual].`

**Check 7 — SHA-512 Hash Match**
Compare the computed SHA-512 against `canonical_codex_sha512` from CLAUDE.md using constant-time comparison.
```bash
sha512sum /tmp/codex.txt
```
If mismatch: `HALT — Check 7 FAILED: SHA-512 mismatch. Expected [stored], got [actual].`

**Check 8 — BLAKE2b-512 Hash Match**
Compare the computed BLAKE2b-512 against `canonical_codex_blake2b` from CLAUDE.md using constant-time comparison.
```bash
b2sum -l 512 /tmp/codex.txt
```
If mismatch: `HALT — Check 8 FAILED: BLAKE2b-512 mismatch. Expected [stored], got [actual].`

**Check 9 — Constant-Time Hash Comparison**
Verify that all hash comparisons in Checks 6–8 were performed using a constant-time comparison algorithm (e.g., `hmac.compare_digest` in Python, `crypto.timingSafeEqual` in Node.js, or an explicit byte-by-byte comparison with fixed execution time).
If any comparison used non-constant-time string equality: `HALT — Check 9 FAILED: Non-constant-time hash comparison detected. Vulnerable to timing attacks.`

**Check 10 — Unicode Symbol Integrity**
Verify all Unicode symbols in the Codex use the correct codepoints:
- `≡` (IDENTICAL TO) — U+2261
- `⋂` (N-ARY INTERSECTION) — U+22C2
- `∞` (INFINITY) — U+221E
- `∅` (EMPTY SET) — U+2205
- `∇` (NABLA) — U+2207
- `∩` (INTERSECTION) — U+2229
- `|` (VERTICAL BAR separator) — U+007C
- `→` (RIGHTWARDS ARROW) — U+2192
- `?` (QUESTION MARK) — U+003F
- `=` (EQUALS SIGN) — U+003D
- `(` `)` (PARENTHESES) — U+0028, U+0029
```bash
# Check for expected Unicode codepoints
grep -Pox '[\x{2261}\x{22C2}\x{221E}\x{2205}\x{2207}\x{2229}\x{007C}\x{2192}\x{003F}\x{003D}\x{0028}\x{0029}\x{03B1}\x{03C6}\x{03C9}\x{03B4}\x{03B5}\x{0027}\x{0020}\x{0A}\x{005F}]+' /tmp/codex.txt
```
If any symbol uses an incorrect codepoint or a visually similar but different character: `HALT — Check 10 FAILED: Unicode integrity violation detected.`

### Step 4: On Pass — Return Canonical Verification Result

If all 10 checks pass:
```
CONSTITUTIONAL — canonical form verified [SHA-256: feaa46b4...1859b]
All 10 checks passed. Codex is in canonical form.
```
Return exit code 0. The calling skill may now proceed.

### Step 5: On Drift — Halt with Detailed Report

If any check fails (hash mismatch, size mismatch, Unicode violation, etc.):
```
DRIFT DETECTED — operation halted.
=====================================================
Expected SHA-256: [stored hash from CLAUDE.md]
Actual SHA-256:   [computed hash]
Failed check:     [check number and description]
=====================================================
The canonical Codex has drifted from the expected form.
This could indicate:
  - An upstream update not yet reflected in CLAUDE.md
  - A corrupted download
  - A man-in-the-middle attack
  - An unauthorized modification

ACTION REQUIRED: Run cold-start-interview with --update-codex
                 to refresh the canonical hash, OR investigate
                 the source of the drift.
```
TERMINATE with exit code 1. The calling skill must NOT proceed.

### Step 6: On Network Failure — Attempt IPFS Fallback

If the fetch in Step 2 fails (network timeout, DNS failure, HTTP error):
1. Check if `ipfs_fallback_url` is defined in CLAUDE.md
2. If defined, attempt to fetch from the IPFS fallback URL with `curl -sSL --max-time 45`
3. If IPFS fetch succeeds, continue with Step 3 (10-point check) using the IPFS-retrieved content
4. If IPFS also fails:
```
NETWORK FAILURE — canonical source unreachable.
Primary URL:  [canonical_codex_url] — [error reason]
Fallback URL: [ipfs_fallback_url] — [error reason]
=====================================================
Operation halted (fail-closed policy).
Both canonical and fallback sources are unreachable.
This skill cannot verify Codex integrity without network access.

ACTION REQUIRED: Restore network connectivity, or provide the
                 Codex file manually with a verified hash.
```
TERMINATE with exit code 1.

## Reference Verifiers

For independent verification, canonical verifier implementations are available in the foundation repository:

- **Python verifier**: `https://github.com/qlnlife/5qln-foundation/blob/codex-v1/verifiers/verify_python.py`
- **Node.js verifier**: `https://github.com/qlnlife/5qln-foundation/blob/codex-v1/verifiers/verify_node.mjs`
- **Rust verifier**: `https://github.com/qlnlife/5qln-foundation/blob/codex-v1/verifiers/verify_rust.rs`

These verifiers perform the same 10-point canonical form check and can be run independently to confirm results.

## Escalation Logic

| Condition | Action |
|-----------|--------|
| CLAUDE.md missing | Print `cold-start-interview` suggestion, HALT |
| Required fields missing in CLAUDE.md | Print `cold-start-interview --redo` suggestion, HALT |
| Network failure (both URLs) | HALT with fail-closed policy |
| Any check 1–10 fails | HALT with detailed drift report |
| All checks pass | Return PASS, exit 0 |

## Legal Failure Mode Checks

### 1. Silent Proceed Check
- This skill **never** continues on failure. Every failure path terminates with HALT and exit code 1.
- The calling skill MUST check the return code. If it does not, that is a failure in the calling skill, not in `codex-verify`.

### 2. Scope Creep Check
- This skill only verifies canonical form. It does not interpret, analyze, or act on Codex content.
- No modifications to any file are performed.
- The "What This Skill Does NOT Do" section explicitly bounds the scope.

### 3. Trust Collapse Check
- This skill does not trust the fetched content — it verifies it against independently stored hashes.
- The hashes in CLAUDE.md are treated as the ground truth; the fetched content is the variable under test.
- Constant-time comparison prevents timing side-channel attacks.
- Multiple hash algorithms (SHA-256, SHA-512, BLAKE2b-512) provide defense-in-depth.
- The IPFS fallback URL is read from CLAUDE.md, not hardcoded, so the trust chain remains consistent.

---

## Legal Skill Design Framework

This section scores the skill against the 13-parameter framework used by `/legal-builder-hub:skills-qa`.

| # | Parameter | Score | Notes |
|---|-----------|-------|-------|
| 1 | Audience | Addressed | System-level integrity gate; no direct user. Other skills depend on it as Step 0. |
| 2 | Work Shape | Addressed | Pattern-Matched Review — binary pass/fail against canonical form (10-point check). |
| 3 | Delegation Threshold | Addressed | Decides "proceed or halt" for all downstream skills; defers ALL substantive governance analysis to calling skills. |
| 4 | Input Requirements | Addressed | Requires CLAUDE.md with canonical_codex_url and canonical_codex_sha256; HALTS if absent or malformed. |
| 5 | Versioning/Ownership | Addressed | Output is a verification status, not a governance record. No named owner — it is a pure function. |
| 6 | Confidence Bands | Addressed | Binary — CONSTITUTIONAL or DRIFT DETECTED or NETWORK FAILURE. No intermediate states. |
| 7 | Failure Modes | Addressed | Always fail-closed: HALT on any failure (hash mismatch, network failure, malformed input). |
| 8 | Scope Boundaries | Addressed | Does NOT interpret Codex content, modify files, cache codex.txt, or continue on mismatch. See "What This Skill Does NOT Do". |
| 9 | Escalation Logic | Addressed | No human escalation — all failures terminate the calling skill via HALT with exit code 1. |
| 10 | Trust Surface | Addressed | Reads CLAUDE.md (local); fetches codex.txt via curl (HTTPS/IPFS). No external auth. Uses constant-time hash comparison. |
| 11 | Freshness | Addressed | last_verified=2026-05-16; freshness_window=1 day; freshness_category=regulatory; verified_against=canonical_codex_url. Always fetches fresh, never caches. |
| 12 | Schema | Addressed | Output: `CONSTITUTIONAL — canonical form verified [hash]` (exit 0) or `DRIFT DETECTED`/`NETWORK FAILURE` (exit 1). Structured failure report on HALT. |
| 13 | Conflicts | Addressed | No overlap with other skills. codex-verify is a prerequisite for all downstream skills; it produces no analysis that could conflict.
