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

| Acceptance Criterion | Scenario Type | Test Name |
|---------------------|---------------|-----------|
| [from plan] | Happy/Error/Edge | `should [behavior] when [condition]` |

Checklist:
- [ ] Each criterion → at least one test
- [ ] API mocking needs documented (what is mocked, why, and what risk it introduces)
- [ ] Page Objects to create listed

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

### Mocking (external APIs only)
```typescript
await page.route('**/api/external/**', route => route.fulfill({ status: 200, body: '{}' }));
```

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

---

## 5. CI Readiness

- [ ] Passes headless: `npx playwright test --headed=false`
- [ ] Stability verified: `npx playwright test --repeat-each=3`
- [ ] Uses `process.env.BASE_URL`
- [ ] No hardcoded credentials
- [ ] Explicit viewport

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

### Issues
- 🐛 BUG: [desc] → test.fixme()
- ⚠️ FLAKY: [desc] → needs investigation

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

**Always**: accessible locators, unique test data, 3+ passes, mock external APIs  
**Never**: `waitForTimeout()`, CSS selectors, test interdependencies, hardcoded creds

See agent `tsh-e2e-engineer` for: error recovery table, tool usage, quality standards.
