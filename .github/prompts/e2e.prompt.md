---
agent: "tsh-e2e-engineer"
model: "Claude Opus 4.5"
description: "Create, maintain, and execute E2E tests for given feature or user story."
---

# E2E Test Workflow

**Non-interactive** - make reasonable decisions, document them.

---

## 1. Context

- Read `*.research.md` → Jira context, Figma links, acceptance criteria
- Read `*.plan.md` → implementation scope, definition of done
- Check `*.instructions.md` → project-specific conventions
- Analyze `playwright.config.ts` + existing Page Objects

---

## 2. Planning

Map acceptance criteria to scenarios:

| Acceptance Criterion | Scenario Type | Test Name | Tags |
|---------------------|---------------|-----------|------|
| [from plan] | Happy/Error/Edge | `should [behavior] when [condition]` | `@smoke` / `@regression` / `@critical` |

Note: if the project already uses a tag convention, prefer **project-specific tags** over generic defaults.

Checklist:
- [ ] Each criterion → at least one test
- [ ] API mocking needs documented (what is mocked, why, and what risk it introduces)
- [ ] Page Objects to create listed
- [ ] Test data strategy defined (setup, uniqueness, cleanup)
- [ ] Known flaky areas or timing risks noted

---

## 3. Implementation

### Page Object
```typescript
export class FeaturePage {
  readonly submitBtn = this.page.getByRole('button', { name: 'Submit' });
  constructor(readonly page: Page) {}
  async navigate() { await this.page.goto('/feature'); }
}
```

### Test
```typescript
test('should [behavior] when [condition]', async ({ page }) => {
  const id = `test-${Date.now()}-${test.info().parallelIndex}`;
  // Arrange → Act → Assert
});
```

### Mocking (third-party / external APIs only)
```typescript
await page.route('**/api/external/**', route => route.fulfill({ status: 200, body: '{}' }));
```

Rule: mock only **third-party** APIs. Mock **first-party** APIs only with explicit justification.
Definition: **external APIs** = **third-party** services. First-party APIs are your own backend.

---

## 4. Verification Loop

```
RUN (test_run) → FAIL? → DEBUG (test_debug, browser_snapshot) → FIX → REPEAT
```

| Rule | Limit |
|------|-------|
| Max per test | 5 iterations → `test.fixme()` |
| Max per suite | 15 iterations → stop |
| Stability | 3+ consecutive passes |
| App bug | Mark `test.fixme('BUG: desc')` |
| Backend 5xx | Treat as app bug; do **not** mark as expected or use `test.fail(true)` |
| Backend 4xx | If **expected** by spec → assert correct UI/behavior; if **unexpected** → treat as app bug |
| Flake suspect | Add `@flaky` tag + note root cause hypothesis |

---

## 5. CI Readiness

- [ ] Passes headless: `npx playwright test --headed=false`
- [ ] Stability verified: `npx playwright test --repeat-each=3`
- [ ] Uses `process.env.BASE_URL`
- [ ] No hardcoded credentials
- [ ] Explicit viewport
- [ ] No test pollution (data cleaned or isolated per test)

---

## 6. Summary (required output)

```markdown
## E2E Test Summary

### Coverage
| Criterion | Test | Status |
|-----------|------|--------|
| [from plan] | [file#test] | ✅/❌ |

Coverage: X/Y (Z%)

### Results
| File | Pass | Fail | Flaky | CI |
|------|------|------|-------|-----|
| login.spec.ts | 5 | 0 | 0 | ✅ |

### Tags Used
- List all test tags applied (e.g., `@smoke`, `@regression`, `@critical`) and counts per tag.

### Issues
- 🐛 BUG: [desc] → test.fixme()
- ⚠️ FLAKY: [desc] → needs investigation
- ❓ UNCLEAR: [desc] → ask for expected behavior (only if spec is ambiguous)

### Mocking Notes
- If any API mocking is used, document **what is mocked**, **why**, and **what risk it introduces**.
- If no mocking is used, state: "No API mocking used."

### Test Data
- Summarize setup/cleanup strategy and any residual data risks.

### FIXMES
- If any tests were marked with `test.fixme`, list them here with **Test**, **Owner**, and **ETA**.

| Test | Owner | ETA | Notes |
|------|-------|-----|-------|
| tests/auth/login.spec.ts::should login when valid creds | alice | 2026-02-01 | backend 500 on /api/login |

- If there are no `fixme` items, state: "No FIXMES."

### Files
- NEW: tests/auth/login.spec.ts
- NEW: pages/login.page.ts
```

Update plan: check acceptance criteria, add files to Change Log.

---

## 7. Code Review (automatic)

After completing E2E tests implementation, always run `tsh-code-reviewer` agent to review the E2E tests against best practices and test quality standards. The agent should be executed automatically without user confirmation. Update the changelog section of the plan file to indicate that E2E code review was performed and include a summary of the findings.

---

## Quick Reference

**Always**: accessible locators, unique test data, 3+ passes, mock only third-party APIs, proper tags (use project-specific tags if defined; otherwise `@smoke`/`@regression`/`@critical`)  
**Never**: `waitForTimeout()`, CSS selectors, test interdependencies, hardcoded creds, mock first-party APIs without justification, treat backend 4xx/5xx as expected (`test.fail(true)`)

See agent `tsh-e2e-engineer` for: error recovery table, tool usage, quality standards, mocking policy.
