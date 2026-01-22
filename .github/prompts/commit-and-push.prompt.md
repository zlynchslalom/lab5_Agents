---
description: "Analyze changes, generate commit message, and push to feature branch"
tools: ["read", "execute", "todo"]
---

# Commit and Push Changes

Analyze current changes, generate a conventional commit message, and push to a feature branch.

## Branch Information

Branch Name: ${input:branch-name:Enter the feature branch name (e.g., feature/step-5-1, fix/backend-tests)}

## Instructions

Follow these steps to commit and push your changes:

### 1. Validate Branch Name

Ensure a branch name was provided. If not provided, **STOP and ask the user for the branch name**.

Valid branch name formats:
- `feature/<descriptive-name>` for new features
- `fix/<descriptive-name>` for bug fixes
- `chore/<descriptive-name>` for maintenance

### 2. Check Current Git Status

Run:
```bash
git status
```

Review:
- Which files have been modified
- Are there any untracked files
- What's the current branch

### 3. View Changes

Run:
```bash
git diff
```

Analyze the changes to understand:
- What features were added
- What bugs were fixed
- What refactoring was done
- Which files were affected

### 4. Generate Conventional Commit Message

Based on the changes, create a commit message following the conventional commit format:

**Format**:
```
<type>: <description>

[optional body]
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
```
feat: implement POST endpoint for creating todos
fix: resolve toggle bug that always set completed to true
test: add unit tests for DELETE endpoint validation
chore: update dependencies and fix lint errors
```

### 5. Create or Switch to Branch

Check if the branch exists:
```bash
git branch --list <branch-name>
```

If branch doesn't exist:
```bash
git checkout -b <branch-name>
```

If branch exists:
```bash
git checkout <branch-name>
```

**CRITICAL**: NEVER commit to `main` or any branch other than the user-provided branch name.

### 6. Stage All Changes

Run:
```bash
git add .
```

Verify staged files:
```bash
git status
```

### 7. Commit with Generated Message

Run:
```bash
git commit -m "<your-generated-message>"
```

### 8. Push to Remote Branch

Run:
```bash
git push origin <branch-name>
```

If this is the first push to a new branch, you may need:
```bash
git push -u origin <branch-name>
```

### 9. Confirm Success

After pushing, inform the user:
```
✅ Changes committed and pushed!

Branch: <branch-name>
Commit: <commit-message>

Next steps:
- Create a Pull Request on GitHub to merge into main
- Or continue working on this branch
```

## Pre-Commit Checklist

Before committing, verify:
- [ ] All tests pass: `npm test`
- [ ] No lint errors (if required): `npm run lint`
- [ ] Changes are related and cohesive
- [ ] Commit message is descriptive and follows conventional format
- [ ] Pushing to correct feature branch (NOT main)

## Safety Guidelines

1. **Branch Protection**: Never commit directly to `main`
2. **Descriptive Messages**: Commit message should explain "what" and "why"
3. **Related Changes**: One commit should contain related changes
4. **Test Before Commit**: Ensure tests pass before pushing
5. **Feature Branches**: Use descriptive branch names

## Example Workflow

```bash
# 1. Check status
git status

# 2. View changes
git diff

# 3. Create feature branch
git checkout -b feature/implement-delete-endpoint

# 4. Stage changes
git add .

# 5. Commit with message
git commit -m "feat: implement DELETE endpoint for todos

- Add DELETE /api/todos/:id route
- Handle 404 for missing todos
- Return 204 on successful deletion
- All tests passing"

# 6. Push to remote
git push origin feature/implement-delete-endpoint
```

## Conventional Commit Examples by Context

**Backend Feature**:
```
feat: add DELETE endpoint for todo items
```

**Backend Bug Fix**:
```
fix: correct toggle endpoint to properly flip completed status
```

**Test Implementation**:
```
test: add comprehensive tests for PATCH endpoint
```

**Frontend Feature**:
```
feat: implement todo editing functionality with inline form
```

**Code Quality**:
```
chore: resolve ESLint errors in backend routes
```

**Refactoring**:
```
refactor: extract validation logic into separate functions
```

Remember: Use the exact branch name provided by the user, and generate a clear, descriptive commit message based on the actual changes made!
