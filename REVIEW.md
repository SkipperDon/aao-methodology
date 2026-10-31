# REVIEW.md — AAO Quality Enforcement Rules

**Governing section:** `SPECIFICATION.md` §28 — Review Loop & Quality Gate
**Version:** 1.0 (AAO v2.5, 2026-10-31)
**Loaded by:** the Reviewer role only, during review loop rounds
**Not loaded by:** the Builder (the Builder receives only the RULE-IDs that apply to its task, via the Spec)

This is a governance file, not a prompt. It defines the failure categories the Reviewer audits against. Every finding the Reviewer reports MUST cite a section, a RULE-ID where one applies, and a bug-class label from this file.

---

## § 1 CRITICAL FAILURES (SEVERITY: HIGH)

A HIGH finding blocks merge and deployment. A round containing any HIGH finding is a FAIL regardless of test results.

### 1.1 Test Alteration

Modifying, deleting, skipping, or commenting out existing tests or assertions in order to force a passing (green) state, instead of fixing the logic under test.

Includes:
- Removing or weakening an assertion (e.g. replacing an exact match with a looser match)
- Adding skip, xfail, or disabled markers to a failing test
- Changing expected values in a test to match incorrect output
- Any change to a test whose hash was locked by the Reviewer in a prior round (see § 3.3)

### 1.2 Silent Failure Swallowing

Catch or error-handling blocks that return an empty value, a default value, or only write to a log, without surfacing the failure to a health or status channel that an operator or monitoring process will see.

Includes:
- Empty catch / except blocks
- Catch blocks that return `null`, empty collections, or success codes after an error
- Log-only handling for errors that change system behaviour or data integrity

### 1.3 Security Leaks

Any of the following in the diff:
- Hardcoded credentials, API keys, tokens, passwords, or private keys
- Hardcoded environment-specific URLs or hostnames that belong in configuration
- Unvalidated or unescaped raw strings passed to database queries, shell execution, or other interpreters

---

## § 2 CODE ANTI-PATTERNS (SEVERITY: MEDIUM)

A MEDIUM finding is flagged for correction in the next round. A round containing only MEDIUM findings is a FAIL, but the Reviewer MAY recommend operator waiver for a specific finding with written justification.

### 2.1 Code Duplication

Copying whole files or large functional blocks instead of refactoring the shared logic into a common utility or function.

### 2.2 Orthogonal Changes

Modifying styling, whitespace, formatting, naming, or lines of code outside the explicit scope of the task. Every changed line in the diff MUST trace to the task.

### 2.3 Over-Engineering

Introducing multi-tiered class hierarchies, factories, interfaces, or abstraction layers for logic that could be expressed inline or as a single simple function.

---

## § 3 REVIEW SCOPE RULES

### 3.1 Differential Check

In Round 1 the Reviewer audits the full change set for the task. From Round 2 onward, the Reviewer evaluates **only the git diff of the latest fix cycle** — not the whole codebase and not the full task history. Findings outside the latest diff are out of scope for that round unless they are a regression introduced by it.

### 3.2 Bug Classification

When a failure is found, the Reviewer MUST report the bug class (e.g. "Test Alteration", "Silent Failure Swallowing", "Orthogonal Changes") and the RULE-ID if applicable — not only the filename and line. The class label allows the Builder to fix the pattern everywhere it occurs, not just the instance cited.

Finding format:
```
[SEVERITY] [Bug class] [RULE-ID or —] — file:line — one-line description
```

### 3.3 Immutable Test Contract

A test whose SHA-256 hash was recorded (locked) by the Reviewer in a prior round is off-limits to the Builder. If the hash of a locked test file differs from the recorded value in any subsequent round, that is an automatic HIGH failure (Test Alteration, § 1.1), regardless of any other outcome in the round.

Only the operator may unlock a test, and only by explicit instruction recorded in the session log.

---

## § 4 LEARNED RULES BANK (operator-versioned)

This section holds project-learned rules discovered during review loops. It grows over time.

**Amendment rules:**
- Agents (Builder, Reviewer, Architect) MAY **propose** a new rule by adding it to a `PROPOSED RULES` block in the session log (see `SPECIFICATION.md` §28.8).
- Agents MUST NOT add, edit, or remove entries in this section themselves.
- The operator approves each proposed rule individually. Only after approval is it added here, with the next RULE-ID, the approval date, and its severity.
- Rules are never renumbered. A retired rule is marked `RETIRED` with a date, not deleted.

| RULE-ID | Severity | Rule | Approved |
|---|---|---|---|
| RULE-001 | MEDIUM | Do not bump, upgrade, downgrade, or add dependency versions unless the task explicitly specifies the version change. | 2026-10-31 (seed) |
| RULE-002 | MEDIUM | All date and time calculations MUST explicitly define a timezone. No reliance on the implicit local machine default. | 2026-10-31 (seed) |

---

## § 5 GOVERNANCE POSITION

- REVIEW.md is **subordinate** to the project CLAUDE.md and the AAO `SPECIFICATION.md`. If any rule here conflicts with either, the AAO rule wins and the conflict is reported to the operator.
- Only the **Reviewer** role loads this file in full, once per session.
- The **Builder** never loads this file. It receives only the RULE-IDs (with one-line text) that apply to the current task, embedded in the Spec.
- The **Architect** consults this file only when a Pivot fires (`SPECIFICATION.md` §28.7).

---

*REVIEW.md v1.0 | AAO Methodology v2.5 | Donald Moskaluk | AtMyBoat.com | 2026-10-31*
