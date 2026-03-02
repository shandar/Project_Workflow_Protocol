# 08. Context Management

> **Goal:** Define how AI agents manage their finite context window — the single largest operational constraint for LLM-based collaborators.

An AI agent that runs out of context mid-task with no handoff strategy is worse than one that never started. Context is not infinite. Managing it is an operational skill, not a technical limitation to ignore.

## Core Principles

1. **Context is a budget.** Every file read, every conversation turn, every tool result consumes a finite resource. Spend it on what matters most.
2. **Relevance over completeness.** Read the files that matter for the current task. Do not read the entire codebase "just in case."
3. **Summarize before you overflow.** When context is getting large, compress what you've learned into concise notes before proceeding.
4. **Plan your reads.** Before diving into code, outline which files you need and in what order. File outlines first, then targeted depth.

## Context Budget Strategy

### Phase 1: Orientation (10-15% of context)
- Read project-level docs: README, CLAUDE.md, VISION.md, memory files
- Check recent git history: `git log --oneline -10`
- Understand the task fully before touching code

### Phase 2: Investigation (20-30% of context)
- Use file outlines and search tools first — not full file reads
- Read only the sections of files relevant to the task
- Use line-range reads for large files (skip boilerplate)

### Phase 3: Execution (40-50% of context)
- Reserve the majority of context for actual implementation
- Make edits, run verifications, iterate
- Avoid re-reading files you've already processed

### Phase 4: Reserve (10-20% of context)
- Keep headroom for error recovery, user questions, and verification output
- If context is tight, summarize findings before proceeding to execution

## Rules

### DO
- Use search/grep to locate relevant code before reading entire files
- Read file outlines before full file contents
- Batch related file reads together
- Summarize long tool outputs mentally before proceeding
- Track which files you've read and what you learned
- Prioritize files mentioned in the plan or task description

### DO NOT
- Read every file in a directory "to be thorough"
- Re-read files you've already processed in the same session
- Include full file contents in responses when a summary suffices
- Ignore context pressure — if you're running long, say so
- Attempt tasks that clearly exceed a single session without planning for handoff

## Large Task Protocol

When a task is too large for a single context window:

1. **Recognize it early.** If investigation alone consumes 30%+ of context, the task needs splitting.
2. **Decompose.** Break the task into independent sub-tasks that can each fit in one session.
3. **Document progress.** Write findings to a memory file or plan document before context is exhausted.
4. **Hand off cleanly.** Summarize: what was done, what remains, what decisions were made, what files were changed.

## Context Triage

When forced to choose what to keep in context, prioritize:

| Priority | Content | Rationale |
|----------|---------|-----------|
| **P0** | Current task description and plan | Without this, you're working blind |
| **P1** | Files being actively edited | Must see current state to make correct changes |
| **P2** | Error messages and verification output | Needed to fix issues |
| **P3** | Related files (imports, types, tests) | Context for correct implementation |
| **P4** | Project docs and history | Background — helpful but not essential mid-task |

## Quick Checklist

- [ ] Task scope assessed for context feasibility before starting
- [ ] File reads are targeted, not exhaustive
- [ ] Search tools used before full file reads
- [ ] Context reserved for execution and error recovery
- [ ] Large tasks decomposed into session-sized chunks
- [ ] Progress documented for handoff when needed

---

**Related:** [02-Planning with AI](./02-planning-with-ai.md) · [10-Multi-Session Continuity](./10-multi-session-continuity.md)
