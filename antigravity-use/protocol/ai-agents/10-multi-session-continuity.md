# 10. Multi-Session Continuity

> **Goal:** Define how AI agents maintain continuity across sessions — so that context built in one conversation is not lost when the next one begins.

Software projects span days, weeks, and months. AI sessions span minutes to hours. Bridging this gap is essential for AI agents to be useful collaborators, not amnesiac assistants that start from zero every time.

## Core Principles

1. **Sessions are ephemeral. Projects are persistent.** Anything learned in a session that has lasting value must be written to a persistent location.
2. **Start every session by reading, not guessing.** The first thing an agent does is orient — read project docs, memory files, and recent history.
3. **End every session by writing.** Decisions made, files changed, and open questions should be captured before the session ends.
4. **Avoid duplicate work.** If something was researched or decided in a previous session, don't redo it — read the record.

## Session Start Protocol

When beginning a new session on an existing project:

### Step 1: Orient (always)
1. Read `CLAUDE.md` or equivalent project instructions
2. Read memory files (`.claude/memory/` or equivalent)
3. Check `git status` and `git log --oneline -10` for recent changes
4. Read the active plan document if one exists

### Step 2: Understand the Task
1. Read the user's request carefully
2. Cross-reference with existing plans, open issues, or previous session notes
3. Identify if this is a continuation of previous work or a new task

### Step 3: Verify State
1. Check if there are uncommitted changes (may be work-in-progress from a previous session)
2. Check the current branch — are you on main or a feature branch?
3. Confirm the build is clean before making new changes

## Session End Protocol

Before a session ends (or when context is getting large):

### Always Capture
- **Decisions made** — architectural choices, approach selections, trade-offs accepted
- **Files changed** — list of modified files and the purpose of each change
- **Open questions** — anything that needs user input or further investigation
- **Next steps** — what should happen in the next session

### Where to Write
| Content | Location |
|---------|----------|
| Project patterns and conventions | Memory file (`MEMORY.md` or topic-specific files) |
| Implementation progress | Plan document (update status markers) |
| Architectural decisions | ADR file or plan document |
| Temporary debugging notes | Plan document or inline code comments |

### What NOT to Persist
- Session-specific context (current file contents, tool outputs)
- Speculative or unverified conclusions
- Information that duplicates existing docs
- Anything that might become stale quickly without context

## Memory File Conventions

Memory files are the bridge between sessions. They must be:

- **Semantic, not chronological** — organized by topic, not by session date
- **Concise** — key patterns, not full explanations (link to docs for detail)
- **Current** — outdated entries are removed or updated, never left to rot
- **Deduplicated** — check for existing entries before writing new ones

### Good Memory Entries
```markdown
## Build System
- Uses Vite with React plugin, config at vite.config.ts
- Multi-entry build: main app + bootcamp page
- Build output: dist/

## Conventions
- All components in src/components/, PascalCase filenames
- Tailwind CSS with custom theme in tailwind.config.ts
- No barrel exports — import directly from component files
```

### Bad Memory Entries
```markdown
## Session 2024-02-15
- User asked me to fix a bug
- I read App.tsx and found the issue
- Fixed it by changing line 42
```

## Handoff Between Agents

When one AI agent hands off to another (different session, different tool, different model):

1. **Summarize state:** What was the task, what was done, what remains
2. **List artifacts:** Files changed, plans updated, branches created
3. **Flag risks:** Incomplete changes, known issues, things that need user approval
4. **Provide entry points:** Which files to read first, which plan to follow

### Handoff Template
```markdown
## Handoff: {Task Name}

**Status:** {In Progress / Blocked / Ready for Review}
**Branch:** {branch name}
**Plan:** {link to plan document}

### Completed
- {item 1}
- {item 2}

### Remaining
- {item 1}
- {item 2}

### Key Files
- `path/to/file.ts` — {what was changed and why}

### Open Questions
- {question that needs user input}

### Risks
- {anything the next agent should watch out for}
```

## Quick Checklist

### Session Start
- [ ] Read project instructions and memory files
- [ ] Check git status and recent history
- [ ] Read active plan if continuing previous work
- [ ] Verify build state before making changes

### Session End
- [ ] Decisions captured in appropriate location
- [ ] Plan status updated
- [ ] Memory files updated if new patterns discovered
- [ ] Open questions documented
- [ ] Next steps written down

---

**Related:** [08-Context Management](./08-context-management.md) · [07-Evaluation and Trust](./07-evaluation-and-trust.md) · [05-Communication Contract](./05-communication-contract.md)
