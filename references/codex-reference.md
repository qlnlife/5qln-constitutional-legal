# Codex Reference — 5QLN Constitutional Legal Plugin

> **File**: `references/codex-reference.md`  
> **Plugin**: `5qln-constitutional-legal` v0.1.0  
> **Maintainer**: 5QLN Foundation <amihai@qln.life>

---

## Canonical Source

The canonical Codex is a single text file maintained by the 5QLN Foundation. It is the ground truth for all plugin operations. The plugin fetches this file at invocation time and verifies its integrity before proceeding.

| Field | Value |
|---|---|
| **Canonical URL** | `https://raw.githubusercontent.com/qlnlife/5qln-foundation/codex-v1/codex/codex.txt` |
| **Canonical SHA-256** | `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b` |
| **Content Length** | 217 bytes (9 lines) |

---

## Verifier Implementations

Three independent verifier implementations are maintained in the 5QLN Foundation repository. All three must pass the C1 Compiler validation suite before a Codex version is accepted as canonical.

### Python Verifier

- **Path in repo**: `tools/python/verify_codex.py`
- **Language**: Python 3.10+
- **Validation coverage**: Syntax (10/10), Semantic (9/9), Unicode drift (7/7)
- **Entry point**: `python tools/python/verify_codex.py --codex codex.txt`

### Node.js Verifier

- **Path in repo**: `tools/node/verify-codex.mjs`
- **Language**: ECMAScript Module (Node.js 18+)
- **Validation coverage**: Syntax (10/10), Semantic (9/9), Unicode drift (7/7)
- **Entry point**: `node tools/node/verify-codex.mjs --codex codex.txt`

### Rust Verifier

- **Path in repo**: `tools/rust/`
- **Language**: Rust 2021 edition
- **Validation coverage**: Syntax (10/10), Semantic (9/9), Unicode drift (7/7)
- **Entry point**: `cargo run --manifest-path tools/rust/Cargo.toml -- --codex codex.txt`

### Cross-Verifier Agreement Protocol

All three verifiers must produce identical output for a Codex to be accepted. Disagreement between any two triggers a full `DRIFT` alert and halts plugin execution until the 5QLN Foundation publishes a clarifying amendment.

---

## 10-Point Canonical Form Check

The C1 Compiler applies a 10-point syntax check on every Codex load. The check validates structural integrity without embedding the Codex text:

1. **Line count**: Exactly 9 content lines (line 9 is the terminal state row)
2. **Byte length**: Exactly 217 bytes including the single trailing newline
3. **Encoding**: UTF-8, no BOM, Unix-style LF line endings only
4. **Line ending discipline**: Exactly one trailing newline; no CRLF
5. **Hash verification — SHA-256**: Must match `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b`
6. **Hash verification — SHA-512**: Must match canonical SHA-512
7. **Hash verification — BLAKE2b-512**: Must match canonical BLAKE2b-512
8. **Constant-time comparison**: Hash comparison uses constant-time algorithm to prevent timing attacks
9. **Unicode symbol integrity**: All 5QLN symbols must use correct codepoints (no ASCII approximations)
10. **Structural validation**: Each line follows its defined grammatical pattern (membrane law, cycle, phase equations, completion rule, corruption codes)

The 10-point check is implemented independently in three languages (Python, Node.js, Rust). All three must agree for the Codex to pass verification.

---

## Drift Vector Reference (CANONICAL_FORM.md)

The 5QLN Foundation's `CANONICAL_FORM.md` document defines 14 drift vectors that the C1 Compiler monitors:

| # | Vector | Description | Severity |
|---|---|---|---|
| 1 | Line insertion/deletion | Any change to the 9-line structure | CRITICAL |
| 2 | Byte length change | Deviation from 217 bytes | CRITICAL |
| 3 | Symbol substitution | Replacement of canonical Unicode symbols | CRITICAL |
| 4 | ASCII downgrade | Unicode symbols rendered as ASCII approximations | CRITICAL |
| 5 | Whitespace drift | Changes to tab spacing between terminal row elements | HIGH |
| 6 | Line ending change | LF vs CRLF inconsistency | HIGH |
| 7 | Encoding drift | UTF-8 BOM or non-UTF-8 encoding detected | HIGH |
| 8 | Comment injection | Any extraneous text added | HIGH |
| 9 | Case alteration | Changes to uppercase/lowercase of canonical tokens | MEDIUM |
| 10 | Punctuation drift | Changes to brackets, arrows, or delimiters | MEDIUM |
| 11 | Trailing whitespace | Extra spaces at end of lines | LOW |
| 12 | Leading whitespace | Indentation changes | LOW |
| 13 | Empty line addition | Blank lines inserted | LOW |
| 14 | File metadata drift | Timestamp or version header comments | LOW |

---

## Unicode Symbol Registry

| Symbol | Code Point | Name | 5QLN Usage |
|---|---|---|---|
| `≡` | U+2261 | Identical To | Equivalence assertion in governance definition |
| `⋂` | U+22C2 | N-ary Intersection | Human-AI query overlap |
| `∞` | U+221E | Infinity | Cycle origin (`∞0`) and continuation (`∞0'`) |
| `∅` | U+2205 | Empty Set | Terminal void state (`V∅`) |
| `∇` | U+2207 | Nabla | Gradient direction for process flow |
| `∩` | U+2229 | Intersection | Legal-governance boundary overlap |

---

## Version History

| Version | Date | SHA-256 | Status | Notes |
|---|---|---|---|---|
| codex-v1 | TBD | `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b` | **ACTIVE** | Initial canonical form; 9 lines, 217 bytes |
| codex-v2 | Future | TBD | Planned | Reserved for future governance amendments |

> **Note**: The plugin always fetches `codex-v1` from the canonical URL. When a v2 is published, the Foundation will announce a migration window and this reference document will be updated.

---

## Related Resources

- **Foundation repository**: https://github.com/qlnlife/5qln-foundation
- **Foundation website**: https://www.5qln.com
- **Plugin maintainer**: 5QLN Foundation <amihai@qln.life>
