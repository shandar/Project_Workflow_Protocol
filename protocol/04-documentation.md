# 04. Documentation Lifecycle

> **Goal:** Documentation is a living part of the codebase, not an afterthought.

## 4.1 Living Documents

| Document | Purpose | Update When |
|----------|---------|-------------|
| `docs/VISION.md` | Product roadmap, feature IDs | Adding/shipping features |
| `docs/plans/README.md` | Plan registry & status | Creating/completing plans |
| `docs/plans/PLAN-*.md` | Implementation details | During execution |
| `docs/CHANGELOG.md` | Version history | Each release |
| `docs/PRD.md` | Requirements | Scope changes |
| `docs/ARCHITECTURE.md` | Tech stack & diagrams | System changes |

## 4.2 Feature Traceability

Use unique IDs to trace intent from vision to code:

- **Vision IDs**: `A1`, `S1` (in `VISION.md`)
- **Plan IDs**: `PLAN-001/P0` (in plan files)
- **Commits**: `feat(PLAN-001/P0): description`
- **Code Comments**: `// See PLAN-001/P2` (where non-obvious)

## 4.3 Post-Completion Walkthroughs

After completing a major feature or plan, create a **Walkthrough Artifact**:

- **What changed**: Design decisions made.
- **Verification**: What was tested and how.
- **Evidence**: Screenshots or recordings for UI changes.
- **Follow-up**: Known limitations or future work.

---

**Related:** [01-Planning](./01-planning.md) · [05-Communication](./05-communication.md) · [AI Communication](./ai-agents/05-communication-contract.md) · [ADR Template](../templates/adr-template.md) · [Changelog Template](../templates/changelog-template.md)
