# CI/CD Setup & Enabling Browsers

The template ships with a ready-to-adapt GitHub Actions workflow at [.github/workflows/playwright.yml](https://github.com/FarligeFar/playwright-reference/blob/main/.github/workflows/playwright.yml).

---

## How the Baseline Workflow Works

- **Triggers:** `pull_request` and `workflow_dispatch` (manual runs).
- **Branch filter:** The `test` job only runs when:
  - triggered manually (`workflow_dispatch`), **or**
  - a `pull_request` targets the repository's **default branch**.
  - Pull requests targeting other branches still appear as **skipped** workflow runs.
- **Permissions:** `contents: read` (least privilege).
- **Runtime:** `ubuntu-latest`, **Node.js 24** with npm cache, 30-minute timeout.
- **Install & execute:** `npm ci` → `npx playwright install --with-deps chromium` → `npx playwright test --project=chromium`.
- **Artifacts (uploaded with `if: always()`, 7-day retention):**
  - `playwright-report` (`playwright-report/`, warns if missing)
  - `test-results` (`test-results/`, ignored if missing)

> Note: `playwright.yml` does **not** currently trigger on direct `push`. To enforce tests before merging, configure GitHub branch protection or a ruleset to require the **Playwright** check and block direct pushes.

---

## GitHub Settings Checklist (Variables vs. Secrets)

Repository variables and secrets are **not** copied when creating a repo from a template. Configure them under **Settings → Secrets and variables → Actions**:

| Name | Type | Required? | Purpose |
|---|---|---|---|
| `BASE_URL` | **Variable** (`vars.BASE_URL`) | Required for product tests | Test environment URL passed to `playwright.config.ts` |
| `TEST_EMAIL` | **Secret** (`secrets.TEST_EMAIL`) | Only if app requires login | Dedicated non-production test account email |
| `TEST_PASSWORD` | **Secret** (`secrets.TEST_PASSWORD`) | Only if app requires login | Dedicated non-production test account password |

> **Security note on fork PRs:** Repository secrets are not exposed to pull requests from forks. Never use `pull_request_target` to run untrusted code with secrets. Agree on a trusted-run policy for authenticated tests.

> **Artifact note:** Reports, traces, and videos can contain sensitive application data (emails, tokens, customer records). Review repository access and retention before sharing artifacts.

---

## Enabling Firefox and WebKit

Both **Firefox** and **WebKit** are already configured in [playwright.config.ts](https://github.com/FarligeFar/playwright-reference/blob/main/playwright.config.ts) (`firefox` and `webkit` projects) and ready to enable in CI.

In `.github/workflows/playwright.yml`:

1. **Install the additional browsers** (and Linux system deps):
   ```yaml
   # Install all configured browsers (Chromium, Firefox, WebKit):
   - run: npx playwright install --with-deps
   ```
   *(Or pick specific ones, e.g. `npx playwright install --with-deps chromium firefox`.)*
2. **Run them in the test step:**
   - Remove `--project=chromium` to run all projects configured in `playwright.config.ts`:
     ```yaml
     - name: Run Playwright tests
       run: npx playwright test
     ```
   - Or run a subset explicitly, e.g. `--project=chromium --project=webkit`.

Consider starting with Chromium on every PR for fast feedback, then adding Firefox/WebKit either on PRs or on a nightly `schedule` if runtime grows.

---

## Verifying the Pipeline (Part 6 of the Manual)

Never assume CI works because tests pass locally:
1. Run the tests locally first.
2. Push your workflow change and confirm the GitHub Actions run succeeds and uploads `playwright-report`.
3. Create a temporary branch with a **controlled failing test**, confirm the job fails **and** uploads `playwright-report` + `test-results` (trace/video), then remove the test.
4. Confirm branch protection / ruleset requires the Playwright check if tests must block merging.

---

**Next:** **[Human Review Gates & Quality Philosophy](Human-Review-Gates-and-Quality-Philosophy)**
