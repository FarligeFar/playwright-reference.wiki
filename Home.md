# Playwright Reference Wiki

Welcome to the Wiki for **[playwright-reference](https://github.com/FarligeFar/playwright-reference)** — a reusable, prompt-driven starting point for building Playwright end-to-end tests with an AI assistant, **Playwright MCP**, and **human review gates**.

## Why Use This?

Most AI-generated UI tests fail for the same reasons: guessed selectors, weak assertions, missing edge cases, and flaky waits. This reference gives you a repeatable way to go from **zero to a trustworthy, CI-ready Playwright suite** without trading away quality:

- **Faster setup:** Pre-configured Playwright, Node.js 24, `.env` loading, smoke test, and GitHub Actions CI baseline ready to copy into any product repo.
- **Grounded in the real app:** Playwright MCP drives the live UI first so test design and selectors come from observed behavior — not guesswork.
- **Consistent standards:** Four reusable rulebooks (`skills/`) enforce clean Page Objects, web-first assertions, isolated tests, evidence-based flake triage, and developer-ready bug reports.
- **AI speed with human judgment:** Built-in review gates keep humans in control at every stage so known bugs stay visible (`test.fail()`) instead of being hidden.

> **How this Wiki relates to the repository:** The canonical prompts, step-by-step checklists, and enforceable rulebooks live in the repository so they evolve alongside the code. This Wiki explains the **why**, the **mental model**, **onboarding paths**, a **worked example**, and **troubleshooting**.

---

## Choose Your Path

### I want to adopt this template in my product repo
1. Start with **[Adopter Quickstart (Day 1)](Adopter-Quickstart)**.
2. Set up your tools in **[Configuring Playwright, MCP & Environment](Configuring-Playwright-MCP-and-Environment)**.
3. Follow **[Running the Lifecycle](Running-the-Lifecycle)** to move from exploration to specs and reports.
4. Wire up automation with **[CI/CD Setup & Enabling Browsers](CI-CD-Setup-and-Enabling-Browsers)**.

### I'm curious how prompt-driven Playwriting works
1. Read **[What Is Prompt-Driven Playwriting?](What-Is-Prompt-Driven-Playwriting)**.
2. Explore **[How the Pieces Fit Together](How-the-Pieces-Fit-Together)**.
3. Study **[Human Review Gates & Quality Philosophy](Human-Review-Gates-and-Quality-Philosophy)** and **[The Four Rulebooks (`skills/`)](The-Four-Rulebooks)**.
4. Walk through **[Worked Example: One Feature End-to-End](Worked-Example-End-to-End)**.

---

## Canonical Repository Links

| Resource | Purpose |
|---|---|
| [README.md](https://github.com/FarligeFar/playwright-reference/blob/main/README.md) | Concise overview, prerequisites, and quick setup |
| [PlayWrightVibeTestProcedure.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestProcedure.md) | 8-phase lifecycle and generic prompts for standing up a product repo |
| [PlayWrightVibeTestManual.md](https://github.com/FarligeFar/playwright-reference/blob/main/playwrightvibetesting/PlayWrightVibeTestManual.md) | 6-part repeatable manual for testing one feature at a time |
| [skills/](https://github.com/FarligeFar/playwright-reference/tree/main/skills) | Four enforceable rulebooks (`test-case-design`, `test-authoring`, `flake-triage`, `bug-reporting`) |
| [playwright.config.ts](https://github.com/FarligeFar/playwright-reference/blob/main/playwright.config.ts) | Chromium, Firefox, and WebKit configuration with `.env` loading |
| [.github/workflows/playwright.yml](https://github.com/FarligeFar/playwright-reference/blob/main/.github/workflows/playwright.yml) | Baseline GitHub Actions workflow (Chromium) |
| [tests/smoke.spec.ts](https://github.com/FarligeFar/playwright-reference/blob/main/tests/smoke.spec.ts) | Self-contained smoke test confirming browser setup |

---

## Quick Reference

Need a specific answer? Jump to **[Troubleshooting & Common Pitfalls](Troubleshooting-and-Common-Pitfalls)**, **[FAQ & Glossary](FAQ-and-Glossary)**, or **[Maintaining & Customizing the Reference](Maintaining-and-Customizing-the-Reference)**.
