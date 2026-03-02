# Incident Postmortem: {Title}

> Blameless analysis of what happened, why, and how to prevent recurrence.

**Severity:** P0 | P1 | P2
**Date:** {YYYY-MM-DD}
**Duration:** {HH:MM} → {HH:MM} ({X hours Y minutes})
**Impact:** {Who/what was affected — e.g., "All users unable to log in for 47 minutes"}
**Author:** {Name}

---

## Summary

One paragraph: what broke, how long it was broken, how it was fixed.

## Timeline

All times in {timezone}.

| Time | Event |
|------|-------|
| HH:MM | {First signal — alert fired / user reported / monitoring detected} |
| HH:MM | {Investigation began} |
| HH:MM | {Root cause identified} |
| HH:MM | {Mitigation applied — service restored} |
| HH:MM | {Permanent fix deployed} |
| HH:MM | {Incident closed — monitoring confirms stability} |

## Root Cause

What systemic failure allowed this to happen?

**Not:** "John deployed bad code."
**Instead:** "The deploy pipeline had no automated rollback, and the staging environment did not mirror production config."

Be specific. Trace the chain of causation.

## What Went Well

- {Thing that helped — e.g., "Alert fired within 2 minutes of the error spike"}
- {Thing that helped — e.g., "Team coordinated quickly in Slack"}

## What Went Wrong

- {Thing that failed — e.g., "No automated rollback was available"}
- {Thing that failed — e.g., "Staging did not catch the issue because it uses a different database"}

## Prevention Actions

| Action | Owner | Deadline | Status |
|--------|-------|----------|--------|
| {Specific, actionable item} | {Name} | {Date} | Pending |
| {Specific, actionable item} | {Name} | {Date} | Pending |
| {Specific, actionable item} | {Name} | {Date} | Pending |

**Rule:** Every prevention action must be specific (not "improve monitoring"), assigned to a person (not "the team"), and have a deadline.

## Lessons Learned

What did this incident teach us that we didn't know before?
