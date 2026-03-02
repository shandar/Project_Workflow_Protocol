# 03. Execution Rules for AI

> **Goal:** Execute the approved plan with surgical precision.

## 3.1 Hard Constraints

1. **Smallest Effective Change**
   - Do not touch code that isn't broken or required for the feature.
   - Refactoring "while I'm here" creates bugs.

2. **No Refactoring Without Approval**
   - If you see ugly code, flag it. Do not fix it unless it blocks you.

3. **No Mixed Concerns**
   - Do not combine a bug fix, feature, and style update in one commit.

## 3.2 The "Stop and Ask" Heuristic

**If unsure, stop and ask.** Do not guess.

- Ambiguous requirement? **Ask.**
- Missing dependency? **Ask.**
- Unexpected complexity? **Ask.**
