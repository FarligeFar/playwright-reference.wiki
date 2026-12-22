# Adopter Quickstart (Day 1)

This guide takes you from zero to a working local Playwright + MCP setup in your own product test repository.

---

## Prerequisites

- **Node.js 24** (recommended for parity with `.github/workflows/playwright.yml` and built-in `process.loadEnvFile`)
- **Git** and a new repository for your product's Playwright tests
- **An AI-capable editor or assistant with MCP support** (for example, VS Code with `.vscode/mcp.json`)
- **A reachable test environment** (`BASE_URL`) and dedicated test credentials if your product requires login

> **Windows PowerShell tip:** If execution policy blocks `npm` or `npx`, use `npm.cmd` and `npx.cmd`.

---

## Step 1 — Copy the Reference Files

Copy the template files into your new product test repository, **including** hidden config folders:
- `.github/`
- `.vscode/`
- `.env.example` and `.gitignore`
- `playwright.config.ts`, `package.json`, `package-lock.json`
- `playwrightvibetesting/`
- `skills/`
- `tests/` (including `tests/smoke.spec.ts` and `tests/pages/`)
- `bug-reports/`
- `README.md`

**Do NOT copy:**
- `.git/`
- `node_modules/`
- `playwright-report/` or `test-results/`
- `.playwright-mcp/` or `debug.log`
- `.env` or any local authentication state (`playwright/.auth/`)

---

## Step 2 — Install Dependencies & Verify Browser Setup

Run inside your new product repository:

```bash
npm ci
npx playwright install chromium   # on Linux, add --with-deps
npx playwright test --project=chromium
```

Expected result: the single test in [tests/smoke.spec.ts](https://github.com/FarligeFar/playwright-reference/blob/main/tests/smoke.spec.ts) passes (`browser renders and interacts with a local page`).

> This smoke test sets inline HTML with `page.setContent(...)` — it verifies Playwright and Chromium work, **not** your product or `BASE_URL`.

---

## Step 3 — Configure `.env`

Copy `.env.example` to `.env` (which is git-ignored):

```bash
cp .env.example .env
```

Replace the placeholder values with your product test environment:

```dotenv
BASE_URL=https://your-test-env.example.com
TEST_EMAIL=qa-bot@example.com
TEST_PASSWORD=replace-with-test-password
```

Never commit `.env`, real credentials, or saved browser storage state.

---

## Step 4 — Verify Playwright MCP

Open `.vscode/mcp.json` (or your editor's MCP settings) and confirm:
- The Playwright MCP server (`@playwright/mcp@latest`) is enabled.
- Any optional MCP server entries you don't use are removed or updated for your environment.

Quick sanity check in your AI chat:
> *"Open `<APP_URL>` in the Playwright MCP browser and report the page title."*

---

## Step 5 — Run Your First Feature Loop

Once your smoke test passes and Playwright MCP can open your app:
1. Skim **[Running the Lifecycle](Running-the-Lifecycle)** to see how the Procedure and Manual work together.
2. Pick **one small, well-understood feature** (such as `Login` or a core search/form flow).
3. Start at **Part 1** of [PlayWrightVibeTestManual.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestManual.md) and pass each review gate in order.

---

**Next:** **[Configuring Playwright, MCP & Environment](Configuring-Playwright-MCP-and-Environment)**
