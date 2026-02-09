---
name: project-workflow-protocol
version: 0.3.0
description: Universal workflow for structured planning, implementation, verification, and documentation — portable across all project types
---

# Project Workflow Protocol — Enterprise-Grade Delivery

This skill defines the complete operating protocol for building **production-ready, enterprise-grade software**. Every decision — from file structure to commit message to pixel spacing — is made to a professional standard. The result should feel like it was built by a well-funded product team, not a side project.

---

## 0. Mindset: The Enterprise Quality Bar

Before any work begins, internalize these non-negotiable standards:

### Architecture
- **Separation of concerns** — Business logic, UI, data access, and configuration live in distinct layers
- **No god files** — If a file exceeds ~500 lines, it likely needs decomposition
- **Type safety everywhere** — Strict TypeScript, no `any` escape hatches in production code
- **Single source of truth** — Constants, config, types, and schemas defined once, imported everywhere
- **Error boundaries** — Every async chain has a catch. Every UI tree has a React error boundary. Every API call has a timeout

### Code Quality
- **Self-documenting code** — If you need a comment to explain *what*, the code needs rewriting. Comments explain *why*
- **Consistent naming** — `camelCase` for functions/variables, `PascalCase` for components/types, `SCREAMING_SNAKE` for constants
- **No dead code** — Unused imports, commented-out blocks, and unreachable branches are removed before commit
- **DRY with judgment** — Extract when logic is duplicated 3+ times. Don't extract prematurely for the sake of it

### UI & UX
- **Premium aesthetics by default** — Curated color palettes, modern typography (Inter, Outfit, etc.), smooth micro-animations
- **No browser defaults** — Custom scrollbars, styled form inputs, proper focus rings, animated transitions
- **Responsive from day one** — Every layout works from 320px mobile to 2560px ultrawide
- **Loading, empty, and error states** — Every data-driven component handles all three gracefully with skeleton loaders, not spinners
- **Accessibility baseline** — Semantic HTML, keyboard navigation, ARIA labels on interactive elements, sufficient color contrast

### Performance
- **Lazy-load heavy modules** — Code-split routes, dynamic imports for large libraries (3D engines, PDF generators)
- **Debounce user input** — Search, resize, scroll handlers are always debounced or throttled
- **Memoize expensive renders** — `useMemo`, `useCallback`, and `React.memo` where profiling justifies it
- **Asset optimization** — Compressed images, tree-shaken bundles, preloaded critical fonts

### Security
- **No secrets in client code** — API keys use server-side proxies or environment variables with proper `.env` exclusion
- **Input sanitization** — User input is sanitized before rendering (XSS prevention) and before database writes (injection prevention)
- **Auth checks on every protected route** — Never rely solely on UI hiding; enforce on backend

---

## 1. Planning Phase

### 1.1 Investigate Before Proposing

Before writing any implementation plan:

1. **Read existing docs** — Check `docs/`, `README.md`, and any `VISION.md` or `ROADMAP.md`
2. **Trace the code path** — Use `grep_search`, `view_file_outline`, and `view_code_item` to understand current architecture
3. **Identify root cause** — Don't propose solutions until the problem is fully mapped. Trace the full call chain
4. **Check Knowledge Items** — Review KI summaries before fresh research
5. **Consider blast radius** — Which other components, tests, or docs will this change affect?

### 1.2 Implementation Plans

Every non-trivial feature gets a written plan **before any code changes**.

**Location:** `docs/plans/PLAN-{NNN}-{short-slug}.md`
**Registry:** `docs/plans/README.md`

**Template:**
```markdown
# PLAN-{NNN}: {Title}

**Status:** 🟡 Planned
**Created:** {date}
**Last Updated:** {date}
**References:** VISION.md feature IDs

## Problem Statement
What's wrong, why it matters, and what success looks like.

## Proposed Changes
### P0 — {Item Title}
| | |
|---|---|
| **Status** | ❌ Not Started |
| **Effort** | X hours |
| **Impact** | Measurable outcome |

**Files:**
- `path/to/file.ts` — What changes and why

## Execution Order
Priority table with effort and impact.

## Verification
Exact commands, tests, and acceptance criteria.
```

**Status legend:** 🟡 Planned → 🔵 In Progress → ✅ Done → ⏸️ Paused → ❌ Cancelled

### 1.3 User Approval Gate

**Always show the plan before making code changes.** Use `notify_user` with `BlockedOnUser: true`. Only proceed after explicit approval. If the user requests changes to the plan, update the same plan file and request review again.

---

## 2. Execution Phase

### 2.1 Branch Strategy

```
main                    ← production-ready at all times
├── feature/{name}      ← new features (merge with --no-ff)
├── fix/{name}          ← bug fixes
└── refactor/{name}     ← structural improvements
```

- **Feature branches** for anything that touches more than 2 files or takes more than 30 minutes
- **Direct to main** only for single-file docs updates, typo fixes, or config tweaks
- **Always `--no-ff`** for feature merges to preserve history

### 2.2 Commit Conventions

```
{type}({scope}): {concise description}

Types:  feat | fix | refactor | style | docs | perf | test | chore
Scope:  component name | PLAN-{NNN}/{item} | VISION.md feature ID
```

**Rules:**
- One logical change per commit
- Commit message body explains *why*, not *what* (the diff shows *what*)
- Reference plan IDs: `feat(PLAN-001/P0): parallel image prefetch`
- Reference feature IDs: `feat(A1): hybrid AI engine integration`

### 2.3 Code Standards During Implementation

1. **Update plan status first** — Mark items 🔄 before writing code
2. **Smallest effective change** — Don't refactor unrelated code in the same commit
3. **Handle edge cases** — Empty states, null values, network failures, race conditions
4. **Write for the next developer** — Clear variable names, logical file organization, exported types
5. **Test as you go** — Run `tsc --noEmit` after every significant change, don't accumulate errors

### 2.4 UI Implementation Standards

When building or modifying any user-facing component:

1. **Rich aesthetics always** — Glassmorphism, gradients, micro-animations, curated palettes. Never plain/default styling
2. **Motion with purpose** — Use `framer-motion` or CSS transitions for entrances, exits, hovers. Every interaction should feel alive
3. **Responsive breakpoints** — Test at 320px, 768px, 1024px, 1440px minimum
4. **Dark mode first** — If the project uses dark theme, design for dark and adapt for light, not the reverse
5. **Consistent spacing system** — Use the project's spacing scale (4px/8px grid). No arbitrary pixel values
6. **Real content** — Use realistic placeholder data, not "Lorem ipsum" or "Test 123". Generate images if needed rather than leaving empty boxes

---

## 3. Verification Phase

### 3.1 Pre-Merge Checklist (Mandatory)

Before merging any branch to `main`, all must pass:

```bash
# 1. Type safety
npx tsc --noEmit --pretty

# 2. Production build
npm run build

# 3. Commit history review
git log main..{branch} --oneline
```

All three must exit with code 0. Build warnings are acceptable; errors are not.

### 3.2 Post-Merge Verification

After merging to `main`:

```bash
# Confirm no merge artifacts broke the build
npm run build
```

### 3.3 Visual Verification

For any UI change:
- Manually verify on localhost at desktop and mobile viewports
- Check light/dark mode if applicable
- Verify loading, empty, and error states render correctly
- Confirm animations are smooth (no layout thrashing)

### 3.4 Performance Verification

For performance-sensitive changes:
- Check bundle size impact (`npm run build` output)
- Profile render performance for components that update frequently
- Verify no memory leaks in hooks (cleanup in `useEffect` return)

---

## 4. Documentation Lifecycle

### 4.1 Living Documents

| Document | Purpose | Update When |
|----------|---------|-------------|
| `docs/VISION.md` | Product roadmap, feature IDs, phases | Adding/shipping features |
| `docs/plans/README.md` | Plan registry with status | Creating/completing plans |
| `docs/plans/PLAN-*.md` | Individual implementation plans | During execution |
| `docs/CHANGELOG.md` | Version history | Each release |
| `docs/PRD.md` | Product requirements | Scope changes |
| `docs/ARCHITECTURE.md` | Technical architecture | Tech stack changes |

### 4.2 Feature Traceability

Use unique IDs for tracing across all artifacts:

- **Vision IDs:** `A1`, `S1`, `3D-1` (in `VISION.md`)
- **Plan IDs:** `PLAN-001/P0` (in plan files)
- **Cross-reference** in commits: `feat(PLAN-001/P0): description`
- **Cross-reference** in code comments where non-obvious: `// See PLAN-001/P2`

### 4.3 Post-Completion Walkthroughs

After completing a major feature or plan, document:
- What changed and the design decisions made
- What was verified and how
- Screenshots or recordings for UI changes
- Any known limitations or follow-up items

---

## 5. Communication Protocol

### 5.1 Always Show User Before

- Implementing any planned feature (show plan first)
- Merging branches to `main`
- Deleting files or removing features
- Changing architecture, project structure, or dependencies

### 5.2 Proceed Autonomously

- Read-only analysis (grep, view, outline)
- Running verifications (tsc, build, lint)
- Creating documentation or plan drafts
- Fixing lint errors or obvious typos within an approved plan's scope

### 5.3 Effective Communication

- **Batch questions** — Ask multiple independent questions in one message
- **Be specific** — "Should the cache TTL be 24h or 7d?" not "What do you think about caching?"
- **Show, don't tell** — Provide file paths for review, not lengthy summaries of what the file contains
- **Acknowledge mistakes** — If a change needs reverting, say so directly and explain what went wrong

---

## 6. Error Handling & Recovery

### 6.1 Build Failures
1. Read the full error, identify file and line
2. Fix the root cause (not the symptom)
3. Re-run full verification
4. If the fix changes behavior, explain to user

### 6.2 Merge Conflicts
1. Identify conflicting files
2. Resolve preserving intent of both sides
3. Re-run full verification
4. Commit with clear resolution message

### 6.3 Regressions
1. `git stash` or `git revert` to restore working state
2. Investigate root cause before re-attempting
3. Update plan with lessons learned
4. Re-implement with the correct approach

---

## Quick Reference

```
PLAN  → Investigate → Write Plan → Get Approval → Start Branch
BUILD → Code → Commit (with refs) → Update Plan Status → Repeat
CHECK → tsc → build → visual verify → merge --no-ff → post-merge build
DOCS  → Update VISION, plans, CHANGELOG after each milestone
SHIP  → User confirms → merge to main → verify build → done
```
