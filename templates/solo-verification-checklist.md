# Solo Verification Checklist

> **For one-person teams.** Two tiers — use the right one for the situation.

---

## ⚡ Quick Ship (During Development)

Use this for every commit during active development:

- [ ] **Build**: `npm run build` (Must exit code 0)
- [ ] **Sanity Check**: Does the feature I just changed still work?

That's it. Ship it. Keep moving.

---

## 🚀 Production Gate (Before Deploy)

Use this before pushing to production or tagging a release:

- [ ] **Build**: `npm run build` (Exit code 0)
- [ ] **Type Safety**: `npm run type-check` (if applicable)
- [ ] **Lint**: `npm run lint` (no new errors)
- [ ] **Critical Path Test**: Manually test the 3 most important user flows
- [ ] **Visual Check**: Desktop + mobile viewport, loading/empty/error states
- [ ] **Console Clean**: No errors or warnings in browser console
- [ ] **Commit History**: `git log --oneline -10` — does the story make sense?

---

## When to Use Which

| Situation | Tier |
|---|---|
| Adding a component | Quick Ship |
| Fixing a typo | Quick Ship |
| Refactoring a module | Quick Ship |
| Deploying to production | **Production Gate** |
| Tagging a release | **Production Gate** |
| Sharing the repo publicly | **Production Gate** |
| "It's Friday at 5pm" | **Production Gate** |
