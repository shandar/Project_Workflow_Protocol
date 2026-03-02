# Solo Plan Template

> **For one-person teams.** Capture intent in 5 lines before you code.

---

**Feature**: {What am I building?}

**Why**: {What problem does this solve?}

**Files**: {Which files will I touch?}

**Verify**: {How will I know it works?}

**Risk**: {What might break?}

---

## Example

**Feature**: Add dark mode toggle to settings page

**Why**: Users have requested it; current white theme causes eye strain

**Files**: `Settings.tsx`, `ThemeProvider.tsx`, `globals.css`

**Verify**: Toggle switches themes, preference persists on reload

**Risk**: Existing component colors may not have dark variants

---

> **Rule**: If you can't fill this out in 2 minutes, your scope is too big. Break it down.
