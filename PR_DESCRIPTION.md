# Submit `5qln-constitutional-legal` to `external_plugins/`

## What this plugin is and why it belongs in `external_plugins/`

The `5qln-constitutional-legal` plugin is the **first third-party constitutional governance plugin** for the claude-for-legal ecosystem. It integrates the [5QLN Foundation](https://www.5qln.com) constitutional governance framework — a published, codified, and cryptographically verified system for human-AI entity governance — directly into Anthropic's legal AI platform.

The plugin provides **structured human-AI governance membrane analysis** capabilities that complement existing practice-area plugins (litigation, contracts, IP, etc.) with governance-specific tooling:

- **Constitutional analysis** — Walks governance questions through the S→G→Q→P→V 5-phase cycle, anchoring each phase to the verified 9-line Codex
- **Membrane auditing** — Validates K-side/∞0 separation and checks compliance against the five hard prohibitions on AI systems defined in Membrane Protocol P.L.4
- **Corruption detection** — Performs D1 delta analysis to identify L1 (Closing), L2 (Generating), L3 (Claiming), L4 (Performing), and V∅ (Incomplete) corruption patterns
- **Edition cross-reference** — Compares provisions between the Human Edition and AI/OS Edition with Schedule C mirroring
- **Cycle attestation** — Prepares Tier-B sealed records (`B''`) for Conductor signature with full hash lineage
- **Dispute routing** — Routes disputes through the graduated escalation framework: internal resolution → CMO/CIO mediation → Conductor arbitration → Delaware Court of Chancery

This plugin belongs in `external_plugins/` because:

1. It is **built and maintained by the 5QLN Foundation**, not Anthropic — fitting the third-party external plugin model
2. It introduces a **novel governance category** not covered by existing plugins
3. It implements a **cryptographic integrity chain** (fetch-don't-bundle, SHA-256 verification, fail-closed policy) that serves as a reference implementation for trust-sensitive plugins
4. It has **passed full validation** by the C1 Compiler (26/26 checks) and includes a three-language verifier suite

---

## The integrity chain architecture in plain English

The plugin implements a **fetch-don't-bundle** integrity pattern that ensures every analysis is anchored to the authentic, current, and untampered 5QLN Codex:

1. **Fetch-don't-bundle** — The plugin never ships or embeds a copy of the Codex. At every invocation, it fetches the Codex from the canonical GitHub URL (`https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt`).

2. **SHA-256 verification on every invocation** — After fetching, the `codex-verify` gate computes SHA-256, SHA-512, and BLAKE2b-512 digests of the downloaded content and compares them against the canonical hashes. If any hash does not match, the skill halts immediately.

3. **Fail-closed policy** — If verification fails for any reason, the skill terminates with a clear error message. There is no "proceed anyway" option, no cached fallback, and no bypass mode. This is a legal trust boundary — the plugin does not guess about constitutional text.

4. **IPFS fallback** — If the primary GitHub URL is unreachable, the plugin automatically attempts to fetch via IPFS. If both fail, it halts with `NETWORK FAILURE — canonical source unreachable. Operation halted.`

5. **Three independent verifiers** — The plugin includes verifier implementations in three languages (Python via `hashlib`, Rust via `ring`/`blake2`, Node.js via `crypto`/`blakejs`) that all produce identical digests for the canonical Codex, confirming cross-platform integrity.

The integrity chain: **Canonical Codex → SHA-256 hash → verifier → compiler → your governance analysis.**

Every sealed `B''` artifact contains the hash of the Codex version under which it was executed, creating an immutable, auditable lineage chain that survives Codex version updates.

---

## The validation story (C1 Compiler results)

The 5QLN Codex has undergone rigorous validation by the C1 Compiler, a purpose-built tool that checks syntactic correctness, semantic coherence, and Unicode symbol integrity of the 9-line constitutional instrument.

### C1 Compiler Results

| Check Category | Tests Run | Tests Passed | Status |
|----------------|-----------|--------------|--------|
| **Syntax** | 10 | **10** | ✅ PASS |
| **Semantic** | 9 | **9** | ✅ PASS |
| **Unicode Drift** | 7 | **7** | ✅ PASS |

**Overall: 26/26 checks passed.**

### Syntax Checks (10/10)

Validates that the Codex conforms to the 5QLN grammar rules: correct operator placement, valid symbol sequences, proper nesting depth, balanced parentheses/braces, correct arrow notation, valid phase identifiers, proper prime notation, correct line count, and valid separator usage.

### Semantic Checks (9/9)

Validates that each line carries the intended constitutional meaning: H/A identity assertion, S→G→Q→P→V cycle integrity, S uncertainty declaration, G set equality, Q domain intersection, P gradient definition, V membrane transformation, No-V clause enforcement, and L1-L4+V∅ corruption taxonomy.

### Unicode Drift Checks (7/7)

Validates that every Unicode symbol uses the correct codepoint — including the critical distinction between `⋂` (U+22C2, N-ARY INTERSECTION, Line 5) and `∩` (U+2229, BINARY INTERSECTION, Line 7), the `∅` (U+2205, EMPTY SET) in V∅, and the ASCII apostrophe `'` (U+0027) throughout.

### Three-Language Verifier Suite

| Language | Primary Library | Secondary Library | Algorithms Verified |
|----------|----------------|-------------------|---------------------|
| Python | `hashlib` | — | SHA-256, SHA-512, BLAKE2b-512 |
| Rust | `ring` | `blake2` | SHA-256, SHA-512, Blake2b512 |
| Node.js | `crypto` | `blakejs` | SHA-256, SHA-512, BLAKE2b-512 |

All three implementations produce identical canonical digests, confirming that the SHA-256 `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b` is the unambiguous cryptographic identity of the Codex.

---

## The skill inventory with slash commands

### User-Invocable Skills (7)

| # | Skill | Slash Command | Description |
|---|-------|---------------|-------------|
| 1 | **cold-start-interview** | `/5qln-constitutional-legal:cold-start-interview` | Guided interview to configure entity name, jurisdiction, canonical vs. custom fork, authorized signers, CMO/CIO/Conductor contacts, and governance tier. Produces a filled `CLAUDE.md` practice profile that survives plugin updates. |
| 2 | **constitutional-analysis** | `/5qln-constitutional-legal:constitutional-analysis` | Walks a governance question through the full S→G→Q→P→V 5-phase cycle, anchoring each phase to the verified Codex and producing a structured analysis report with phase-by-phase reasoning. |
| 3 | **membrane-audit** | `/5qln-constitutional-legal:membrane-audit` | Checks K-side/∞0 separation and validates compliance against the Membrane Protocol P.L.4's five hard prohibitions on AI systems. Produces a membrane integrity report with pass/fail status for each prohibition. |
| 4 | **corruption-detect** | `/5qln-constitutional-legal:corruption-detect` | Executes D1 delta analysis to detect L1 (Closing), L2 (Generating), L3 (Claiming), L4 (Performing), and V∅ (Incomplete) corruption patterns within governance artifacts. Identifies specific lines and suggests remediation. |
| 5 | **edition-cross-ref** | `/5qln-constitutional-legal:edition-cross-ref` | Compares provisions between the Human Edition and AI/OS Edition of the Codex, including Schedule C mirroring, highlighting deltas, alignment gaps, and edition-specific annotations. |
| 6 | **cycle-attestation** | `/5qln-constitutional-legal:cycle-attestation` | Prepares a Tier-B sealed record (`B''`) for Conductor signature, containing the verified cycle execution log, hash lineage, attestation statement, and timestamp. |
| 7 | **dispute-route** | `/5qln-constitutional-legal:dispute-route` | Routes governance disputes through the graduated escalation framework: internal resolution → CMO mediation → CIO mediation → Conductor arbitration → Delaware Court of Chancery (V.L.6(f)). |

### Internal (Non-User-Invocable) Skills (1)

| Skill | Description |
|-------|-------------|
| **codex-verify** | Integrity gate that fetches and verifies the canonical Codex. Runs the 10-point canonical form check (exact byte count, no BOM, Unix line endings, trailing newline, 9 content lines, SHA-256/SHA-512/BLAKE2b-512 hash match, constant-time comparison, Unicode symbol integrity). Halts all downstream skills if verification fails. |

---

## Links

| Resource | URL |
|----------|-----|
| **5QLN Foundation Repository** | https://github.com/qlnlife/5qln-foundation |
| **5QLN Foundation Site** | https://www.5qln.com |
| **Plugin Page** | https://www.5qln.com/5qln-x-claude-for-legal-constitutional-plugin/ |
| **Canonical Codex** | https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt |
| **Canonical SHA-256** | `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b` |
| **Support Contact** | amihai@qln.life |

---

## marketplace.json Registration

This PR includes a registration block at `.claude-plugin/marketplace.json` inside the plugin directory. The content of that file must be added to the `plugins` array in the **root** `.claude-plugin/marketplace.json` of this repository — it should NOT be committed as a standalone file inside the plugin directory.

---

## Note

This plugin is **built and maintained by the 5QLN Foundation**, not Anthropic. The 5QLN Foundation constitutional framework, the 9-line Codex, the Membrane Protocol, the C1 Compiler, the governance cycle (S→G→Q→P→V), the corruption taxonomy (L1–L4, V∅), the dual-edition system, and all associated governance instruments are products of the 5QLN Foundation. Anthropic's claude-for-legal ecosystem provides the plugin platform; the content, integrity guarantees, and governance semantics are the responsibility of the 5QLN Foundation.

---

## ⚠️ LEGAL DISCLAIMER

**Every output produced by this plugin is a draft for attorney review.** It is not legal advice, not a legal conclusion, and not a substitute for advice from a licensed attorney. This plugin does not file documents with any court or regulatory body; does not create attorney-client relationships or privilege; and does not replace the judgment of a licensed attorney. You should always consult with qualified legal counsel before making governance decisions or executing legal instruments.

The 5QLN Foundation constitutional framework and this plugin are governance analysis tools. They do not constitute legal advice and are not a substitute for the judgment of a licensed attorney. No output from this plugin should be relied upon as a legal conclusion without independent review by qualified counsel.

---

*Plugin version: 0.1.0*  
*Submitted by: 5QLN Foundation <amihai@qln.life>*  
*Plugin ID: `5qln-constitutional-legal@claude-for-legal`*
