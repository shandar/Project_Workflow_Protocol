# Project Workflow Protocol (PWP) Implementation

This repository contains the standard implementation of the **Project Workflow Protocol (PWP)**. It establishes a disciplined, predictable structure for managing planning, execution, verification, and documentation.

## Project Structure

- **`.agents/`**: Contains execution scripts, AI agent skills (`.agents/skills/`), and automated workflows (`.agents/workflows/`).
- **`protocol/`**: The core rules defining the mindset, planning, execution, verification, and documentation standards.
- **`templates/`**: Boilerplate markdown templates for plans, change logs, ADRs (Architecture Decision Records), and verification checklists.

## Usage (AI Agents)

AI agents operating within this project must strictly comply with the PWP. Any structural changes, complex feature additions, or modifications to core logic *must* first have an approved plan in `docs/plans/`. 

To leverage the established patterns:
1. **Bootstrap**: Run the `/pwp-bootstrap` slash command workflow to initialize new project setups.
2. **Review**: Rely on the `code-review` and `debugging` skills within `.agents/skills/` to ensure correctness and adherence to the project scope.
3. **Verify**: Run the `/pwp-verification` slash command to execute the mandatory pre-merge checklist.

## Troubleshooting

### slash commands (workflows) not appearing
If you type `/` to execute a workflow like `/pwp-verification` and the autocomplete does not show it:
1. **Reload Window**: The IDE extension likely needs to re-index the workspace. Use `Ctrl + Shift + P` (or `Cmd + Shift + P` on Mac), search for `Developer: Reload Window`, and hit Enter.
2. **Line Context**: Make sure you are typing the slash at the very beginning of a new message. Autocomplete does not natively trigger mid-sentence.

### Violation of Protocol / Rollbacks
Failure to follow the planning and verification phases of PWP will result in an immediate rollback of changes. Ensure your tests exist, pass, and that the implementation matches the approved plan architecture.
