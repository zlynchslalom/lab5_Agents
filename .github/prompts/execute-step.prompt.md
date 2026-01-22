---
description: "Execute instructions from the current GitHub Issue step"
agent: "tdd-developer"
tools: ["search", "read", "edit", "execute", "web", "todo"]
---

# Execute GitHub Issue Step

Execute activities from a GitHub Issue step following Test-Driven Development workflow.

## Issue Information

Issue Number: ${input:issue-number:(Optional) Issue number, or leave blank to auto-detect}

## Instructions

Follow these steps systematically:

### 1. Find the Issue

If issue number was not provided:
- Use `gh issue list --state open` to find the exercise issue
- The main exercise issue will have "Exercise:" in the title
- Extract the issue number from the list

If issue number was provided:
- Use that issue number directly

### 2. Get Issue Content with Comments

Run:
```bash
gh issue view <issue-number> --comments
```

This will show the issue body and all comments, which contain the step-by-step instructions.

### 3. Parse the Latest Step Instructions

- Read through the issue and comments to find the most recent step that needs execution
- Steps are marked with headings like "# Step 5-0:", "# Step 5-1:", etc.
- Each step contains:
  - **:book: Context**: Background information
  - **:keyboard: Activity**: Actions to perform
  - **:white_check_mark: Success Criteria**: How to verify completion

### 4. Execute Each Activity Systematically

For each `:keyboard: Activity:` section:

1. **Use TDD Workflow** (Red-Green-Refactor):
   - If implementing new features: Write tests FIRST, then implement
   - If fixing failing tests: Analyze failures, fix code, verify tests pass
   - Run tests after each change
   - Refactor while keeping tests green

2. **Document Work** in `.github/memory/scratch/working-notes.md`:
   - Note current task and approach
   - Record findings and decisions
   - Track which activities are complete

3. **Follow Testing Constraints**:
   - Use Jest (backend) and React Testing Library (frontend)
   - NO E2E frameworks (Playwright, Cypress, Selenium)
   - For UI flows, recommend manual browser testing

4. **Make Incremental Changes**:
   - Small, testable steps
   - Run tests frequently
   - Verify each change works before moving to next

### 5. Verify Completion

After executing all activities:
- Run all tests: `npm test`
- Check for errors: `npm run lint` (if step requires)
- Manually test in browser if UI changes were made

### 6. Update Working Memory

Add notes to `.github/memory/scratch/working-notes.md`:
```markdown
## Step Completed
[Step number and description]

## Activities Executed
- [List activities completed]

## Findings
- [Key discoveries]
- [Patterns identified]
- [Issues encountered and resolved]

## Status
Ready for validation
```

### 7. Inform User of Next Steps

**DO NOT COMMIT OR PUSH CHANGES**

Tell the user:
```
✅ Step activities completed!

Next steps:
1. Review the changes made
2. Run /validate-step to check success criteria
3. If validation passes, run /commit-and-push to save your work
```

## Important Guidelines

- **TDD First**: Always write tests before implementation for new features
- **Incremental Progress**: Complete activities one at a time
- **Test Coverage**: Ensure tests pass after each change
- **No E2E Frameworks**: Stay within Jest/RTL scope
- **Separate Workflows**: This prompt handles execution only, not commits
- **Memory System**: Document work for context and continuity

## Example Execution Flow

1. Find exercise issue: `gh issue list --state open`
2. Get step instructions: `gh issue view 42 --comments`
3. Parse "Step 5-1" instructions
4. Execute Activity 1: Write test for POST endpoint
5. Execute Activity 2: Implement POST endpoint to pass test
6. Execute Activity 3: Verify all tests pass
7. Document in working-notes.md
8. Inform user to run `/validate-step 5-1`

Remember: You are in TDD Developer mode. Follow Red-Green-Refactor cycle and write tests first!
