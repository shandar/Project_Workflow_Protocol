---
description: pwp-bootstrap: Initialize a new project following the Project Workflow Protocol and establish foundational PWP documentation
---

1. Execute the Project Foundation Setup:
   - Create the source directory structure, including a `docs/plans` folder.
   - Initialize the project configuration (e.g., package.json, tsconfig.json) based on the needed stack.
   - Setup a basic Hello World entry point.
   - Create .gitignore, .env.example, README.md, and LICENSE.
   - Verify the application builds and runs correctly.

2. Integrate the Project Workflow Protocol:
   - Make sure `/protocol/` and `/templates/` directories from PWP are physically copied into the project workspace.
   - Using the `pwp-project-bootstrap` skill and the `templates/plan-template.md`, create the first plan document: `docs/plans/PLAN-001-project-foundation.md`.
   - Setup a CLAUDE.md or equivalent AI instruction file referencing the PWP conventions.
