# Human Review Gates & Quality Philosophy

AI assistants are fast at drafting prose and Playwright code — and surprisingly good at sounding confident when something is subtly wrong. The central design choice of `playwright-reference` is that **every phase stops at a human review gate**.

---

## Core Principles

1. **Observe before designing.** Never ask an AI to design test cases before exploring the real UI via Playwright MCP.
2. **Assert what *should* happen, never what the buggy app does.** Known bugs are marked `test.fail()` (or `@known-bug`) with a link to the bug report.
3. **Fix the rulebook, not just the file.** When you catch a recurring weakness in generated code, update `skills/test-authoring.md` so future tests don't repeat it.
4. **Evidence over guesses.** Every failure triage reads the Playwright trace (`trace.zip`) and separates `REAL BUG` from `FLAKY TEST` before acting.
5. **Never mask failures.** Do not hide flakes with `waitForTimeout()`, extra retries, `.catch(() => {})`, or weakened assertions.

---

## The Review Gates Across the Workflow

| Stage | What the AI produces | What **you** verify at the gate |
|---|---|---|
| **Part 1 — Exploration** | Step-by-step log + `Flows / Selectors / Surprises` notes | Tested **empty & invalid** inputs (not just happy path); real surprises captured; false alarms re-checked in the browser |
| **Part 2 — Test Matrix** | `POS`, `NEG`, `EDGE`, and `Regression candidates` tables | Expected results reflect **correct** behavior; every Surprise has a `[KNOWN BUG]` case; domain-specific edge cases aren't missing |
| **Part 3 — Authoring** | Page Object, fixture wiring, spec, and run output | Locators only in Page Objects; no inline selectors or hardcoded secrets; no sleeps; real outcome assertions; rulebook diff applied when weaknesses appear |
| **Part 3.3 — Fail-Proof Check** *(optional)* | Temporarily inverted assertion goes RED, then reverted to GREEN | Critical tests genuinely detect regressions (not false greens) |
| **Part 4 — Triage & Bug Reports** | Trace-backed classification + `BUG-<NNN>-<slug>.md` | *"Could a developer reproduce this from the steps alone?"*; `Expected` and `Actual` separated; `Severity` justified; `trace.zip` path included |
| **Part 5 — Suite Report** | HTML report + execution summary markdown | **0 unexpected failures**; observed counts match run output; `test.skip()` entries have valid reasons |
| **Part 6 — CI** | Adapted workflow + pipeline verification | Safe secret/fork handling; real app readiness check; failure artifacts confirmed on a controlled failing run |

---

## Red Flags to Watch For When Reviewing AI-Written Tests

If you spot any of these in a diff, **stop and send it back with a rule update**:

- **False-green assertions:** *"page did not crash"*, `expect(true).toBe(true)`, or asserting on static copy that never changes.
- **Bending assertions to match a bug:** writing `expect(total).toBe('0.00')` when the app forgot to calculate tax, instead of asserting the true total and marking `test.fail()`.
- **Fragile selectors:** CSS structural chains (`div > div:nth-child(3) > span`), XPath, raw attribute selectors, or bare `.first()` / `.last()` on `getByText`.
- **Premature empty-state assertions:** asserting `toHaveCount(0)` before real data has finished loading.
- **Hardcoded waits & silence:** `waitForTimeout()`, `waitForLoadState('networkidle')` as a data anchor, or `.catch(() => {})`.
- **Shared mutable state:** tests that only pass in file order, or `test.describe.serial` used to chain tests.
- **Secrets or demo IDs in code:** hardcoded passwords, tokens, or brittle environment-specific record IDs.

---

## The Compounding Payoff

The first feature you test takes the most human review because you are teaching the repository's `skills/` about your product's quirks. By feature 3 or 4, the AI reads your refined rulebooks automatically and produces cleaner Page Objects, stronger negative/edge cases, and sharper bug reports on the first pass.

---

**Next:** **[The Four Rulebooks (`skills/`)](The-Four-Rulebooks)**
