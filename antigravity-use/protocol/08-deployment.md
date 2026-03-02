# 08. Deployment: From Main to Production

> **Goal:** Define the path from "merged to main" to "running in production" — with safety, observability, and rollback at every step.

Verification (module 03) confirms code is correct. Deployment confirms it **works in the real world**. These are different problems with different failure modes.

## Environment Ladder

```
local → staging → production
```

| Environment | Purpose | Who Sees It | Data |
|-------------|---------|-------------|------|
| **Local** | Development and debugging | Developer only | Mock / seed data |
| **Staging** | Pre-production validation | Team / QA | Synthetic data that mirrors production shape |
| **Production** | Real users | Everyone | Real data — handle with care |

### Rules
- Code flows **one direction**: local → staging → production. Never hotfix production directly.
- Staging must mirror production config as closely as possible (same env vars shape, same services, same region if feasible).
- Database migrations run on staging first. Always.

## Pre-Deploy Checklist

Before deploying to production:

```markdown
- [ ] All pre-merge verification passed (tsc, build, tests)
- [ ] Staging deployment succeeded
- [ ] Staging smoke test passed (critical user journey works)
- [ ] Database migrations tested on staging
- [ ] Environment variables verified (no missing keys)
- [ ] Feature flags configured (if using progressive rollout)
- [ ] Rollback plan documented (what to revert and how)
- [ ] Team notified of deploy window
```

## Deployment Strategies

### Direct Deploy (Solo / Small Team)
Push to main triggers auto-deploy via CI/CD (Vercel, Netlify, Railway, Firebase).

```
git push origin main → CI builds → auto-deploy → smoke test
```

**When to use:** Solo builders, early-stage products, low-traffic applications.

### Staged Rollout (Growth / Enterprise)
Deploy to a subset of users before full release.

```
main → staging deploy → smoke test → canary (5%) → monitor → full rollout
```

**When to use:** Products with significant user bases, changes with behavioral risk.

### Blue-Green Deployment (Zero Downtime)
Run two identical environments. Switch traffic from old (blue) to new (green).

**When to use:** Zero-downtime requirement, critical production services.

## Database Migration Safety

Migrations are the highest-risk part of deployment. Rules:

1. **Migrations must be reversible.** Every `up` has a corresponding `down`.
2. **Never drop columns in the same deploy that removes the code using them.** Deploy code that stops using the column first. Drop the column in the next deploy.
3. **Test migrations on a copy of production-shaped data.** Not empty databases.
4. **Backups before migration.** Automated or manual — but always before.
5. **Separate migration deploys from feature deploys.** Don't combine schema changes with application logic in the same release.

## Feature Flags

For changes with behavioral risk, use feature flags instead of big-bang releases:

```typescript
if (featureFlags.isEnabled('new-checkout-flow')) {
  return <NewCheckout />;
}
return <LegacyCheckout />;
```

### Rules
- Flags are temporary. Set a removal date when creating.
- Dead flags (older than 30 days post-full-rollout) must be cleaned up.
- Flag state is tracked in a central config, not scattered across code.

## Rollback Strategy

Every deploy must have a documented rollback plan:

| Scenario | Action |
|----------|--------|
| **Code regression** | Revert commit, redeploy previous version |
| **Migration failure** | Run `down` migration, redeploy previous version |
| **Config error** | Fix environment variable, redeploy |
| **Partial outage** | Disable feature flag, investigate |
| **Full outage** | Revert to last known good deploy, incident response |

### Rollback Speed Target
- **Code revert:** Under 5 minutes (automated CI/CD redeploy)
- **Migration revert:** Under 15 minutes (tested `down` migration)
- **Full rollback:** Under 30 minutes (restore from backup if needed)

## Post-Deploy Verification

After every production deploy:

```markdown
- [ ] Application loads without errors
- [ ] Critical user journey works (signup, core action, payment if applicable)
- [ ] No new errors in monitoring / error tracking
- [ ] No performance regression (response times, page load)
- [ ] Database is healthy (no locked queries, no connection pool exhaustion)
- [ ] Logs show expected behavior (no unexpected warnings)
```

## Monitoring & Observability

Set up before you need it, not after an outage:

| Signal | Tool Examples | What to Watch |
|--------|--------------|---------------|
| **Errors** | Sentry, Bugsnag, LogRocket | New error types, error rate spikes |
| **Performance** | Vercel Analytics, Datadog, New Relic | Response times, Core Web Vitals |
| **Uptime** | UptimeRobot, Pingdom, Better Stack | Downtime detection, SSL expiry |
| **Logs** | Application logging, structured JSON logs | Unexpected patterns, auth failures |
| **Alerts** | PagerDuty, Opsgenie, Slack webhooks | Threshold breaches, anomaly detection |

### Alert Rules
- Error rate > 2x baseline → Slack notification
- Error rate > 5x baseline → Pager alert
- Uptime check fails → Immediate alert
- Response time > 3x baseline → Warning

> **Solo Mode:** At minimum, set up error tracking (Sentry free tier) and uptime monitoring (UptimeRobot free tier). These two alone catch 80% of production issues. Skip the rest until your user base justifies the investment.

## Quick Checklist

- [ ] Environment ladder is defined (local → staging → production)
- [ ] Pre-deploy checklist is completed
- [ ] Database migrations tested on staging first
- [ ] Rollback plan documented
- [ ] Post-deploy verification passed
- [ ] Monitoring is active and alerting is configured
- [ ] Feature flags have removal dates

---

**Related:** [03-Verification](./03-verification.md) · [06-Recovery](./06-recovery.md) · [07-Testing](./07-testing.md)
