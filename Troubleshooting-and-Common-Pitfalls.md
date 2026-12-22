# Troubleshooting & Common Pitfalls

A quick lookup for issues adopters run into most often during setup, authoring, and CI.

---

## Local Setup Issues

| Symptom | Likely cause | Fix |
|---|---|---|
| `process.loadEnvFile is not a function` | Running an older Node.js version | Upgrade to **Node.js 24** (`node --version`) to match CI |
| PowerShell blocks `npm` or `npx` | Windows script execution policy | Run `npm.cmd` and `npx.cmd` instead |
| Browser executable doesn't exist | Browsers not installed locally | Run `npx playwright install chromium` (and `firefox` / `webkit` separately if needed) |
| Missing system libraries on Linux | OS deps not installed with browser | Run `npx playwright install --with-deps chromium` |
| Playwright MCP fails to start or connect | Node/npx path issue, missing Chromium, or stale MCP config | Verify `@playwright/mcp@latest` in `.vscode/mcp.json`, ensure Chromium is installed, and reload the editor window |
| `smoke.spec.ts` passes, but product tests fail on `goto('/login')` | `BASE_URL` missing or `.env` not created | Copy `.env.example` to `.env` and set `BASE_URL` |

---

## Workflow & AI-Authoring Pitfalls

| Pitfall | How to spot it | Fix |
|---|---|---|
| AI guesses selectors without opening the app | Locators don't match actual labels/roles on the page | Stop and re-run **Part 1** with Playwright MCP; require `exploration-notes/<FEATURE>-exploration-notes.md` first |
| Flaky `toHaveCount(0)` or empty `allTextContents()` | Assertion runs while loading indicator or empty-state flash is visible | Wait for a real loaded anchor element (or loading spinner disappearance) first |
| AI adds `waitForTimeout()` or bumps retries | Hardcoded sleeps in spec or Page Object | Reject at the Review Gate, replace with web-first assertions, and reinforce `skills/test-authoring.md` |
| AI bends assertion to match a bug | Test passes even though app behavior is wrong | Assert the **correct** behavior and mark with `test.fail()` + bug comment |
| Duplicate-text strict-mode violation | Same text appears in both a toast and a dashboard panel | Scope the locator to its container/landmark instead of adding `.first()` / `.last()` |
| Tests pass alone, fail in parallel | Shared mutable state or order dependency | Move setup into isolated fixtures (`tests/fixtures.ts`) or use unique test data per test |
| `"Expected to fail, but passed"` | A tracked product bug was fixed | Confirm the fix is real, remove `test.fail()`, and close/update the bug report |

---

## CI (GitHub Actions) Issues

| Symptom | Likely cause | Fix |
|---|---|---|
| PR shows a **skipped** Playwright check | PR targets a branch other than the repo's default branch | Expected by design in `.github/workflows/playwright.yml`; trigger manually via `workflow_dispatch` if needed |
| `BASE_URL` is undefined in CI | Set as a **secret** or forgotten after copying template | Add `BASE_URL` under **Settings → Secrets and variables → Actions → Variables** (`vars.BASE_URL`) |
| `TEST_EMAIL` / `TEST_PASSWORD` empty on fork PR | GitHub blocks secrets on untrusted fork PRs | Expected security behavior; never use `pull_request_target` with untrusted code |
| Firefox or WebKit project fails in CI | Only Chromium is installed by default | Update `.github/workflows/playwright.yml` to install the extra browsers with `--with-deps` |
| Test passes locally, fails in CI | Timing/CPU difference, Linux font/rendering, or missing runner network access | Download `test-results` artifact and inspect `trace.zip` via `npx playwright show-trace` (see Step 6.4 of the Manual) |
| No `playwright-report` artifact uploaded | Install step failed before Playwright ran | Check the `npm ci` / `playwright install` step logs first |

---

**Next:** **[FAQ & Glossary](FAQ-and-Glossary)**
