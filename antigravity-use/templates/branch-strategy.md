# Branch Strategy Reference

## Structure

```
main                    ← Production-ready (Protect this branch!)
├── feature/{name}      ← New features (Anything > 2 files or 30 mins)
├── fix/{name}          ← Bug fixes
├── refactor/{name}     ← Code improvements (No behavior change)
└── docs/{name}         ← Documentation updates
```

## Rules

1. **Always branch from main**: `git checkout main && git pull && git checkout -b feature/my-feature`
2. **Merge with --no-ff**: `git merge --no-ff feature/my-feature`
3. **Delete after merge**: `git branch -d feature/my-feature`
