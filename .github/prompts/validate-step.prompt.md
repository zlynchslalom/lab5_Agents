---
description: "Validate that all success criteria for the current step are met"
agent: "code-reviewer"
tools: ["search", "read", "execute", "web", "todo"]
---

# Validate Step Completion

Verify that all success criteria for a specific GitHub Issue step have been met.

## Step Information

Step Number: ${input:step-number:Enter the step number (e.g., 5-0, 5-1, 5-2)}

## Instructions

Follow these steps to validate the current step's completion:

### 1. Validate Step Number

Ensure a step number was provided in the format "X-Y" (e.g., "5-0", "5-1", "5-2").

If not provided or invalid format, **STOP and ask the user for the step number**.

### 2. Find the Exercise Issue

Use GitHub CLI to find the main exercise issue:
```bash
gh issue list --state open
```

Look for the issue with "Exercise:" in the title. Extract the issue number.

### 3. Get Issue Content with Comments

Run:
```bash
gh issue view <issue-number> --comments
```

This retrieves the full issue body and all comments containing step instructions.

### 4. Locate the Specified Step

Search through the issue content for:
```
# Step ${step-number}:
```

For example, if step-number is "5-1", search for:
```
# Step 5-1:
```

Extract the entire step section, including:
- **:book: Context**: Background information
- **:keyboard: Activity**: What was supposed to be done
- **:white_check_mark: Success Criteria**: What to validate

### 5. Extract Success Criteria

From the step section, find the "**:white_check_mark: Success Criteria:**" section.

This will contain a checklist of items that must be complete, such as:
- Tests pass
- Endpoints return expected responses
- Code follows specific patterns
- No lint errors
- Specific functionality works

### 6. Validate Each Criterion

For each success criterion, check the current workspace state:

**Example Criteria and How to Validate**:

**"All backend tests pass"**:
```bash
cd packages/backend && npm test
```
✅ Pass: All tests green
❌ Fail: Any tests failing

**"No ESLint errors in backend"**:
```bash
cd packages/backend && npm run lint
```
✅ Pass: 0 errors
❌ Fail: Any errors present (warnings are OK unless specified)

**"POST /api/todos endpoint returns 201"**:
- Read test file: `packages/backend/__tests__/app.test.js`
- Verify test exists and passes
- Or manually test with curl if needed

**"Frontend displays todos correctly"**:
- Read component: `packages/frontend/src/App.js`
- Check implementation matches requirements
- Recommend manual browser testing

**"Changes are committed to feature branch"**:
```bash
git status
git log -1
```
✅ Pass: Working directory clean, recent commit exists
❌ Fail: Uncommitted changes present

### 7. Report Validation Results

Create a detailed report:

```markdown
## Step ${step-number} Validation Report

### ✅ Passing Criteria
- [Criterion 1]: Details of what passed
- [Criterion 2]: Details of what passed

### ❌ Failing Criteria
- [Criterion 3]: Details of what failed and how to fix
- [Criterion 4]: Details of what failed and how to fix

### 📊 Overall Status
[X] of [Y] criteria met

---

### Next Steps
[If all passing]:
✅ All success criteria met! Ready to commit and move to next step.
Run `/commit-and-push <branch-name>` to save your work.

[If some failing]:
❌ Some criteria need attention. Complete the items above, then re-run `/validate-step ${step-number}`.
```

### 8. Provide Specific Guidance

For any failing criteria, provide actionable guidance:

**Tests Failing**:
```
Run `npm test` to see failures. Use @tdd-developer to:
1. Analyze failing test
2. Fix implementation
3. Verify tests pass
```

**Lint Errors**:
```
Run `npm run lint` to see errors. Use @code-reviewer to:
1. Categorize lint errors
2. Fix systematically
3. Verify clean linting
```

**Missing Implementation**:
```
Feature not implemented. Use @tdd-developer to:
1. Write test for missing feature
2. Implement feature to pass test
3. Verify and refactor
```

**Uncommitted Changes**:
```
Changes not saved. Run `/commit-and-push <branch-name>` to:
1. Generate conventional commit message
2. Commit to feature branch
3. Push to remote
```

## Validation Checklist Template

Use this template when validating:

```markdown
## Step ${step-number} Validation

### Automated Checks
- [ ] Backend tests pass: `npm test` (backend)
- [ ] Frontend tests pass: `npm test` (frontend)
- [ ] No lint errors: `npm run lint` (backend)
- [ ] No lint errors: `npm run lint` (frontend)

### Implementation Checks
- [ ] [Specific feature] implemented correctly
- [ ] [Specific endpoint] returns expected responses
- [ ] [Specific UI element] displays correctly

### Code Quality Checks
- [ ] Code follows project patterns
- [ ] Error handling implemented
- [ ] No console.log in production code (unless intentional)

### Git Workflow Checks
- [ ] Changes committed with conventional message
- [ ] Committed to feature branch (not main)
- [ ] Working directory clean

### Manual Testing (if applicable)
- [ ] UI tested in browser
- [ ] Full user flow verified
- [ ] Edge cases handled
```

## Example Validation Session

```bash
# User runs: /validate-step 5-1

# Step 1: Get issue
gh issue list --state open
# Found: Issue #42 "Exercise: TDD Workflow Lab"

# Step 2: Get details
gh issue view 42 --comments

# Step 3: Find Step 5-1
# Located: "# Step 5-1: Implement POST Endpoint"

# Step 4: Extract success criteria
# Criteria found:
# - All POST tests pass
# - Endpoint returns 201 with created todo
# - Validation errors return 400

# Step 5: Validate each
npm --prefix packages/backend test -- --testNamePattern="POST"
# ✅ All POST tests passing

# Step 6: Report
## Step 5-1 Validation Report
✅ All 3 criteria met!
Ready for commit.
```

## Important Notes

- **Step Number Required**: Must provide step number in format "X-Y"
- **Issue Comments**: Steps may be in issue comments, not just the issue body
- **Specific Checks**: Match validation to the actual success criteria listed
- **Actionable Feedback**: Don't just say "failed", explain how to fix
- **Use Code Reviewer Mode**: You're validating quality and completeness

Remember: You are in Code Reviewer mode. Be thorough, specific, and helpful in your validation!
