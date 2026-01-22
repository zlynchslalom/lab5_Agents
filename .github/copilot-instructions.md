---
description: "Global instructions for GitHub Copilot when working with this TODO application project"
---

# TODO Application - Copilot Instructions

## Project Context

This is a full-stack TODO application with:
- **Frontend**: React application with modern UI
- **Backend**: Express.js REST API
- **Development Philosophy**: Iterative, feedback-driven development with strong emphasis on testing
- **Current Phase**: Backend stabilization and frontend feature completion

## Documentation References

Refer to these documentation files for detailed guidance:

- [docs/project-overview.md](../docs/project-overview.md) - Architecture, tech stack, and project structure
- [docs/testing-guidelines.md](../docs/testing-guidelines.md) - Test patterns and standards
- [docs/workflow-patterns.md](../docs/workflow-patterns.md) - Development workflow guidance

Always consult these files when making architectural decisions or implementing features.

## Development Principles

### Test-Driven Development (TDD)
Follow the Red-Green-Refactor cycle:
1. **Red**: Write a failing test that defines the desired behavior
2. **Green**: Write minimal code to make the test pass
3. **Refactor**: Improve code quality while keeping tests green

### Incremental Changes
- Make small, testable modifications
- Each change should have a clear, verifiable outcome
- Avoid large, sweeping changes that are hard to debug

### Systematic Debugging
- Use test failures as diagnostic guides
- Isolate issues through targeted test cases
- Fix root causes, not symptoms

### Validation Before Commit
- All tests must pass
- No lint errors or warnings
- Code must meet project standards

## Testing Scope

This project uses **unit tests and integration tests ONLY**:

### Backend Testing
- **Framework**: Jest + Supertest
- **Focus**: API endpoint testing, business logic validation
- **Test Location**: `packages/backend/__tests__/`

### Frontend Testing
- **Framework**: React Testing Library
- **Focus**: Component behavior, user interactions, integration with state
- **Test Location**: `packages/frontend/src/__tests__/`

### Manual Testing
- Browser testing for full UI verification
- End-to-end user flows validated manually

### ⚠️ Important Constraints
**DO NOT suggest or implement**:
- E2E test frameworks (Playwright, Cypress, Selenium)
- Browser automation tools
- Any testing beyond unit/integration scope

**Reason**: This lab focuses on unit and integration testing patterns. E2E testing adds complexity that is out of scope for the learning objectives.

## Testing Approach by Context

### Backend API Changes
**Always use Test-Driven Development**:
1. **Write test FIRST**: Create Jest test defining expected API behavior
2. **Run test**: Verify it fails (RED)
3. **Implement**: Write minimal code to pass the test (GREEN)
4. **Refactor**: Improve implementation while keeping tests green

### Frontend Component Features
**Always use Test-Driven Development**:
1. **Write test FIRST**: Create React Testing Library test for component behavior
2. **Run test**: Verify it fails (RED)
3. **Implement**: Write minimal code to pass the test (GREEN)
4. **Refactor**: Improve implementation while keeping tests green
5. **Manual verification**: Test full UI flows in browser

**This is true TDD**: Test first, then write code to pass the test.

## Workflow Patterns

### 1. TDD Workflow (Primary Development Pattern)
```
Write/Fix Test → Run → Fail (RED) → Implement → Pass (GREEN) → Refactor
```
- Start with a failing test that describes the desired behavior
- Implement only what's needed to pass the test
- Refactor for quality without changing behavior
- Repeat for each new feature or bug fix

### 2. Code Quality Workflow
```
Run Lint → Categorize Issues → Fix Systematically → Re-validate
```
- Run linters before commits
- Group similar errors for batch fixing
- Fix one category at a time
- Verify no new issues introduced

### 3. Integration Workflow
```
Identify Issue → Debug → Test → Fix → Verify End-to-End
```
- Reproduce the issue consistently
- Write test that captures the problem
- Fix the root cause
- Verify across the full stack

## Agent Usage

This project uses specialized agents for specific workflows:

### `tdd-developer` Agent
**Use for**:
- Writing new tests (unit or integration)
- Implementing features using TDD cycle
- Debugging test failures
- Refactoring while maintaining test coverage
- Any work following Red-Green-Refactor pattern

**Example**: "Write a test for the DELETE /todos/:id endpoint, then implement it"

### `code-reviewer` Agent
**Use for**:
- Addressing ESLint errors and warnings
- Code quality improvements
- Code review and refactoring suggestions
- Identifying code smells and anti-patterns
- Ensuring adherence to project standards

**Example**: "Review and fix all lint errors in the frontend"

### Default Copilot Agent
**Use for**:
- General questions about the project
- Documentation updates
- Configuration changes
- Exploratory tasks

## Memory System

This project uses a working memory system to track development discoveries and patterns:

### Persistent Memory
**Location**: This file (`.github/copilot-instructions.md`) and documentation files (`docs/`)
- Foundational principles and workflows that rarely change
- Project-wide coding standards and architecture
- Long-term guidelines for development

### Working Memory
**Location**: `.github/memory/` directory
- **Session Notes** (`session-notes.md`): Historical session summaries (committed to git)
- **Patterns Discovered** (`patterns-discovered.md`): Accumulated code patterns and decisions (committed to git)
- **Scratch Notes** (`scratch/working-notes.md`): Active session work-in-progress (NOT committed to git)

### Usage During Development
- **During Active Work**: Take notes in `.github/memory/scratch/working-notes.md`
  - Track current task, approach, findings, and blockers
  - Record decisions and next steps
  - Keep ephemeral notes that don't belong in git history

- **At End of Session**: Promote key findings to permanent memory
  - Summarize outcomes in `.github/memory/session-notes.md`
  - Document recurring patterns in `.github/memory/patterns-discovered.md`
  - Clear or archive scratch notes for next session

- **AI References**: GitHub Copilot reads these files to provide context-aware suggestions
  - Applies project-specific patterns consistently
  - Avoids suggesting previously-rejected approaches
  - Maintains continuity across development sessions

**See**: `.github/memory/README.md` for detailed memory system documentation

## Workflow Utilities

### GitHub CLI Commands

Use these commands for workflow automation (available in all modes):

#### List Open Issues
```bash
gh issue list --state open
```

#### Get Issue Details
```bash
gh issue view <issue-number>
```

#### Get Issue with Comments
```bash
gh issue view <issue-number> --comments
```

### Issue Management
- The main exercise issue will have **"Exercise:"** in the title
- Steps are posted as **comments** on the main issue
- Use these commands when `/execute-step` or `/validate-step` prompts are invoked
- Always check issue comments for the latest instructions

## Git Workflow

### Conventional Commits
Use conventional commit format for all commits:

```
<type>: <description>

[optional body]
[optional footer]
```

**Types**:
- `feat:` - New feature
- `fix:` - Bug fix
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks, dependencies
- `docs:` - Documentation changes
- `refactor:` - Code refactoring without behavior change
- `style:` - Code formatting (no logic change)
- `perf:` - Performance improvements

**Examples**:
```bash
feat: add DELETE endpoint for todos
fix: resolve CORS issue in backend
test: add unit tests for todo validation
chore: update dependencies
```

### Branch Strategy
- **Feature branches**: `feature/<descriptive-name>`
- **Bug fixes**: `fix/<descriptive-name>`
- **Main branch**: `main` (protected, requires PR)

### Commit Workflow
1. **Stage all changes**: `git add .`
2. **Commit with message**: `git commit -m "type: description"`
3. **Push to branch**: `git push origin <branch-name>`

### Pre-Commit Checklist
- [ ] All tests pass (`npm test`)
- [ ] No lint errors (`npm run lint`)
- [ ] Changes are staged (`git add .`)
- [ ] Commit message follows conventional format
- [ ] Pushing to correct branch

## Code Style Guidelines

### Backend (Express.js)
- Use async/await for asynchronous operations
- Always handle errors with try-catch blocks
- Use descriptive variable and function names
- Keep route handlers thin, business logic in separate functions
- Return consistent response formats

### Frontend (React)
- Use functional components with hooks
- Keep components focused and single-purpose
- Extract reusable logic into custom hooks
- Use prop-types or TypeScript for type safety
- Follow React Testing Library best practices

## Common Patterns

### Adding a New Backend Endpoint (TDD)
1. Write test in `packages/backend/__tests__/app.test.js`
2. Run tests to see failure (RED)
3. Implement endpoint in `packages/backend/src/app.js`
4. Run tests to verify success (GREEN)
5. Refactor if needed while keeping tests green

### Adding a New Frontend Component (TDD)
1. Write test in `packages/frontend/src/__tests__/`
2. Run tests to see failure (RED)
3. Implement component in `packages/frontend/src/`
4. Run tests to verify success (GREEN)
5. Refactor and manually test in browser

## Project-Specific Reminders

- This is a **learning lab** focused on TDD and testing patterns
- Emphasize the process over the final product
- Document decisions and reasoning
- When in doubt, write a test first
- Keep the testing scope focused (no e2e frameworks)
