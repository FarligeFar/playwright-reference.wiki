# How the Pieces Fit Together

`playwright-reference` is intentionally small. Every file and folder plays a specific role in the prompt-driven workflow.

---

## Architecture Overview

```text
  ┌──────────────────────────┐       drives live app       ┌───────────────────┐
  │  AI Assistant + Editor   │ ──────────────────────────► │  Product Under    │
  │  (via .vscode/mcp.json)  │ ◄────────────────────────── │  Test (BASE_URL)  │
  └────────────┬─────────────┘       DOM / snapshots       └───────────────────┘
               │
               │ reads prompts & rules from
               ▼
  ┌────────────────────────────────────────────────────────────────────────────┐
  │  playwrightvibetesting/  (Procedure & Manual)                              │
  │  skills/                 (4 enforceable rulebooks)                         │
  └────────────┬───────────────────────────────────────────────────────────────┘
               │
               │ produces artifacts per feature
               ▼
  ┌────────────────────────────────────────────────────────────────────────────┐
  │  exploration-notes/  →  test-cases/  →  tests/pages/ + tests/*.spec.ts     │
  │                                      →  bug-reports/BUG-*.md               │
  └────────────┬───────────────────────────────────────────────────────────────┘
               │
               │ executed by
               ▼
  ┌────────────────────────────────────────────────────────────────────────────┐
  │  playwright.config.ts  (local + .env)                                      │
  │  .github/workflows/playwright.yml  (GitHub Actions CI + artifacts)         │
  └────────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Map

| Path | What it is |
|---|---|
| `README.md` | Entry point: prerequisites, repo overview, quickstart, and CI summary |
| `playwright.config.ts` | Playwright config for `chromium`, `firefox`, `webkit`; loads `.env` via `process.loadEnvFile('.env')` |
| `package.json` / `package-lock.json` | Dependencies (`@playwright/test`, `@types/node`) and locked install for `npm ci` |
| `.env.example` | Placeholder template for `BASE_URL`, `TEST_EMAIL`, `TEST_PASSWORD` |
| `.gitignore` | Ignores `node_modules/`, `.env`, reports, traces, caches, and `playwright/.auth/` |
| `.vscode/mcp.json` | MCP server configuration for VS Code |
| `.github/workflows/playwright.yml` | Baseline GitHub Actions workflow (Chromium, Node 24, artifact uploads) |
| `tests/smoke.spec.ts` | Self-contained smoke test verifying browser setup only |
| `tests/pages/` | Empty placeholder for Page Objects (`<FEATURE>Page.ts`) |
| `playwrightvibetesting/PlayWrightVibeTestProcedure.md` | End-to-end 8-phase lifecycle and generic prompts |
| `playwrightvibetesting/PlayWrightVibeTestManual.md` | Feature-by-feature 6-part playbook with done checks & review gates |
| `playwrightvibetesting/exploration-notes/` | Empty placeholder for `<FEATURE>-exploration-notes.md` |
| `playwrightvibetesting/test-cases/` | Empty placeholder for `<FEATURE>-test-cases.md` |
| `skills/test-case-design.md` | Rulebook for Positive / Negative / Edge / Regression test matrices |
| `skills/test-authoring.md` | Rulebook for locators, assertions, POMs, fixtures, isolation, secrets |
| `skills/flake-triage.md` | Rulebook for classifying failures as `REAL BUG` vs. `FLAKY TEST` |
| `skills/bug-reporting.md` | Rulebook for developer-ready bug reports with trace evidence |
| `bug-reports/` | Empty placeholder (`.gitkeep`) for `BUG-<NNN>-<slug>.md` |

---

## Template vs. Product vs. Never Copy

| Category | Examples | Guidance |
|---|---|---|
| **Included in template** | Procedure, manual, 4 `skills/` rulebooks, `playwright.config.ts`, `smoke.spec.ts`, CI workflow, `.env.example`, `.vscode/mcp.json` | Copy these into your new product test repository |
| **Created per product** | Requirements links, `exploration-notes/`, `test-cases/`, `tests/pages/`, `tests/fixtures.ts`, `tests/*.setup.ts`, product specs, `bug-reports/`, CI variables & secrets | Generate as needed using the prompts; tailor to your app |
| **Never copy or commit** | `.git/`, `node_modules/`, `playwright-report/`, `test-results/`, `.playwright-mcp/`, `debug.log`, `.env`, `playwright/.auth/` | Local caches, secrets, or session state |

---

## Naming Conventions

Consistent names make it easy for both humans and the AI assistant to locate related files:

- **Exploration notes:** `playwrightvibetesting/exploration-notes/<FEATURE>-exploration-notes.md`
- **Test matrix:** `playwrightvibetesting/test-cases/<FEATURE>-test-cases.md`
- **Page Object:** `tests/pages/<FEATURE>Page.ts` (or `<FEATURE>Modal.ts` for extracted modals/sub-flows)
- **Spec file:** `tests/<SPEC_NAME>.spec.ts` (or `tests/<module>/<spec>.spec.ts` for large modules)
- **Bug reports:** `bug-reports/BUG-<NNN>-<slug>.md`

---

**Next:** **[Adopter Quickstart (Day 1)](Adopter-Quickstart)**
