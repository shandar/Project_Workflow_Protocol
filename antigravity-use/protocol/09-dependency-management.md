# 09. Dependency Management: Control What You Import

> **Goal:** Establish discipline around third-party code — because every dependency is a liability you've chosen to accept.

Dependencies accelerate development but introduce risk: security vulnerabilities, breaking changes, abandoned packages, and bundle bloat. This module defines how to evaluate, adopt, maintain, and remove dependencies responsibly.

## Philosophy

- **Every dependency is a trade-off.** You gain speed now but accept maintenance cost forever.
- **Fewer dependencies is a feature.** The best dependency is one you don't need.
- **Lock files are sacred.** `package-lock.json` (or equivalent) is always committed and never manually edited.
- **Updates are not optional.** Ignoring dependency updates is technical debt with compound interest.

## Evaluating New Dependencies

Before adding a new package, answer these questions:

| Question | Red Flag |
|----------|----------|
| **Is this solving a real problem?** | Adding a library for something achievable in 20 lines of code |
| **Is it actively maintained?** | No commits in 12+ months, unresolved critical issues |
| **What's the community signal?** | Under 100 weekly downloads, no meaningful contributors |
| **What's the bundle cost?** | Adds 50KB+ to client bundle for a minor feature |
| **What's the license?** | GPL in a commercial project, or no license at all |
| **Are there lighter alternatives?** | Using a full utility library when you need one function |
| **Does it have types?** | No TypeScript types (built-in or `@types/`) for a TS project |

### Decision Framework

```
Can I build this in < 30 minutes with < 50 lines?
  → YES: Build it. No dependency needed.
  → NO: Evaluate the dependency using the table above.
       → All green: Add it.
       → Any red flag: Document the trade-off in the PR description.
```

## Adding Dependencies

1. **Install with exact versions** or rely on the lock file — never `*` or `>=` ranges in production.
2. **Classify correctly:**
   - `dependencies` — required at runtime
   - `devDependencies` — build tools, testing, linting only
3. **Commit the lock file** in the same commit as the `package.json` change.
4. **Document the choice** in the PR or plan: why this package, what it replaces, what was rejected.

## Audit Cadence

| Team Size | Audit Frequency | Scope |
|-----------|----------------|-------|
| Solo | Quarterly | `npm audit` + major version check |
| Startup (3-8) | Monthly | Full audit + bundle size review |
| Enterprise | Weekly (automated) | Automated CVE scanning + manual review of criticals |

### Audit Process

```bash
# 1. Check for known vulnerabilities
npm audit

# 2. Check for outdated packages
npm outdated

# 3. Check bundle impact (if applicable)
npx bundlephobia-cli <package-name>

# 4. Review and act
#    - Critical/High vulnerabilities: fix immediately
#    - Moderate: schedule for next sprint
#    - Low: batch into quarterly maintenance
```

## Updating Dependencies

### Patch Updates (x.x.PATCH)
- Apply freely. These are bug fixes.
- Run tests after updating. Commit with: `chore(deps): patch updates`

### Minor Updates (x.MINOR.x)
- Review changelog for breaking behavioral changes.
- Update in a dedicated branch if touching more than 3 packages.
- Run full verification (tsc, build, tests).

### Major Updates (MAJOR.x.x)
- **Always in a dedicated branch:** `chore/upgrade-{package}-v{X}`
- Read the migration guide.
- Update code to match new API.
- Run full verification.
- Document breaking changes in commit message.
- One major upgrade per branch — never batch majors.

## Removing Dependencies

Dependencies should be removed when:
- The feature they supported was removed
- You've replaced them with a lighter alternative or native solution
- They're abandoned (no updates in 18+ months, unresolved CVEs)

### Removal Process
1. Search the codebase for all imports of the package
2. Remove all usage
3. Uninstall: `npm uninstall <package>`
4. Verify: run full test suite and build
5. Commit: `chore(deps): remove {package} — {reason}`

## Security Response

When a vulnerability is reported in a dependency:

| Severity | Response Time | Action |
|----------|--------------|--------|
| **Critical** | Same day | Patch, update, or remove. Deploy immediately. |
| **High** | Within 48 hours | Patch or update. Deploy in next cycle. |
| **Moderate** | Within 1 week | Schedule update. |
| **Low** | Next audit cycle | Batch with other maintenance. |

If no patch is available:
1. Check if the vulnerability is exploitable in your usage
2. If yes: find an alternative package or implement a workaround
3. If no: document the accepted risk with a timeline for revisiting

> **Solo Mode:** Run `npm audit` before every deploy. Fix critical/high immediately. Batch everything else into a monthly maintenance session. Set a calendar reminder — dependency debt sneaks up fast when you're building alone.

## Quick Checklist

- [ ] New dependencies evaluated against the decision framework
- [ ] Lock file committed with every dependency change
- [ ] Dependencies classified correctly (deps vs devDeps)
- [ ] `npm audit` shows no critical or high vulnerabilities
- [ ] Major version upgrades happen in dedicated branches
- [ ] Abandoned or unused dependencies are removed
- [ ] Audit cadence is being followed

---

**Related:** [00-Mindset](./00-mindset.md) · [02-Execution](./02-execution.md) · [03-Verification](./03-verification.md)
