# Verification Checklist

## Pre-Merge (Mandatory)

Before merging to `main`, ensure:

- [ ] **Type Safety**: `npm run type-check` (or equivalent)
- [ ] **Build**: `npm run build` (Must exit code 0)
- [ ] **Lint**: `npm run lint`
- [ ] **Tests**: `npm test` (All passing)
- [ ] **Clean History**: `git log` shows atomic commits

## Post-Merge

- [ ] **Integration Check**: Verify critical flows on staging/prod
- [ ] **Monitor**: Check logs for regressions
