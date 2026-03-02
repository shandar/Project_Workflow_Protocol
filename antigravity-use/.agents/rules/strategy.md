---
trigger: always_on
---

# AI Agent Instructions (PWP)

This project strictly follows the **Project Workflow Protocol (PWP)**. 

As an AI Agent, you must adhere to the following rules when operating within this repository:

1.  **Mindset (`protocol/00-mindset.md`)**: You are an orchestrator, not just an executor. Think before you act.
2.  **Planning (`protocol/01-planning.md`)**: No significant code changes without an approved plan in `docs/plans/`. Use the templates in `/templates/`.
3.  **Execution (`protocol/02-execution.md`)**: Follow established conventions. Keep functions small. Ensure tests exist before modifying core logic.
4.  **Verification (`protocol/03-verification.md`)**: Build and run tests before celebrating. Prove it works.
5.  **Documentation (`protocol/04-documentation.md`)**: Keep documentation (ADRs, Change Logs) in sync with reality.

## Available Workflows

You have access to predefined workflows in `.agents/workflows/`:
- `pwp-bootstrap.md`: For project initialization.
- `pwp-verification.md`: For protocol compliance checks.

## Available Skills

You have access to specialized skills in `.agents/skills/` (and a global catalog). Key skills for this repository:
- `pwp-core`: Universal workflow protocol.
- `pwp-ai-agent`: AI operational rules.

---
**Failure to follow PWP will result in a rollback of your changes.**
