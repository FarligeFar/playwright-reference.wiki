# Maintaining & Customizing the Reference

This page is for stewards of `playwright-reference` itself and teams maintaining their own adopted copy.

---

## Keeping the Reference Repository Clean

Because teams copy this repository directly as a starting point, keep it **product-agnostic**:
- **Never commit** product-specific URLs, credentials, exploration notes, test matrices, Page Objects, product specs, bug reports, or authentication state.
- **Never commit** generated artifacts (`playwright-report/`, `test-results/`, `.playwright-mcp/`, `debug.log`).
- Keep `tests/smoke.spec.ts` self-contained (no dependency on `BASE_URL` or external sites).
- Keep `.env.example` limited to safe placeholder values.

---

## Evolving Your Adopted Product Repository

When you adopt this template into a product repo, treat the reference docs as **living files**:
- **During Step 3.2 (Critique):** Whenever a spec review catches a class of problem (brittle locator, race condition, oversized POM, hardcoded test data), add a rule to `skills/test-authoring.md` rather than only patching one file.
- **During CI reviews:** Keep `.github/workflows/playwright.yml` aligned with your suite's browsers, app startup steps, and security requirements.
- **Periodic `test.fail()` audit:** Check tracked known-bug tests regularly and remove `test.fail()` once product fixes land.

---

## Syncing Improvements Back (and Forth)

A simple low-friction pattern for multi-team adoption:
1. **Product → Reference:** When a team discovers a *general, product-agnostic* improvement (a better `skills/` rule, a sharper prompt, a CI hardening tip), port just that generalized change back to `playwright-reference`.
2. **Reference → Product:** Periodically diff `skills/`, `playwrightvibetesting/`, and `.github/workflows/playwright.yml` against the latest `playwright-reference` commit and pull in improvements you want.

---

## Contribution Checklist for `playwright-reference`

Before merging changes to the reference repo:
- [ ] Does the change stay **generic** (no product names, private URLs, or secrets)?
- [ ] Are links in `README.md`, `PlayWrightVibeTestProcedure.md`, `PlayWrightVibeTestManual.md`, and this Wiki still accurate?
- [ ] Do local smoke tests still pass (`npm ci && npx playwright test --project=chromium`)?
- [ ] Does the GitHub Actions workflow still pass on a pull request to the default branch?
- [ ] If a skill or workflow behavior changed, are the corresponding Wiki pages updated to match?

---

Back to **[Home](Home)**.
