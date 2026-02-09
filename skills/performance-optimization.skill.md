---
name: performance-optimization
version: 0.3.0
description: Performance investigation and optimization protocol for AI agents — measure first, optimize second, verify always.
extends: Project Workflow Protocol
---

# Performance Optimization Skill

This skill defines how to investigate and fix performance issues. The cardinal rule: **never optimize on vibes.** Measure, identify the bottleneck, fix it, prove it's faster.

## Performance Mindset

- **Measure before optimizing.** Intuition about performance is wrong more often than it's right. Profile first.
- **Optimize the bottleneck.** Making a fast operation faster doesn't help. Find the slow operation.
- **Premature optimization is real.** Only optimize when there's a measured problem or a known-critical path.
- **Verify the improvement.** Before/after numbers or it didn't happen.

## Investigation Protocol

### Step 1: Define the Problem
- What is slow? (Page load, API response, render, build)
- How slow is it? (Actual numbers: "3.2 seconds" not "slow")
- What is the target? ("Under 1 second" not "faster")

### Step 2: Measure Current State
| Area | How to Measure |
|------|---------------|
| **Page load** | Lighthouse, WebPageTest, browser DevTools Performance tab |
| **Core Web Vitals** | LCP, FID/INP, CLS via Lighthouse or web-vitals library |
| **API response** | Network tab timing, server-side logging |
| **Render performance** | React DevTools Profiler, browser Performance tab |
| **Bundle size** | `npm run build` output, `npx bundlephobia` for individual packages |
| **Memory** | DevTools Memory tab, heap snapshots |
| **Database** | Query EXPLAIN plans, connection pool monitoring |

### Step 3: Identify the Bottleneck
Common bottleneck hierarchy:
1. **Network** — too many requests, large payloads, no caching
2. **Data** — slow queries, over-fetching, N+1 patterns
3. **Rendering** — unnecessary re-renders, layout thrashing, heavy DOM
4. **Compute** — expensive calculations on the main thread
5. **Assets** — uncompressed images, unminified JS, missing CDN

### Step 4: Fix the Bottleneck
Apply the simplest effective fix:

| Bottleneck | Common Fixes |
|-----------|-------------|
| **Large bundle** | Code splitting, dynamic imports, tree shaking, drop unused deps |
| **Slow page load** | Lazy loading, preload critical resources, image optimization |
| **Unnecessary re-renders** | `useMemo`, `useCallback`, `React.memo` (only where profiling shows need) |
| **Slow API** | Caching (Redis, HTTP cache), pagination, field selection |
| **N+1 queries** | Batch queries, eager loading, DataLoader pattern |
| **Large images** | WebP/AVIF format, responsive srcset, lazy loading |
| **Heavy computation** | Web Workers, server-side processing, caching results |
| **Layout thrashing** | Batch DOM reads and writes, use `transform` instead of `top/left` |

### Step 5: Verify Improvement

```markdown
## Performance Fix: {description}

**Before:** {metric} = {value}
**After:** {metric} = {value}
**Improvement:** {percentage}%
**Target met:** Yes / No
**Method:** {how you measured — tool, conditions}
```

## Web Performance Targets

| Metric | Good | Needs Work | Poor |
|--------|------|-----------|------|
| **LCP** (Largest Contentful Paint) | < 2.5s | 2.5-4.0s | > 4.0s |
| **INP** (Interaction to Next Paint) | < 200ms | 200-500ms | > 500ms |
| **CLS** (Cumulative Layout Shift) | < 0.1 | 0.1-0.25 | > 0.25 |
| **TTFB** (Time to First Byte) | < 800ms | 800-1800ms | > 1800ms |
| **Bundle size** (JS, gzipped) | < 100KB | 100-300KB | > 300KB |

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Do This Instead |
|-------------|---------------|----------------|
| Memoizing everything | Adds memory overhead, obscures code | Profile first, memoize only measured bottlenecks |
| Optimizing render count | Renders are cheap; layout and paint are expensive | Profile actual paint/layout cost |
| Adding a cache without TTL | Stale data bugs, memory leaks | Always set expiration |
| Lazy loading everything | Hurts initial experience for critical content | Lazy load below-fold and secondary content only |
| Compressing at runtime | CPU cost on every request | Compress at build time, serve static assets |

## Rules for AI Agents

1. **Always measure before suggesting optimizations.** No "this should be memoized" without profiling evidence.
2. **Report before/after numbers.** An optimization without measurement is an opinion.
3. **Don't optimize in the same commit as a feature.** Performance changes are separate concerns.
4. **Flag trade-offs.** Caching adds staleness risk. Code splitting adds complexity. Be explicit.
