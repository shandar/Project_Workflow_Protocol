# 02. Execution Phase

> **Goal:** Implement the plan with precision and traceability.

## 2.1 Branch Strategy

The repo structure is simple but strict:

```
main                    ← production-ready at all times
├── feature/{name}      ← new features (merge with --no-ff)
├── fix/{name}          ← bug fixes
├── refactor/{name}     ← structural improvements
└── docs/{name}         ← documentation updates
```

- **Feature branches**: Required for anything touching >2 files or taking >30 mins.
- **Direct to main**: Only allowed for single-file doc updates, typo fixes, or minor config tweaks.
- **Merge Style**: Always use `--no-ff` for feature merges to preserve history.

> **Solo Mode:** Direct-to-main is acceptable for changes touching ≤2 files that take under 30 minutes. Use feature branches for anything experimental or multi-file — they let you pause mid-feature to hotfix `main` without messy stashing.

## 2.2 Commit Conventions

Format: `type(scope): concise description`

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `style`: Formatting, missing semi-colons, etc.
- `docs`: Documentation only changes
- `perf`: A code change that improves performance
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools

**Scope**:
- Component name
- PLAN ID (e.g., `PLAN-001`)
- Feature ID (e.g., `A1`)

**Rules**:
- One logical change per commit.
- Commit body explains *why*, not *what*.
- Reference plan IDs: `feat(PLAN-001): parallel image prefetch`

## 2.3 Code Standards

1. **Update plan status first**: Mark items as In Progress (`🔄`) in your plan file.
2. **Smallest effective change**: Do not refactor unrelated code in a feature branch.
3. **Handle edge cases**: Nulls, network failures, race conditions, empty states.
4. **Write for the next dev**: Clear variable names, logical organization.
5. **Test as you go**: Run `tsc --noEmit` (or equivalent) after every significant change.

## 2.4 UI Implementation Standards

1. **Rich aesthetics**: Glassmorphism, gradients, micro-animations. No default styling.
2. **Motion with purpose**: `framer-motion` or CSS transitions for all interactions.
3. **Responsive**: Test at 320px, 768px, 1024px, 1440px.
4. **Dark mode first**: Design for dark, adapt for light.
5. **Real content**: Use realistic mock data, never "Lorem ipsum" or empty boxes.

---

**Related:** [01-Planning](./01-planning.md) · [03-Verification](./03-verification.md) · [07-Testing](./07-testing.md) · [08-Deployment](./08-deployment.md) · [AI Execution Rules](./ai-agents/03-execution-rules.md) · [Branch Strategy](../templates/branch-strategy.md)
