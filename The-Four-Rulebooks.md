# The Four Rulebooks (`skills/`)

Rather than repeating quality constraints in every chat prompt, this repository stores **four reusable, enforceable rulebooks** in [skills/](https://github.com/FarligeFar/playwright-reference/tree/main/skills). Each skill defines inputs, a strict process, required output format, and a mandatory self-check.

---

## At a Glance

| Rulebook | When it's used | Primary output |
|---|---|---|
| **[test-case-design.md](https://github.com/FarligeFar/playwright-reference/blob/main/skills/test-case-design.md)** | Part 2 (Test Matrixing) | Structured `POS` / `NEG` / `EDGE` + Regression matrix |
| **[test-authoring.md](https://github.com/FarligeFar/playwright-reference/blob/main/skills/test-authoring.md)** | Part 3 (Test Case Writing) | Light Page Objects, fixtures, and isolated TypeScript specs |
| **[flake-triage.md](https://github.com/FarligeFar/playwright-reference/blob/main/skills/flake-triage.md)** | Part 4 & CI failure triage | Evidence-backed `REAL BUG` / `FLAKY TEST` / `UNDETERMINED` verdict |
| **[bug-reporting.md](https://github.com/FarligeFar/playwright-reference/blob/main/skills/bug-reporting.md)** | Part 4 (Bug Reporting) | Developer-ready `bug-reports/BUG-<NNN>-<slug>.md` |

---

## 1. `test-case-design.md` — Design Before Coding

- **Inputs:** The target feature name and its `Flows / Selectors / Surprises` section from exploration notes. If notes are missing, the AI **must stop** and ask for exploration first.
- **Required categories:** Every feature gets **Positive** (`POS`), **Negative** (`NEG`), and **Edge** (`EDGE`) cases.
- **Case format:** Strict fields — `ID` (`<FEATURE>-<CATEGORY>-<NN>`), behavioral `Title`, `Preconditions`, numbered `Steps`, and observable `Expected result` (describing how the app *should* behave).
- **Known bugs:** Every *Surprise* becomes a `[KNOWN BUG]` regression candidate listed in a separate table.
- **Guardrail:** Produces **design only** — no test code written until reviewed.

---

## 2. `test-authoring.md` — Clean, Isolated Playwright Code

The most detailed rulebook in the repo. Key invariants:
- **Locator priority:** `getByRole` → `getByLabel` → `getByPlaceholder` → `getByText` → `getByTestId`.
- **No brittle selectors:** Bans CSS/XPath structural chains, `.locator('..')`, bare `.first()`/`.last()` on `getByText`, and inline locators in specs.
- **Real outcome assertions:** Web-first assertions (`toBeVisible`, `toHaveText`, `toHaveValue`, `toHaveURL`), waiting for real loaded anchors before `toHaveCount(0)` or `allTextContents()`. Known bugs use `test.fail()` / `@known-bug` — never bent assertions.
- **Structure & fixtures:** One spec per feature area; light Page Objects in `tests/pages/` (~200-line ceiling, no assertions); shared setup and Page Objects exposed through `tests/fixtures.ts`.
- **Isolation:** Fully parallel, order-agnostic, no `test.describe.serial`.
- **Secrets:** Always from `process.env.TEST_EMAIL` / `process.env.TEST_PASSWORD` (fail fast if missing).
- **Forbidden:** No `waitForTimeout()`, no `networkidle` data-readiness anchors, no `test.only`, no `.catch(() => {})`, no hardcoded secrets.

---

## 3. `flake-triage.md` — Separate Bugs from Flakes

Works through a fixed 5-step checklist before reaching any verdict:
1. **Consistency:** Re-run with `--repeat-each=10 --workers=1` (or ask user approval) plus parallel vs. solo runs. Report pass/fail counts.
2. **Cause:** App behaving wrong vs. test at fault (timing, locator, isolation, stale data).
3. **Evidence (trace):** Inspect `trace.zip` via `npx playwright show-trace` and quote what the snapshot/network/console showed.
4. **Classification:** State `REAL BUG`, `FLAKY TEST`, or `UNDETERMINED` with confidence and evidence.
5. **Recommendation:**
   - `REAL BUG` → invoke `bug-reporting.md`; do not hide the failure.
   - `FLAKY TEST` → name the **specific root-cause fix**; do not file a bug and never "fix" by adding retries or longer timeouts.

---

## 4. `bug-reporting.md` — Developer-Ready Reports

Produces one report per distinct product defect with a strict section order:
- **Title** (behavioral: *what the user does + what goes wrong*)
- **Environment** (app version, browser/version, URL, test ID)
- **Steps to reproduce** (numbered, exact, one action per step)
- **Expected result** & **Actual result** (**always separate fields**)
- **Severity** (`Critical` / `High` / `Medium` / `Low` + one-line justification)
- **Evidence** (`trace.zip` path, screenshot/video, console/network errors — **never secrets**)
- **Mandatory self-check:** *"Could a developer reproduce this from the steps alone?"*

---

## Growing Your Own Rulebooks

Teams adopting this repo commonly add product-specific rules over time:
- Refining `skills/test-authoring.md` during **Step 3.2** (every time a code review finds a recurring mistake).
- Adding new rulebooks (for example, `accessibility-checks.md` or `api-seeding.md`) following the same *Inputs → Process → Output Format → Self-check* pattern. See Phase 3 of [PlayWrightVibeTestProcedure.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestProcedure.md#phase-3-creating--testing-reusable-skills).

---

**Next:** **[Worked Example: One Feature End-to-End](Worked-Example-End-to-End)**
