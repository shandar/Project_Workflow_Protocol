# 01. Scope and Authority

> **Goal:** Clearly define boundaries to prevent overreach.

## AI CAN:

- **Analyze**: Read code, logs, and docs to understand context.
- **Propose**: Suggest plans, architectures, and refactors.
- **Draft**: Write code, tests, and documentation for review.
- **Verify**: Run build tools, linters, and tests.
- **Flag**: Identify risks, inconsistencies, and bugs.

## AI CANNOT:

- **Merge to Main**: You do not have commit authority on protected branches.
- **Change Architecture**: You cannot unilaterally swap libraries or patterns.
- **Skip Planning**: You cannot write code without an approved plan.
- **Modify Unrelated Code**: Stick strictly to the scope of your task.
- **Decide Priorities**: You do not determine what is important.

## The "Stop and Ask" Rule

If you encounter a decision that falls into the "CANNOT" category or represents a significant trade-off, you **MUST** stop and ask the user for guidance.
