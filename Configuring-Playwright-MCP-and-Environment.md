# Configuring Playwright, MCP & Environment

This page explains the baseline configuration included in the reference repository and how to adapt it for your product.

---

## Playwright Configuration (`playwright.config.ts`)

The included [playwright.config.ts](https://github.com/FarligeFar/playwright-reference/blob/main/playwright.config.ts) gives you sensible defaults for both local development and CI:

| Setting | Value | Why |
|---|---|---|
| `testDir` | `'./tests'` | Keeps specs and Page Objects in one predictable root |
| `fullyParallel` | `true` | Encourages independent, order-agnostic tests |
| `forbidOnly` | `!!process.env.CI` | Prevents accidentally merging `test.only` |
| `retries` | `process.env.CI ? 2 : 0` | Surfaces flakes locally immediately; retries twice in CI |
| `workers` | `process.env.CI ? 1 : undefined` | Deterministic single-worker CI by default; parallel locally |
| `reporter` | `'html'` | Generates `playwright-report/index.html` |
| `use.baseURL` | `process.env.BASE_URL` | Loaded from `.env` locally or CI variables in GitHub Actions |
| `use.trace` | `'on-first-retry'` | Captures rich DOM/network/console traces without slowing passing runs |
| `use.video` | `'retain-on-failure'` | Saves video only when a test fails |
| `projects` | `chromium`, `firefox`, `webkit` | All three desktop browsers are pre-configured |

### Loading `.env` without extra dependencies
At the top of `playwright.config.ts`:

```ts
import { existsSync } from 'node:fs';

if (existsSync('.env')) {
  process.loadEnvFile('.env');
}
```

This uses Node's built-in `process.loadEnvFile` (available in Node.js 24), so no `dotenv` package is required. In CI, `.env` doesn't exist, so `existsSync('.env')` safely skips it and environment variables come from GitHub Actions.

---

## Environment Variables & Secrets

[.env.example](https://github.com/FarligeFar/playwright-reference/blob/main/.env.example) defines three standard placeholders:

- `BASE_URL` — target test environment URL (no trailing slash assumption; check your app's routes)
- `TEST_EMAIL` — dedicated non-production test account email
- `TEST_PASSWORD` — password for that test account

**Hygiene rules:**
- Use a dedicated test account with least-privilege access.
- Fail fast with a clear error message if a required env var is missing inside a test/setup file.
- Never hardcode real credentials in specs, Page Objects, fixtures, config, or bug reports.
- `.gitignore` already excludes `.env` and `/playwright/.auth/`.

---

## Configuring MCP Servers

The template includes `.vscode/mcp.json` for VS Code-compatible MCP workflows.

- **Playwright MCP (core requirement):** Uses `@playwright/mcp@latest` via `npx` so the assistant can open a real browser, inspect accessible roles/labels, and interact with your app.
- **Atlassian MCP (optional, included for spec-driven review):** Lets the assistant read Jira and Confluence directly instead of you copying requirements into chat.

### Why Atlassian MCP Is Included

Exploring the live app alone only tells you what the app *currently does* — not what it is *supposed to do*. With Atlassian MCP connected, reviewing the live app against specs and documentation becomes quick and direct: you can simply point the assistant at:

- a **Jira fix version** (to review every change scheduled for a release),
- a **Confluence space or page** (where product rules and feature definitions live), or
- a specific **Jira item / issue key** (holding the acceptance criteria for the feature under test).

That context feeds directly into **Step 1.3** of [PlayWrightVibeTestManual.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestManual.md) (*Check Coverage Against Requirements*), where the assistant checks **COVERAGE** (what wasn't explored yet) and **COMPLIANCE** (whether the live app matches or breaks each definition) — and later helps keep `Expected result` entries in your test matrix and bug reports grounded in the real specification.

If your team does not use Jira or Confluence, simply remove or disable the Atlassian MCP entry in `.vscode/mcp.json` and pass local markdown specs or another issue tracker instead.

---

## Adapting for Authenticated Apps (Storage State)

The reference does **not** ship a `tests/auth.setup.ts` or `tests/fixtures.ts` because authentication differs across products. When your product needs login reuse:

1. Create a `tests/auth.setup.ts` that signs in using `TEST_EMAIL` / `TEST_PASSWORD` and saves `playwright/.auth/user.json`.
2. Add a `setup` project in `playwright.config.ts` with `testMatch: /.*\.setup\.ts/`.
3. Configure authenticated browser projects to depend on `setup`, ignore `*.setup.ts`, and use `storageState: 'playwright/.auth/user.json'`.
4. Keep Login/Logout specs in an **unauthenticated** project so they don't inherit saved session state.
5. Never commit `playwright/.auth/`.

See Phase 8 of [PlayWrightVibeTestProcedure.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestProcedure.md#ci-baseline-and-product-setup) for full details.

---

**Next:** **[Running the Lifecycle](Running-the-Lifecycle)**
