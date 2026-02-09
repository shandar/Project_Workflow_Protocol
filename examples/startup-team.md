# Example: The Startup Team (3-8 People)

> **Context**: You typically have 2 senior devs, 1 junior, and a founder who codes sometimes. You need to ship fast but can't afford technical debt that slows you down.

## The Friction Points

1. **Onboarding**: New hires take weeks to understand the "hidden rules".
2. **Review Bottlenecks**: Seniors are stuck reviewing basic style errors.
3. **"It works on my machine"**: Inconsistent environments.

## How PWP Solves This

### 1. The Protocol as Onboarding
New hires read `protocol/00-mindset.md` and know exactly what is expected. No "unspoken rules".

### 2. Planning as async Alignment
Anyone can propose a feature by writing a `PLAN`. The team reviews the Markdown file asynchronously. Result: Fewer meetings, clearer requirements.

### 3. Pre-Merge Checklist
The `verification-checklist.md` is pasted into every PR description.
- Juniors learn self-verification.
- Seniors trust that basics (lint, build, types) are green before reviewing logic.

### 4. AI Consistency
Everyone uses the same AI skill file. The AI produces code that looks like it was written by the same senior engineer, regardless of who prompted it.

## The Compromises

- **Verification**: automated CI is set up (GitHub Actions) to enforce `npm run build` and `npm run lint`.
- **docs**: `VISION.md` is updated weekly, but deep architecture docs are only written for complex modules.
