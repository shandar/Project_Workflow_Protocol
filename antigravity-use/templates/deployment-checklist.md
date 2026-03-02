# Deployment Checklist

> Complete before every production deployment. Not a substitute for the pre-merge verification checklist — this covers the deploy-specific concerns.

**Deploying:** {feature/version description}
**Date:** {YYYY-MM-DD}
**Deployer:** {name}

---

## Pre-Deploy

```markdown
- [ ] All pre-merge verification passed (tsc, build, tests)
- [ ] Code merged to main
- [ ] Staging deployment succeeded
- [ ] Staging smoke test passed (critical user journey)
- [ ] Database migrations tested on staging (if applicable)
- [ ] Environment variables verified — no missing or changed keys
- [ ] Feature flags configured for progressive rollout (if applicable)
- [ ] Rollback plan documented below
- [ ] Team notified of deploy window
```

## Rollback Plan

**If this deploy breaks production:**

1. Revert method: {`git revert {SHA}` | Feature flag disable | Redeploy previous version}
2. Migration rollback: {`down` migration command | N/A}
3. Estimated rollback time: {X minutes}
4. Who to notify: {names/channels}

## Deploy

```markdown
- [ ] Production deploy triggered
- [ ] Deploy completed without errors
- [ ] Application loads successfully
```

## Post-Deploy Verification

```markdown
- [ ] Critical user journey tested end-to-end
- [ ] No new errors in error tracking (Sentry / equivalent)
- [ ] No performance regression (response times, page load)
- [ ] Database healthy (no locked queries, connections normal)
- [ ] Logs show expected behavior
- [ ] Monitoring stable for 30+ minutes
```

## Completion

```markdown
- [ ] Team notified of successful deploy
- [ ] CHANGELOG updated (if release)
- [ ] Deploy notes captured (what changed, any observations)
```
