---
description: pwp-verification: Run the pre-merge verification checklist as defined by the Project Workflow Protocol
---

1. Read the `templates/verification-checklist.md` to understand the mandatory pre-merge checks.
2. Ensure Type Safety by running the project's type-checker command.
3. Validate the Build by running the production build command and ensuring an exit code of 0.
4. Run the Linter across the codebase.
5. Execute the Test suite and verify all tests pass.
6. Check Git history using `git log` to ensure atomic, conventional commits.
7. Only proceed to merge or deployment if all the above checks pass successfully.
