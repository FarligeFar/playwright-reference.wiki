# What Is Prompt-Driven Playwriting?

**Prompt-driven Playwriting** (sometimes called *vibe testing* in this repository's file names) is a structured workflow where a human directs an AI assistant to explore a live web app, design test cases, author Playwright tests, triage failures, and draft bug reports — while **enforcing quality rules and stopping at human review gates** at every stage.

---

## What It Is — and What It Is Not

| It **is** | It is **not** |
|---|---|
| Evidence-based exploration of a **real running UI** via Playwright MCP | Asking an AI to guess selectors from memory or a screenshot alone |
| Reusable, enforceable rulebooks (`skills/`) applied consistently | Repeating ad-hoc quality instructions in every chat prompt |
| Fast authoring paired with **mandatory human review gates** | Blindly committing generated tests without reading assertions |
| Treating product bugs as `test.fail()` with trace-backed reports | Weakening assertions or adding `waitForTimeout` to turn CI green |

---

## The Core Loop

```text
1. Explore live UI (read-only via Playwright MCP)
        │  → exploration-notes/<FEATURE>-exploration-notes.md
        ▼
2. Design test matrix (Positive, Negative, Edge, Regression)
        │  → test-cases/<FEATURE>-test-cases.md
        ▼
3. Author light Page Object, fixtures & spec
        │  → tests/pages/<FEATURE>Page.ts, tests/<spec>.spec.ts
        ▼
4. Critique & improve rulebooks
        │  → updates to skills/test-authoring.md (not just one-off patches)
        ▼
5. Run, triage failures & report real bugs
        │  → trace-backed REAL BUG vs. FLAKY TEST + bug-reports/BUG-*.md
        ▼
6. Maintain in CI (GitHub Actions)
```

Each arrow includes a **human review gate** where you verify the output before letting the workflow move forward. See **[Human Review Gates & Quality Philosophy](Human-Review-Gates-and-Quality-Philosophy)** for the full breakdown.

---

## Why Playwright MCP Matters

Traditional LLM test generation fails most often because the model **cannot see the actual DOM, accessible roles, labels, or runtime behavior**. It guesses CSS selectors, misses loading states, and invents labels that don't exist.

With **Playwright MCP** (`@playwright/mcp@latest`), the AI assistant drives a real Chromium browser directly:
- It clicks through flows, tests empty/invalid inputs, and checks boundary values.
- It inspects real accessible names and roles (`getByRole`, `getByLabel`).
- It records unexpected behavior (*Surprises*) before a single line of test code is written.

---

## Strengths, Trade-offs & When to Use It

### Where this approach shines
- Standing up end-to-end Playwright coverage quickly on a new or under-tested web product.
- Catching negative and edge cases that ad-hoc manual testing often skips.
- Keeping test code clean and consistent across contributors via shared `skills/` rulebooks.
- Turning Playwright traces into clear, developer-ready bug reports.

### Trade-offs to keep in mind
- **Human review is not optional.** An AI will occasionally write a weak assertion, miss a subtle loading race, or misread a UI state unless you review it.
- **Exploration takes a live environment.** You need a reachable test URL and safe test credentials.
- **Skills need periodic grooming.** When you catch a recurring weakness, you invest a minute updating `skills/test-authoring.md` rather than patching one spec.

### When it's *not* the right tool
- **Pure unit tests or backend contract/API tests** (use unit/API tooling directly).
- **Highly volatile prototypes** whose UI changes hourly before flows stabilize.
- **Production systems with destructive side effects** unless you have isolated test accounts and non-destructive fixtures.

---

**Next:** **[How the Pieces Fit Together](How-the-Pieces-Fit-Together)**
