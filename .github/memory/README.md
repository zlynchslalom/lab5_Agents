# Working Memory System

## Purpose

This directory implements a **working memory system** for tracking development discoveries, patterns, decisions, and lessons learned during iterative development with AI coding assistants. It bridges the gap between persistent project guidelines and ephemeral development work.

## Memory Types

### Persistent Memory
**Location**: `.github/copilot-instructions.md` and documentation files (`docs/`)

- Foundational principles and workflows
- Project-wide coding standards
- Architecture decisions
- Testing strategies
- Long-term guidelines that rarely change

### Working Memory
**Location**: `.github/memory/`

- Session-specific discoveries
- Code patterns identified during development
- Decision rationale during active work
- Temporary notes and findings
- Accumulated learnings over time

## Directory Structure

```
.github/memory/
├── README.md                    # This file - explains the system
├── session-notes.md             # Historical session summaries (COMMITTED)
├── patterns-discovered.md       # Accumulated code patterns (COMMITTED)
└── scratch/
    ├── .gitignore               # Ignores all files in scratch/
    └── working-notes.md         # Active session notes (NOT COMMITTED)
```

## File Descriptions

### `session-notes.md` (Committed to Git)
**Purpose**: Document completed development sessions for future reference

**Use When**:
- Ending a development session
- Completing a major feature or fix
- Reaching a stable checkpoint

**Content**: Summarized outcomes, key decisions, and learnings from each session

**Why Committed**: Provides historical context for future AI interactions and developers

---

### `patterns-discovered.md` (Committed to Git)
**Purpose**: Document recurring code patterns, anti-patterns, and best practices discovered during development

**Use When**:
- You identify a pattern that should be consistently applied
- You discover a common mistake and its solution
- You make an architectural decision that affects multiple files

**Content**: Pattern name, context, problem, solution, examples, and related files

**Why Committed**: Teaches AI assistants project-specific conventions beyond general guidelines

---

### `scratch/working-notes.md` (NOT Committed)
**Purpose**: Active scratchpad for current session work-in-progress

**Use When**:
- Starting a new task or debugging session
- Tracking hypotheses during TDD cycles
- Recording observations during linting or refactoring
- Noting blockers and next steps

**Content**: Current task, approach, findings, decisions, blockers, next steps

**Why Not Committed**: Keeps active work ephemeral and prevents noise in git history. Key findings get promoted to `session-notes.md` at session end.

---

## Workflow Integration

### During TDD Workflow (Red-Green-Refactor)

**Active Session** (`scratch/working-notes.md`):
1. **Red Phase**: Note the failing test and expected behavior
2. **Green Phase**: Document implementation approach and any surprises
3. **Refactor Phase**: Record patterns discovered or improved
4. **Between Tests**: Note decisions that affect other parts of the codebase

**End of Session** (`session-notes.md` + `patterns-discovered.md`):
- Summarize which tests were fixed and patterns used
- Document any new patterns discovered
- Record decisions that future work should follow

### During Linting Workflow

**Active Session** (`scratch/working-notes.md`):
1. **Run Lint**: Copy error categories and counts
2. **Analyze**: Note patterns in errors (e.g., "all unused vars are test fixtures")
3. **Fix**: Document systematic approach (e.g., "removing unused imports first")
4. **Verify**: Note any new errors introduced

**End of Session** (`patterns-discovered.md`):
- Document common lint error patterns and their fixes
- Record project-specific lint configuration decisions

### During Debugging Workflow

**Active Session** (`scratch/working-notes.md`):
1. **Isolate**: Document symptoms and reproduction steps
2. **Hypothesize**: Record theories about root cause
3. **Test**: Note which hypotheses were confirmed or rejected
4. **Fix**: Document the actual root cause and solution

**End of Session** (`session-notes.md` + `patterns-discovered.md`):
- Summarize the bug and fix for future reference
- If bug reveals a pattern, document in patterns file

### During Integration Testing

**Active Session** (`scratch/working-notes.md`):
1. **Test Flows**: List user flows being tested
2. **Issues Found**: Document unexpected behaviors
3. **Fixes Applied**: Note what was changed and why
4. **Verification**: Check off which flows now work

**End of Session** (`session-notes.md`):
- Summarize integration issues found and resolved
- Document any changes to testing approach

## How AI Uses This Memory

### Context-Aware Suggestions
When you ask GitHub Copilot for help:
- AI reads `patterns-discovered.md` to understand project-specific conventions
- AI references `session-notes.md` to see recent work and decisions
- AI avoids suggesting patterns that were previously rejected
- AI applies solutions that worked in similar situations

### Continuity Across Sessions
Even if you start a new conversation:
- Historical patterns remain available
- Previous decisions are respected
- Similar problems get consistent solutions

### Learning from Feedback
As you work:
- Document what works → AI suggests similar approaches
- Document what failed → AI avoids those approaches
- Document exceptions → AI understands project nuances

## Best Practices

### Writing Good Working Notes
✅ **Do**:
- Be specific: "Toggle always returns true instead of toggling" not "Toggle broken"
- Include code snippets or line references
- Note why decisions were made, not just what was done
- Record failed approaches so you don't repeat them

❌ **Don't**:
- Write essays - keep notes concise and scannable
- Document every tiny change - focus on meaningful discoveries
- Copy-paste entire files - link to them instead
- Leave TODO items in working notes - move to issues or session notes

### Promoting Findings from Scratch to Permanent
At the end of each session, review `scratch/working-notes.md`:

1. **Extract Key Findings** → Add to `session-notes.md`
2. **Identify Patterns** → Add to `patterns-discovered.md`
3. **Archive or Clear** → Either save the working notes with a session date or clear them for the next session

### Pattern Documentation
When documenting a pattern in `patterns-discovered.md`:
- Give it a descriptive name
- Explain the context where it applies
- Show both problem and solution
- Provide a concrete code example
- Link to files where it's used

## Example Workflow

### Starting a Session
```markdown
# scratch/working-notes.md

## Current Task
Fix failing DELETE endpoint tests

## Approach
1. Read test to understand expected behavior
2. Implement endpoint
3. Handle 404 case
4. Test edge cases

## Key Findings
- (empty - will fill as I work)
```

### During Work
```markdown
## Key Findings
- DELETE requires ID validation before array.splice
- Must return 404 if todo not found
- Array.splice(index, 1) removes in-place
```

### Ending Session
Move findings to `session-notes.md`:
```markdown
## Session: DELETE Endpoint Implementation - Jan 22, 2025

### What Was Accomplished
- Implemented DELETE /api/todos/:id endpoint
- Added 404 handling for missing todos
- All DELETE tests now passing

### Key Findings
- Array.splice requires finding index first
- Always validate resource exists before deletion
- Return appropriate HTTP status codes (204 vs 404)
```

If a pattern emerged, add to `patterns-discovered.md`:
```markdown
## Pattern: Resource Deletion with Validation

**Context**: API endpoints that delete resources by ID

**Problem**: Need to handle both successful deletion and missing resources

**Solution**: 
1. Find resource by ID
2. Return 404 if not found
3. Remove from array
4. Return 204 No Content on success

**Example**: See `packages/backend/src/app.js` DELETE /api/todos/:id
```

## Summary

- **Persistent Memory** = Long-term principles (copilot-instructions.md)
- **Working Memory** = Active discoveries (.github/memory/)
- **Committed Files** = Historical record (session-notes.md, patterns-discovered.md)
- **Scratch Files** = Ephemeral notes (scratch/working-notes.md)
- **AI Reads All** = Provides context-aware, consistent suggestions
- **You Update Both** = Keep memory fresh and relevant

This system makes your AI assistant smarter over time by learning from your project-specific experiences while keeping active work organized and manageable.
