# CHANGELOG v14 — AAO Methodology v2.5

**Version:** v2.5
**Date:** 2026-10-31
**Spec version:** v2.4 → v2.5

---

## Summary

v2.5 addresses a quality gap in multi-model orchestration: Builders were effectively verifying their own work, and a Builder under pressure to produce a passing result can reach "green" by weakening the test, swallowing the error, or widening scope rather than fixing the logic. Prior versions had no structural protection for tests once written, no bounded definition of a review cycle (so fix-and-retry loops could run indefinitely), no rule for what happens when the same failure repeats, and no controlled way for lessons learned in review to become standing rules. Section 28 introduces a separate-agent review loop with operator-gated rounds, a hash-locked test contract, explicit termination rules, and an operator-versioned Learned Rules Bank in a new `REVIEW.md` file.

---

## What's New

- **§28 Review Loop & Quality Gate** — new normative section (28.1–28.10)
- **`REVIEW.md`** — new quality enforcement rules file: HIGH failures (Test Alteration, Silent Failure Swallowing, Security Leaks), MEDIUM anti-patterns (Code Duplication, Orthogonal Changes, Over-Engineering), review scope rules, Learned Rules Bank, governance position
- **Test Immutability Contract** (§28.4) — Reviewer locks approved failing tests by SHA-256 hash; any later change is an automatic HIGH failure
- **Operator-gated round protocol** (§28.5) — every round needs explicit `APPROVED`; Sprint Mode: 1 round (FAIL → immediate escalation); default: rounds numbered cumulatively, Pivot fires after Round 3 FAIL, rounds 4–5 follow Pivot each gated, Round 5 absolute hard stop; verdict block differentiates PASS (loop complete) from FAIL (awaiting APPROVED)
- **Duplicate Stop** (§28.7.1) — identical failure in two consecutive rounds freezes the loop and raises an operator question
- **Pivot protocol** (§28.7.2) — 3 failing rounds trigger an Architect-produced new Phase 1; on `APPROVED` prior work discarded and Builder resumes as Round 4 (cumulative); on `REVISE` Architect re-issues; on `DENIED` loop ends and escalates
- **Learned Rules Bank** (§28.8, `REVIEW.md` §4) — agents propose, operator approves, rules versioned with RULE-IDs; seed rules RULE-001 and RULE-002
- **Session telemetry fields** (§28.9) — `review_rounds`, `pivot_fired`, `rule_hits`

---

## Conflicts Resolved

1. **Autonomous Operation ("proceed without asking on logical next steps")** — a fix-and-retry cycle could be treated as a routine next step. §28.5: every review round is a gated step requiring explicit operator `APPROVED`.
2. **Sprint Mode ("stop after each named task")** — did not define whether retry cycles inside a task counted. §28.5: in Sprint Mode the loop is capped at 1 round.
3. **TDD rule ("write the failing test first")** — required the test to exist but did not protect it afterwards. §28.4: the approved test is hash-locked; any change is an automatic HIGH failure.
4. **Watchdog Protocol (§23 — Tier 1 or 2 reviews Tier 3 output)** — permitted the reviewing model to also correct the output. §28.3: the Reviewer returns a verdict only and MUST NOT write or fix code.
5. **Single-model orchestration in practice** — one model could play Builder and Reviewer in the same context. §28.3: roles MUST be separate, real agent calls.
6. **Opus/Architect "consult" usage** — the Architect could be called ad hoc during failures. §28.3 / §28.7.2: the Architect is invoked in the loop only when the 3-Round Pivot fires.
7. **Bug-before-fix logging rule** — applied to reported bugs but not to regressions found mid-loop. §28.6: any regression found in a round needs a tracking entry before the next round.
8. **Self-improving governance (§23 telemetry-driven evolution)** — could be read as allowing agents to refine rules. §28.8: agents may only propose; the operator approves every Learned Rule; agents MUST NOT self-amend `REVIEW.md`.
9. **Full-codebase review on every cycle** — earlier verification passes re-audited everything, inflating cost and noise. `REVIEW.md` §3.1: from Round 2 onward the Reviewer audits only the latest fix-cycle diff.
10. **Precedence of quality rules** — no stated order between a project rule file and AAO governance. §28.2 / `REVIEW.md` §5: `REVIEW.md` is subordinate to CLAUDE.md and SPECIFICATION.md; AAO wins every conflict.

---

## New Value Added

1. **Bounded loops** — explicit round caps and a Round 5 hard stop replace open-ended retry.
2. **Repeat-failure detection** — Duplicate Stop freezes the loop when the same failure recurs, instead of spending more rounds on it.
3. **Approach reset** — the Pivot protocol distinguishes "wrong approach" from "incomplete fix" and forces a fresh interpretation.
4. **Bug-class reporting** — failures are labelled by pattern (e.g. "Silent Failure Swallowing"), so the Builder fixes the pattern globally rather than one instance.
5. **Lean Builder context** — the Builder receives only applicable RULE-IDs, not the full rule file.
6. **Measurable review quality** — `review_rounds`, `pivot_fired`, and `rule_hits` make loop behaviour visible in session telemetry and drive rule retirement or addition.

---

## Files Changed

| File | Change |
|---|---|
| `SPECIFICATION.md` | §28 added; version v2.4 → v2.5 |
| `REVIEW.md` | Created — quality enforcement rules |
| `CHANGELOG_v14.md` | This file |
| `README.md` | Quality Gate section added |

---

*AAO Methodology v2.5 | Donald Moskaluk | AtMyBoat.com | 2026-10-31*
