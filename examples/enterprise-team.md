# Example: The Enterprise Squad

> **Context**: You are part of a larger organization (50+ engineers). Security, compliance, and long-term maintainability are paramount. Turnover is real; code must survive its author.

---

## The Friction Points

1. **Silos**: Ops, Dev, and QA don't talk until release day — then everything breaks.
2. **Zombie Code**: Features that no one understands but everyone is afraid to touch.
3. **AI Risk**: Fear that AI will introduce IP violations, security holes, or untraceable code.
4. **Compliance Burden**: Auditors need traceability from requirement to deployment.
5. **Onboarding Cost**: New hires take 3-6 months to become productive because tribal knowledge lives in Slack threads.

---

## RACI Matrix: PWP Roles

| Activity | Tech Lead | Dev | AI Agent | QA | Security |
|----------|-----------|-----|----------|----|----------|
| Write implementation plan | **A** (Approves) | **R** (Responsible) | **C** (Consulted — drafts) | **I** (Informed) | **I** |
| Approve plan | **R** | **I** | — | **C** | **C** (for security-relevant) |
| Write code | **I** | **R** | **R** (within scope) | **I** | **I** |
| Code review | **R** | **R** (peer) | **C** (static analysis) | **I** | **R** (security-critical paths) |
| Pre-merge verification | **I** | **R** | **R** (automated checks) | **A** | **I** |
| Deploy to staging | **A** | **R** | — | **R** (smoke test) | **I** |
| Deploy to production | **A** | **R** | — | **R** (verify) | **C** |
| Incident response | **R** (leads) | **R** (on-call) | **C** (diagnostics) | **I** | **R** (if security incident) |
| Postmortem | **A** | **R** | **C** (data gathering) | **R** | **R** (if applicable) |

> **R** = Responsible (does the work), **A** = Accountable (final decision), **C** = Consulted, **I** = Informed

---

## How PWP Solves Each Friction Point

### 1. Breaking Silos: Shared Protocol = Shared Language

**Before PWP:** Ops writes runbooks. Dev writes READMEs. QA writes test plans. Nobody reads each other's docs.

**After PWP:** Everyone follows the same protocol structure:
- Plans live in `docs/plans/PLAN-*.md` — readable by all roles
- Deployment checklists use `templates/deployment-checklist.md` — Ops and Dev use the same checklist
- Recovery follows `protocol/06-recovery.md` — incident severity, response steps, and postmortems are standardized

### 2. Eliminating Zombie Code: Traceability

Every commit links to a `PLAN`. Every `PLAN` links to a `VISION` ID. Auditors can trace a line of code back to the business requirement in seconds.

```
Business Requirement (VISION.md: A3)
  → Implementation Plan (PLAN-017/P0)
    → Branch (feature/PLAN-017-user-export)
      → Commits (feat(PLAN-017/P0): batch CSV export)
        → PR (verified against deployment-checklist.md)
          → Deployment (staging → production)
```

When code has no traceability chain, it's a candidate for removal. No more "we can't delete this because we don't know what depends on it."

### 3. AI Guardrails: Trust But Verify

The `protocol/ai-agents/*` rules are strictly enforced:

| AI Trust Level | What AI Can Do | Verification Required |
|----------------|----------------|----------------------|
| **L0 — Untested** | Read-only analysis, draft plans | Everything reviewed |
| **L1 — Verified** | Implement scoped tasks, write tests | PR review + build pass |
| **L2 — Trusted** | Multi-file features, refactoring | PR review (can be lighter) |
| **L3 — Autonomous** | Bug fixes, doc updates, routine tasks | Post-merge spot check |

AI agents start at L0. Promotion requires tracked clean deliveries (see `protocol/ai-agents/07-evaluation-and-trust.md`). Demotion is immediate on security violation or silent failure.

**Compliance-critical rule:** AI-generated code must reference a plan ID in the commit. No plan = no merge.

### 4. Compliance Traceability

For regulated industries (FinTech, HealthTech, GovTech), PWP provides an audit trail:

| Auditor Question | PWP Answer | Evidence Location |
|------------------|-----------|-------------------|
| "Why was this change made?" | Plan document | `docs/plans/PLAN-NNN.md` |
| "Who approved it?" | Plan approval gate | Git history / PR approvals |
| "Was it tested?" | Verification checklist | PR template checkboxes, CI logs |
| "Can you roll it back?" | Rollback plan | `templates/deployment-checklist.md` |
| "What happened during the outage?" | Incident postmortem | `templates/incident-postmortem.md` |
| "How are dependencies managed?" | Audit schedule | `templates/dependency-audit.md` |

### 5. Onboarding: Protocol as Training

New hire onboarding checklist:

1. **Day 1**: Read `protocol/00-mindset.md` (15 min) — understand the quality bar
2. **Day 1**: Read `templates/quick-reference.md` (5 min) — one-page protocol summary
3. **Day 2**: Read `protocol/01-planning.md` through `05-communication.md` (45 min)
4. **Day 3**: Shadow a PR review using the code review skill (`skills/code-review.skill.md`)
5. **Week 1**: Write first plan using `templates/plan-template.md`, get it reviewed
6. **Week 2**: First solo feature with full protocol compliance

**Result:** New engineers are productive in 2 weeks, not 3 months. The protocol is the documentation.

---

## Phased Rollout for Enterprise Adoption

Don't try to adopt everything at once. Roll out PWP in phases:

### Phase 1: Foundation (Week 1-2)
- [ ] Copy `protocol/` and `templates/` into the repo
- [ ] Team reads `00-mindset.md` and `templates/quick-reference.md`
- [ ] Adopt commit conventions (`type(scope): description`)
- [ ] Adopt pre-merge checklist (`templates/verification-checklist.md`)

### Phase 2: Planning Discipline (Week 3-4)
- [ ] All new features require a plan document
- [ ] Plans must be approved before code starts
- [ ] Introduce PR template (`.github/pull_request_template.md`)

### Phase 3: AI Integration (Week 5-6)
- [ ] Install AI agent skill files into team's LLM tools
- [ ] All AI starts at L0 trust level
- [ ] AI-generated code must reference plan IDs

### Phase 4: Full Protocol (Week 7-8)
- [ ] Incident response follows `protocol/06-recovery.md`
- [ ] Dependency audits scheduled per `templates/dependency-audit.md`
- [ ] Deployment checklist enforced for all production deploys
- [ ] Postmortems required for P0/P1 incidents

---

## Tool Integration

PWP is tool-agnostic but integrates cleanly with enterprise stacks:

| Tool | PWP Integration |
|------|----------------|
| **GitHub / GitLab** | PR template, branch naming, commit conventions |
| **Jira / Linear** | Plan IDs map to ticket IDs (`PLAN-001` ↔ `ENG-1234`) |
| **Slack / Teams** | Incident communication follows `06-recovery.md` severity templates |
| **CI/CD (GitHub Actions, Jenkins)** | Pre-merge checklist as automated gates |
| **AI (Cursor, Copilot, Claude)** | Skill files in agent knowledge base |
| **Monitoring (Datadog, Sentry)** | Alert thresholds defined in `08-deployment.md` |
| **Compliance (SOC2, HIPAA)** | Traceability chain satisfies audit evidence requirements |

---

## The Enforcement

- **Strict CI**: PRs cannot be merged without passing the Protocol Verification Suite
- **Code Owners**: Critical paths (auth, payments, infra) require approval from specific leads
- **Versioned Protocol**: The team explicitly upgrades PWP versions (v0.2 → v0.3) as a team decision — never silently
- **Regular Audits**: Monthly dependency audit, quarterly security audit, annual protocol review
- **Blameless Postmortems**: Every P0/P1 incident gets a postmortem within 48 hours — focused on systemic fixes, never individual blame
