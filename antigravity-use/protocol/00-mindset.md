# 00. Mindset: The Enterprise Quality Bar

> **Goal:** Internalize non-negotiable standards before writing a single line of code.

This protocol assumes you are building **production-ready software**. Every decision—from file structure to commit message to pixel spacing—is made to a professional standard.

## Architecture
- **Separation of concerns**: Business logic, UI, data access, and configuration live in distinct layers.
- **No god files**: If a file exceeds ~500 lines, decompose it.
- **Type safety everywhere**: Strict TypeScript. No `any` escape hatches in production code.
- **Single source of truth**: Define constants, config, types, and schemas once. Import everywhere.
- **Error boundaries**: catch every async chain. Wrap every UI tree. Timeout every API call.

## Code Quality
- **Self-documenting code**: Comments explain *why*, not *what*. If you need a comment to explain *what*, rewrite the code.
- **Consistent naming**: 
  - `camelCase` for functions/variables
  - `PascalCase` for components/types
  - `SCREAMING_SNAKE` for constants
- **No dead code**: Remove unused imports and unreachable branches before commit.
- **DRY with judgment**: Extract when logic is duplicated 3+ times. Do not extract prematurely.

## UI & UX
- **Premium aesthetics**: Curated palettes, modern typography, smooth micro-animations. No browser defaults.
- **Responsive default**: Layouts work from 320px mobile to 2560px ultrawide.
- **State handling**: Every data component handles Loading, Empty, and Error states gracefully.
- **Accessibility**: Semantic HTML, keyboard nav, ARIA labels, sufficient contrast.

## Performance
- **Lazy-load**: Code-split routes and heavy modules (3D engines, PDF gens).
- **Debounce input**: Search, resize, and scroll handlers must be throttled or debounced.
- **Memoize**: Use `useMemo`/`useCallback` where profiling justifies it.
- **Optimize assets**: Compress images, tree-shake bundles, preload critical fonts.

## Security
- **No client secrets**: API keys live on the server or in `.env` (excluded from git).
- **Sanitize input**: Prevent XSS in rendering and injection in database writes.
- **Auth enforcement**: Check permissions on the backend, not just by hiding UI elements.

---

**Related:** [01-Planning](./01-planning.md) · [02-Execution](./02-execution.md) · [07-Testing](./07-testing.md) · [AI Agent Mindset](./ai-agents/00-agent-mindset.md) · [Quick Reference](../templates/quick-reference.md)
