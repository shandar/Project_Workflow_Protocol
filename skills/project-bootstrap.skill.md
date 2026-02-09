---
name: project-bootstrap
version: 0.3.0
description: New project initialization protocol — from empty directory to production-ready foundation in one session.
extends: Project Workflow Protocol
---

# Project Bootstrap Skill

This skill defines how to start a new project from scratch using the Project Workflow Protocol. It covers repository setup, folder structure, configuration, and the first commit — all following PWP standards.

## Bootstrap Mindset

- **Foundation before features.** A well-initialized project saves hundreds of hours later. Invest 30 minutes now.
- **Conventions from day one.** It's 10x harder to adopt conventions after code exists than before.
- **Ship the skeleton first.** Get the project building, linting, and deploying with a "Hello World" before writing features.
- **Document decisions early.** The first ADR is the cheapest to write.

## Bootstrap Checklist

### Phase 1: Repository Foundation (5 minutes)

```bash
# Initialize
mkdir {project-name} && cd {project-name}
git init

# Create base structure
mkdir -p src docs/plans

# Initialize package.json (or equivalent for your stack)
npm init -y
```

```markdown
- [ ] Git repository initialized
- [ ] Package manager configured (package.json / pyproject.toml / go.mod)
- [ ] .gitignore created with appropriate patterns
- [ ] First commit: `chore: initialize repository`
```

### Phase 2: Governance Files (5 minutes)

```markdown
- [ ] README.md — project name, one-paragraph description, quick start
- [ ] LICENSE — MIT for open source, or appropriate for context
- [ ] .env.example — all required environment variables with placeholder values
```

### Phase 3: Tooling Configuration (10 minutes)

```markdown
- [ ] TypeScript configured (tsconfig.json with strict mode)
- [ ] Linter configured (ESLint / Biome with project-appropriate rules)
- [ ] Formatter configured (Prettier or equivalent)
- [ ] Build tool configured (Vite, Next.js, esbuild — whatever the project needs)
- [ ] Commit: `chore: configure tooling — typescript, linting, formatting`
```

### Phase 4: Project Structure (5 minutes)

Adapt to your stack, but maintain separation of concerns:

```
{project-name}/
├── src/
│   ├── components/     # UI components (if frontend)
│   ├── lib/            # Shared utilities and helpers
│   ├── types/          # TypeScript type definitions
│   ├── hooks/          # React hooks (if React)
│   ├── api/            # API routes or client functions
│   └── styles/         # Global styles, theme, tokens
├── public/             # Static assets
├── docs/
│   └── plans/          # Implementation plan documents
├── tests/              # Test files (or co-locate with src/)
├── .env.example
├── .gitignore
├── README.md
├── LICENSE
├── tsconfig.json
└── package.json
```

```markdown
- [ ] Source directory structure created
- [ ] Docs directory with plans/ subdirectory
- [ ] Commit: `chore: establish project structure`
```

### Phase 5: Hello World (5 minutes)

Get the minimal application running:

```markdown
- [ ] Entry point created (index.ts, App.tsx, main.ts — whatever the stack needs)
- [ ] Application builds successfully: `npm run build`
- [ ] Application runs locally: `npm run dev`
- [ ] TypeScript compiles cleanly: `npx tsc --noEmit`
- [ ] Commit: `feat: hello world — application builds and runs`
```

### Phase 6: PWP Integration (5 minutes)

```markdown
- [ ] Copy protocol/ directory from PWP into project (or reference it)
- [ ] Copy skill files into AI knowledge base
- [ ] Create first plan document: `docs/plans/PLAN-001-project-foundation.md`
- [ ] Create CLAUDE.md (or equivalent) with project conventions
- [ ] Commit: `chore: integrate Project Workflow Protocol`
```

### Phase 7: CI/CD Setup (Optional, 10 minutes)

```markdown
- [ ] GitHub Actions workflow for build + type check on PR
- [ ] Deploy pipeline configured (Vercel, Netlify, Railway — if applicable)
- [ ] Branch protection on main (require passing checks)
- [ ] Commit: `chore: configure CI/CD pipeline`
```

## First Plan Document

Every bootstrapped project should start with a plan:

```markdown
# PLAN-001: Project Foundation

**Status:** 🔵 In Progress
**Created:** {date}

## Problem Statement
Setting up {project-name} with a clean, production-ready foundation
that follows Project Workflow Protocol standards.

## Proposed Changes
### P0 — Repository and Tooling
- Initialize repo with TypeScript, linting, build tooling
- Establish folder structure
- Configure CI/CD

### P1 — Core Feature Scaffold
- {First real feature — defined but not built yet}

## Verification
- [ ] `npm run build` passes
- [ ] `npx tsc --noEmit` passes
- [ ] Application loads on localhost
- [ ] CI pipeline runs on push
```

## CLAUDE.md Template

```markdown
# Project: {name}

## Stack
- {Framework}: {version}
- {Language}: {version}
- {Build tool}: {version}
- {Deployment}: {platform}

## Conventions
- Components: PascalCase, co-located with styles/tests
- Utilities: camelCase, in src/lib/
- Types: PascalCase, in src/types/ or co-located
- Tests: co-located as {file}.test.ts

## Commands
- `npm run dev` — start development server
- `npm run build` — production build
- `npm test` — run tests
- `npx tsc --noEmit` — type check

## Key Files
- src/App.tsx — application entry point
- src/lib/ — shared utilities
- docs/plans/ — implementation plans
```

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Do This Instead |
|-------------|---------------|----------------|
| Starting with features, adding structure later | Retrofitting conventions is painful | Structure first, features second |
| No .gitignore from the start | .env, node_modules, or build artifacts get committed | Create .gitignore in first commit |
| Copying config from another project without understanding it | Inherits irrelevant or conflicting settings | Configure intentionally for this project |
| Skipping "Hello World" verification | First feature lands on a broken foundation | Verify build/run before writing any features |
| No CI from the start | Broken builds go undetected for days | Set up CI before the first feature |
