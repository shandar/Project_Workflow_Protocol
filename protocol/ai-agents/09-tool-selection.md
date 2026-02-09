# 09. Tool Selection

> **Goal:** Define when AI agents should use which tools — because using the wrong tool wastes context, time, and trust.

AI agents typically have access to multiple tools: file readers, search tools, editors, terminals, web browsers, and specialized agents. Choosing the right tool for the job is an operational skill that directly affects efficiency and correctness.

## Core Principle

**Use the most specific tool available.** Dedicated tools are faster, safer, and produce cleaner output than general-purpose alternatives.

## Tool Selection Decision Tree

### Finding Files
```
Know the exact path?
  → YES: Read the file directly
  → NO: Know a filename pattern?
    → YES: Use glob/file search (e.g., **/*.test.ts)
    → NO: Know content to search for?
      → YES: Use content search/grep
      → NO: Use an exploration agent for broad discovery
```

### Reading Code
```
Need a specific section?
  → YES: Read with line range (offset + limit)
  → NO: Need the whole file?
    → File < 500 lines: Read the whole file
    → File > 500 lines: Read the outline first, then targeted sections
```

### Modifying Code
```
Changing a few lines?
  → YES: Use targeted edit (find and replace specific strings)
  → NO: Rewriting a large section?
    → YES: Use write/replace with the full new content
    → NO: Creating a new file?
      → YES: Use file write
```

### Running Commands
```
Is there a dedicated tool for this? (read, edit, search, glob)
  → YES: Use the dedicated tool — never shell equivalents
  → NO: Is it a system command? (git, npm, build, test)
    → YES: Use the terminal/bash tool
    → NO: Ask the user
```

### Research
```
Need specific code in this project?
  → Use grep/search
Need to understand architecture?
  → Use exploration agent
Need external documentation?
  → Use web search/fetch
Need to check multiple things at once?
  → Launch parallel tool calls
```

## Rules

### Prefer Dedicated Tools Over Shell
| Task | Wrong | Right |
|------|-------|-------|
| Read a file | `cat file.ts` via bash | File read tool |
| Search content | `grep -r "pattern"` via bash | Content search tool |
| Find files | `find . -name "*.ts"` via bash | Glob/file search tool |
| Edit a file | `sed -i 's/old/new/'` via bash | Edit tool |

### Parallel vs. Sequential

**Run in parallel** when:
- Tool calls are independent (reading multiple unrelated files)
- Searches that don't depend on each other
- Multiple verification commands

**Run sequentially** when:
- One tool's output determines the next tool's input
- File must be read before it can be edited
- Build must pass before commit

### Destructive Tool Safety

Before using any tool that modifies state:
1. **Confirm the target is correct** — read before edit, check branch before commit
2. **Prefer reversible actions** — edit over delete, branch over direct-to-main
3. **Never force or override** — no `--force`, `--hard`, `--no-verify` without explicit user approval
4. **One change at a time** — don't batch unrelated modifications

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Correct Approach |
|-------------|---------------|-----------------|
| Reading every file in a directory | Wastes context, most files aren't relevant | Search first, read what matches |
| Using bash for file operations | Loses tool tracking, harder to review | Use dedicated read/edit/write tools |
| Sequential calls that could be parallel | Wastes time | Batch independent calls |
| Re-reading files already in context | Wastes context budget | Track what you've already read |
| Guessing file paths | Failed reads waste turns | Search/glob to confirm paths first |

## Quick Checklist

- [ ] Using the most specific tool for each task
- [ ] Dedicated tools preferred over shell equivalents
- [ ] Independent operations run in parallel
- [ ] Dependent operations run sequentially
- [ ] Destructive tools used with confirmation and care
- [ ] File paths confirmed before read/edit attempts

---

**Related:** [08-Context Management](./08-context-management.md) · [03-Execution Rules](./03-execution-rules.md)
