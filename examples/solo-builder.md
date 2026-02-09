# Example: The Solo Builder

> **Context**: You are building a SaaS product alone. You want speed, but you know that "just hacking it" will lead to a rewrite in 3 months.

## The Friction Points

1. **Context Switching**: You are the PM, Dev, designer, and QA.
2. **Memory Leaks**: You forget why you wrote that complex reducer last week.
3. **Over-Engineering**: No one is there to say "You don't need Kubernetes".

---

## A Day in the Life (with PWP)

### 9:00 AM — Pick What Matters
You open your plan registry and pick the highest-priority item. No Jira. No sprint ceremonies. Just a markdown file with clear priorities.

### 9:05 AM — Write the 5-Line Plan
Before touching code, you fill out the [Solo Plan Template](../templates/solo-plan-template.md):

```
Feature: Add Stripe webhook handler for subscription renewals
Why:     Users on monthly plans aren't getting renewed — revenue leak
Files:   api/webhooks/stripe.ts, lib/subscription.ts, types/billing.ts
Verify:  Send test webhook via Stripe CLI → subscription renews → DB updated
Risk:    Existing webhook handler might conflict with new event types
```

Time spent: **2 minutes**. Bugs prevented: **at least 1**.

### 9:10 AM — Code
You create a feature branch (`feature/stripe-renewal-webhook`), implement the plan, and commit atomically:

```bash
git checkout -b feature/stripe-renewal-webhook
# ... implement ...
git commit -m "feat(billing): handle subscription.renewed webhook event"
```

### 10:30 AM — Quick Ship Verification
Build passes? Ship it.

```bash
npm run build  # Exit code 0 ✓
git merge --no-ff feature/stripe-renewal-webhook
git branch -d feature/stripe-renewal-webhook
```

### 10:35 AM — Next Task
On to the next plan. No standups. No PR reviews. No waiting.

---

## The "5-Minute Plan" Pattern

Not every feature needs a formal `PLAN-{NNN}` document. For changes under 2 hours, the solo plan template is enough.

**When to use a full plan:**
- Multi-day features
- Architectural changes
- Anything touching auth, payments, or data models

**When to use the 5-line plan:**
- Single-session features
- Bug fixes where you already understand the root cause
- UI changes with clear scope

---

## When to Branch vs. Direct Commit

```
Is it a typo, config tweak, or single-file doc update?
  └── YES → Commit directly to main
  └── NO  → Does it touch more than 2 files?
              └── YES → Create a feature branch
              └── NO  → Will it take more than 30 minutes?
                          └── YES → Create a feature branch
                          └── NO  → Commit directly to main
```

---

## Verification: Two-Tier System

As a solo builder, you don't need CI/CD to stay disciplined. Use the [Solo Verification Checklist](../templates/solo-verification-checklist.md):

| Mode | When | What |
|---|---|---|
| **Quick Ship** | Every commit during dev | `npm run build` passes → ship |
| **Production Gate** | Before deploy or release | Full checklist: build + types + lint + visual + critical paths |

The key insight: **don't slow down during development, but never skip verification before production**.

---

## Your AI Copilot as Your Team

When you work alone, your AI agent fills the roles you're missing:

- **It's your code reviewer**: Give it the `ai-agent-protocol.skill.md` and let it draft plans before coding.
- **It's your junior dev**: It writes code, you review. Never merge AI output without reading it.
- **It's your rubber duck**: Explain your plan to it. If the AI asks clarifying questions, your plan has gaps.

---

## What You Skip

- **Pull Requests**: You merge your own branches immediately.
- **Detailed Jira Tickets**: The plan file is the ticket.
- **Formal QA**: You test critical paths, not edge cases.
- **Staging Environment**: Localhost is your staging. Production gets a smoke test.
- **Sprint Ceremonies**: Your plan registry is your backlog. Ship when ready.

---

## What You Never Skip

- **The 5-line plan**: Even 2 minutes of planning prevents 2 hours of rework.
- **Build verification**: If it doesn't build, it doesn't merge.
- **Commit messages**: Future-you is your most important teammate. Write for them.
- **The Production Gate**: Before deploying, run the full checklist. Every. Single. Time.
