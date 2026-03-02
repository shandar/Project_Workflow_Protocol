# 06. Failure & Recovery

> **Goal:** When things break, fix the root cause, not just the symptom. When production is down, respond with discipline, not panic.

Failure is inevitable. The quality of your response to failure is what separates professional teams from reactive ones. This module covers everything from build errors to production incidents.

## 6.1 Build Failures

1. **Read the Error**: Identify file and line from the full log output. Do not skim.
2. **Fix Root Cause**: Don't just patch the error; understand *why* it happened and whether other code has the same issue.
3. **Re-run Verification**: Full `tsc` and `build` check. Not just the file you changed.
4. **Explain**: If the fix changes behavior, notify the team or user.

## 6.2 Merge Conflicts

1. **Identify Files**: List conflicting files and understand what each branch was trying to do.
2. **Resolve Intent**: Preserve the logic of both branches, not just the code syntax. When in doubt, talk to the other author.
3. **Verify**: Full build check after resolution. Merge conflicts are a common source of subtle bugs.
4. **Commit**: Write a clear resolution message explaining the merge strategy.

## 6.3 Regressions

1. **Stop Bleeding**: `git stash` or `git revert` to a known good state. Do not debug on a broken build.
2. **Investigate**: Find the root cause before re-attempting. Use `git bisect` if the regression is unclear.
3. **Write a Regression Test**: Before fixing, write a test that reproduces the bug. This prevents recurrence.
4. **Update Plan**: Document what went wrong and what was learned.
5. **Re-implement**: Try again with the corrected approach.

## 6.4 Production Incidents

When production is down or degraded:

### Severity Levels

| Severity | Definition | Response Time |
|----------|-----------|--------------|
| **P0 — Critical** | Service is down. Users cannot use the product. | Immediate (drop everything) |
| **P1 — Major** | Core functionality degraded. Workaround exists but painful. | Within 1 hour |
| **P2 — Minor** | Non-core feature broken. Most users unaffected. | Within 24 hours |
| **P3 — Low** | Cosmetic issue, minor inconvenience. | Next sprint |

### Incident Response Protocol

```
1. DETECT   → Alert fires or user reports issue
2. ASSESS   → Determine severity (P0/P1/P2/P3)
3. MITIGATE → Restore service FIRST (revert, feature flag, scale, redirect)
4. DIAGNOSE → Find root cause AFTER service is restored
5. FIX      → Implement proper fix with verification
6. DOCUMENT → Write postmortem within 48 hours
```

**Golden Rule:** Mitigation before diagnosis. Get the service back up first. Understand why it broke second.

### Communication During Incidents

| Audience | What to Communicate | When |
|----------|-------------------|------|
| **Team** | Severity, who's investigating, current status | Immediately |
| **Users** (if applicable) | Service status, expected resolution time | Within 15 minutes for P0/P1 |
| **Stakeholders** | Impact summary, timeline, follow-up plan | After mitigation |

## 6.5 Postmortem Protocol

Every P0 and P1 incident gets a written postmortem. P2 incidents get a postmortem if they recur.

### Postmortem Rules
- **Blameless**: Focus on systems, not individuals. "The deploy pipeline lacked a rollback step" not "John deployed bad code."
- **Honest**: Include what went wrong, including slow response or missed signals.
- **Actionable**: Every postmortem ends with concrete prevention items, each assigned to a person with a deadline.
- **Timely**: Written within 48 hours while memory is fresh.

### Postmortem Structure

Use the template at [`templates/incident-postmortem.md`](../templates/incident-postmortem.md):

```
Title, Severity, Duration, Impact
Timeline (what happened and when)
Root Cause (systemic, not individual)
Resolution (what fixed it)
Prevention (what will stop recurrence — specific and assigned)
```

## 6.6 Recovery Verification

After any recovery action, verify that the fix actually worked:

```markdown
- [ ] Service is operational (not just "deploy succeeded")
- [ ] Error rate returned to baseline
- [ ] Affected user journey tested end-to-end
- [ ] No new errors introduced by the fix
- [ ] Monitoring confirms stable state for 30+ minutes
```

> **Solo Mode:** You don't need a formal incident response team, but you do need a playbook. Write a one-page "if production breaks" checklist before your first deploy. Future-you, stressed and sleep-deprived, will thank past-you.

## Quick Checklist

- [ ] Build failures fixed at root cause, not patched
- [ ] Merge conflicts resolved by intent, verified by build
- [ ] Regressions have corresponding regression tests
- [ ] Incident severity classified correctly
- [ ] Mitigation happens before diagnosis
- [ ] Communication sent to appropriate audiences
- [ ] Postmortem written within 48 hours for P0/P1
- [ ] Recovery verified with monitoring, not just deployment success

---

**Related:** [03-Verification](./03-verification.md) · [05-Communication](./05-communication.md) · [08-Deployment](./08-deployment.md) · [AI: 06-Failure and Recovery](./ai-agents/06-failure-and-recovery.md)
