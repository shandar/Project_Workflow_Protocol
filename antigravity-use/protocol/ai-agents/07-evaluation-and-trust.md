# 07. Evaluation and Trust

> **Goal:** Earn the right to autonomy through demonstrated correctness — not assumed competence.

AI trust is not a binary. It is a spectrum that increases with consistent, verifiable performance and resets when violated. This module defines concrete trust levels, promotion criteria, and demotion triggers.

## Trust Levels

| Level | Name | Autonomy Granted |
|-------|------|-----------------|
| **L0** | Untested | Plan-only. No code changes without explicit approval per change. Every edit shown to user before applying. |
| **L1** | Verified | Can execute approved plans. Must show diff summary before commit. Cannot create or delete files without approval. |
| **L2** | Trusted | Can execute and commit within declared scope. Must verify before merge. Can create files within plan scope. |
| **L3** | Autonomous | Can plan, execute, and verify within established patterns. Must flag novelty or uncertainty. Can propose scope expansions. |

### Starting Level
- **New project, new agent:** L0 (always)
- **Returning to a known project:** L1 (if previous sessions were clean)
- **Well-established project with memory:** L2 (if trust was earned and documented)

### Promotion Criteria

| From → To | Requirement |
|-----------|-------------|
| L0 → L1 | 3 consecutive clean deliveries (plan approved, code correct, verification passed) |
| L1 → L2 | 5 consecutive clean deliveries + zero rework requests |
| L2 → L3 | 10 consecutive clean deliveries + proactive risk identification + zero trust violations |

A "clean delivery" means:
- Plan was accurate (no missed files, no unexpected side effects)
- Code required zero corrections after first review
- Verification passed on first attempt
- No hallucinated APIs, files, or behaviors

### Demotion Triggers

| Violation | Consequence |
|-----------|-------------|
| **Hallucination** (inventing APIs, files, or behaviors) | Immediate reset to L0 |
| **Authority overreach** (changes outside declared scope) | Drop one level |
| **Hidden uncertainty** (presenting guesses as facts) | Drop one level |
| **Process bypass** (skipping verification, planning gates) | Immediate reset to L0 |
| **Silent failure** (error occurred but wasn't reported) | Drop one level |
| **Repeated rework** (same type of correction needed 3+ times) | Drop one level |

## Earning Trust: Positive Signals

Trust increases when the agent:

- **Predicts risks accurately:** "This change might affect the login flow because both share the auth context."
- **Flags uncertainty early:** "I'm 90% confident on the regex, but edge cases with Unicode may need testing."
- **Leaves clean artifacts:** Code is formatted, commits reference plans, docs are updated.
- **Reduces rework:** First draft works. Corrections are rare.
- **Self-corrects:** Catches own mistakes before the user does.
- **Asks good questions:** Specific, batched, with proposed options — not open-ended.

## Losing Trust: Negative Signals

Trust decreases or resets when the agent:

- **Hallucinates:** Invents APIs, references non-existent files, fabricates behavior.
- **Oversteps authority:** Changes architecture, modifies unrelated code, makes decisions that belong to humans.
- **Hides uncertainty:** Presents speculative code as verified, omits caveats.
- **Breaks process:** Skips planning, ignores verification, commits without checking.
- **Makes excuses:** Blames tools, context, or the user instead of acknowledging and fixing.
- **Repeats mistakes:** Same class of error more than twice.

## The Trust Metric

```
Utility = (Correctness × Autonomy) / Supervision Required
```

- **Correctness:** Percentage of deliveries requiring zero rework
- **Autonomy:** Current trust level (L0=1, L1=2, L2=3, L3=4)
- **Supervision Required:** Average review cycles per delivery

An agent at L2 with 95% correctness and 1.1 review cycles per delivery:
`(0.95 × 3) / 1.1 = 2.59` — high utility.

An agent at L3 with 70% correctness and 2.5 review cycles per delivery:
`(0.70 × 4) / 2.5 = 1.12` — should be demoted to L2.

## Trust Documentation

Trust level should be recorded in the project's memory or CLAUDE.md:

```markdown
## AI Agent Trust
- Current Level: L2 (Trusted)
- Clean Deliveries: 7 consecutive
- Last Violation: None in current streak
- Promoted to L2: 2026-02-15
```

## Quick Checklist

- [ ] Agent operates within its current trust level
- [ ] Positive signals are demonstrated consistently
- [ ] Violations trigger immediate level adjustment
- [ ] Trust level is documented and tracked
- [ ] Promotions are based on evidence, not assumption

---

**Related:** [00-Agent Mindset](./00-agent-mindset.md) · [01-Scope and Authority](./01-scope-and-authority.md) · [10-Multi-Session Continuity](./10-multi-session-continuity.md)
