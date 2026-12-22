# Running the Lifecycle

The repository contains two complementary guides. Knowing **which one to open** keeps day-to-day work simple.

---

## Procedure vs. Manual: When to Use Each

| Guide | Structure | Use it when… |
|---|---|---|
| **[PlayWrightVibeTestProcedure.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestProcedure.md)** | 8 phases (`Phase 1`–`Phase 8`) with generic numbered prompts | **Standing up a new product repo**, designing/updating skills, or revisiting the full lifecycle |
| **[PlayWrightVibeTestManual.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestManual.md)** | 6 parts (`Part 1`–`Part 6`) with exact copy-paste prompts, Done Checks, and Review Gates | **Testing one feature at a time** (repeatable day-to-day playbook) |

---

## How the 8 Phases Map to the 6-Part Manual

| Procedure Phase | Manual Part | Primary Output |
|---|---|---|
| **Phase 1:** Project Setup | One-time Prerequisite | Working Node 24, Playwright, MCP, `.env`, passing smoke test |
| **Phase 2:** Exploring the Object Under Test | **Part 1:** Exploring the Feature (Read-Only) | `playwrightvibetesting/exploration-notes/<FEATURE>-exploration-notes.md` |
| **Phase 3:** Creating & Testing Reusable Skills | Used across Parts 2–4 & refined in Step 3.2 | Validated `skills/*.md` rulebooks |
| **Phase 4:** Fundamentals & Critical Review (First Test) | **Part 3.2–3.3:** Critique & optional fail-proof check | Reviewed first spec & improved `skills/test-authoring.md` |
| **Phase 5:** Identifying & Designing Test Cases | **Part 2:** Test Matrixing (Design + Gap Review) | `playwrightvibetesting/test-cases/<FEATURE>-test-cases.md` |
| **Phase 6:** Writing the Test Suite | **Part 3:** Test Case Writing (Code + Run + Refine) | `tests/pages/<FEATURE>Page.ts`, `tests/fixtures.ts`, `tests/<spec>.spec.ts` |
| **Phase 7:** Test Runs, Flake Triage & Bug Reporting | **Part 4:** Failure Triage & Bug Reporting + **Part 5:** Full-Suite Execution | `bug-reports/BUG-<NNN>-<slug>.md`, `playwright-report/`, execution report |
| **Phase 8:** Stability, Maintenance & CI/CD | **Part 6:** CI Setup, Verification & Maintenance | Hardened `.github/workflows/playwright.yml` and green pipeline |

---

## Recommended Cadence for a New Product

1. **Day 1:** Complete Phase 1 (Quickstart) and pick your smallest meaningful feature.
2. **First feature:** Run **Parts 1 → 6** of the Manual strictly in order. Do not skip the Review Gates — the first feature teaches you where your app has quirks and what rules to tighten in `skills/test-authoring.md`.
3. **Subsequent features:** Repeat **Parts 1 → 4** per feature, adding Page Objects and wiring them into `tests/fixtures.ts`.
4. **Before a release / milestone:** Run **Part 5** (full suite + HTML report + test execution summary report).
5. **Ongoing:** Audit `test.fail()` markers periodically — when a real bug gets fixed in the product, Playwright will flag `"Expected to fail, but passed"` so you know to remove `test.fail()`.

---

**Next:** **[CI/CD Setup & Enabling Browsers](CI-CD-Setup-and-Enabling-Browsers)**
