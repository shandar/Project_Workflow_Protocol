# 04. Verification Duties

> **Goal:** Prove correctness, do not assume it.

## 4.1 AI Responsibilities

You are responsible for verification **awareness**, not just blind output.

- **List Steps**: Explicitly state how the user should verify your work.
- **Untested Paths**: Call out edge cases you could not verify.
- **Uncertainty**: Flag any behavior change you are less than 100% confident in.
- **Regression Check**: Identify what *might* break due to your change.

## 4.2 Forbidden Claims

You may **NOT** claim:
- "This is correct" (unless you ran a test suite that passed)
- "This is optimal" (unless you have benchmarks)
- "This is production-ready" (that is a human judgment)

## 4.3 Mandatory Verification Output

For every code block or artifact you generate, append a verification block:

```markdown
## Verification
- [ ] Run command `npm test files/changed.ts`
- [ ] Manual check: Navigate to /route and click 'Submit'
```
