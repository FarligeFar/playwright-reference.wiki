# Worked Example: One Feature End-to-End

This walkthrough shows what the workflow artifacts actually look like in practice for a fictional **`Login`** feature, so newcomers can see what *"good"* looks like at every gate.

---

## 1. Exploration Notes (`playwrightvibetesting/exploration-notes/Login-exploration-notes.md`)

Produced during **Part 1** after the AI walks through the live UI via Playwright MCP (read-only):

```markdown
## Login

### Flows
1. Open `/login`.
2. Fill "Email" and "Password".
3. Click "Sign in".
4. Valid credentials redirect to `/dashboard` showing heading "Welcome back".
5. Invalid password shows alert "Invalid email or password".

### Selectors
- Email input: `getByLabel('Email')`
- Password input: `getByLabel('Password')`
- Submit button: `getByRole('button', { name: 'Sign in' })`
- Error banner: `getByRole('alert')`
- Dashboard heading: `getByRole('heading', { name: 'Welcome back' })`

### Surprises
- Submitting with an **empty password** sends `POST /api/login` and shows the generic
  server error "Invalid email or password" instead of inline required-field validation.
  - Expected: Inline message "Password is required" without submitting.
  - Actual: Network request fired; generic error displayed.
```

> **Review gate catch:** Confirm the agent checked empty fields, invalid email format, and wrong password — not just a successful login.

---

## 2. Test Matrix (`playwrightvibetesting/test-cases/Login-test-cases.md`)

Produced during **Part 2** using `skills/test-case-design.md`:

| ID | Category | Title | Preconditions | Steps | Expected result |
|---|---|---|---|---|---|
| `LOGIN-POS-01` | Positive | Valid credentials sign in and redirect to dashboard | User is on `/login` | 1. Fill Email with valid email. 2. Fill Password with valid password. 3. Click "Sign in". | Redirects to `/dashboard`; heading "Welcome back" is visible. |
| `LOGIN-NEG-01` | Negative | Wrong password displays authentication error | User is on `/login` | 1. Fill Email with valid email. 2. Fill Password with `"WrongPass123!"`. 3. Click "Sign in". | Stays on `/login`; alert shows `"Invalid email or password"`. |
| `LOGIN-EDGE-01` | Edge | Leading/trailing whitespace around email is trimmed or handled cleanly | User is on `/login` | 1. Fill Email with `"  <valid email>  "`. 2. Fill valid password. 3. Click "Sign in". | Either signs in cleanly to `/dashboard` or displays a clear email-format error. |

### Regression candidates (from Surprises)

| ID | Title | Linked Surprise | Expected result |
|---|---|---|---|
| `LOGIN-NEG-02` | `[KNOWN BUG]` Login validates empty password before submitting | Surprises #1 | Inline validation `"Password is required"` shown; no `POST /api/login` fired. |

---

## 3. Page Object & Spec (`tests/pages/LoginPage.ts` & `tests/login.spec.ts`)

Produced during **Part 3** using `skills/test-authoring.md`:

```ts
// tests/pages/LoginPage.ts (locators & actions only — no assertions)
import type { Locator, Page } from '@playwright/test';

export class LoginPage {
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly signInButton: Locator;
  readonly errorAlert: Locator;

  constructor(private readonly page: Page) {
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.signInButton = page.getByRole('button', { name: 'Sign in' });
    this.errorAlert = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async signIn(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.signInButton.click();
  }
}
```

```ts
// tests/login.spec.ts (imports test/expect from ./fixtures)
import { test, expect } from './fixtures';

test.describe('Login — Positive', () => {
  test('LOGIN-POS-01 Valid credentials sign in and redirect to dashboard', async ({ page, loginPage }) => {
    const email = process.env.TEST_EMAIL;
    const password = process.env.TEST_PASSWORD;
    if (!email || !password) {
      throw new Error('TEST_EMAIL and TEST_PASSWORD must be set');
    }

    await loginPage.goto();
    await loginPage.signIn(email, password);

    await expect(page).toHaveURL(/\/dashboard$/);
    await expect(page.getByRole('heading', { name: 'Welcome back' })).toBeVisible();
  });
});

test.describe('Login — Negative', () => {
  test('LOGIN-NEG-02 [KNOWN BUG] Login validates empty password before submitting', async ({ page, loginPage }) => {
    test.fail(); // App currently submits empty password and shows generic server error
    const email = process.env.TEST_EMAIL ?? 'user@example.com';

    await loginPage.goto();
    await loginPage.signIn(email, '');

    await expect(page.getByText('Password is required')).toBeVisible();
  });
});
```

> **Review gate catch:** During critique (Step 3.2), notice the spec used `page.getByRole('heading', ...)` and `page.getByText(...)` inline! You flag it, update/reinforce the rule in `skills/test-authoring.md`, and move those locators into `DashboardPage` / `LoginPage`.

---

## 4. Triage & Bug Report (`bug-reports/BUG-001-empty-password-submits.md`)

Produced during **Part 4** using `skills/flake-triage.md` and `skills/bug-reporting.md`:

- **Classification:** `REAL BUG` (failed 3/3 runs with `--repeat-each=3 --workers=1 --trace on`; trace confirmed `POST /api/login` returned `401`).
- **Report excerpt:**
  - **Title:** Submitting the Login form with an empty password sends a network request and displays a generic error
  - **Severity:** **Medium** — missing client-side validation causes an unnecessary API call and misleading error message, though authentication itself is still enforced.
  - **Expected result:** Inline `"Password is required"` message appears and no `POST /api/login` request is sent.
  - **Actual result:** Form submits `POST /api/login` (HTTP `401`) and displays `"Invalid email or password"`.
  - **Evidence:** `test-results/login-LOGIN-NEG-02-.../trace.zip` (open with `npx playwright show-trace <path>`).

---

## 5. CI Verification

Finally, push to a pull request targeting the default branch and verify the **Playwright** check runs in GitHub Actions and uploads `playwright-report` (plus `test-results` on failure).

---

**Next:** **[Troubleshooting & Common Pitfalls](Troubleshooting-and-Common-Pitfalls)**
