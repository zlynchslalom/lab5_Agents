# Patterns Discovered

**Purpose**: Document recurring code patterns, anti-patterns, best practices, and architectural decisions discovered during development. These patterns teach AI assistants project-specific conventions.

---

## Pattern Template

Use this template when documenting a new pattern:

```markdown
## Pattern: [Descriptive Name]

**Context**: When/where this pattern applies

**Problem**: What issue this pattern solves

**Solution**: How to implement the pattern

**Example**:
```javascript
// Code example demonstrating the pattern
```

**Related Files**: 
- `path/to/file.js` - Where this pattern is used
- `path/to/another.js` - Another usage

**Notes**: Any additional context or exceptions

---
```

---

## Example Pattern

## Pattern: Service Initialization - Empty Arrays vs Null

**Context**: When initializing data stores or collections in backend services

**Problem**: JavaScript allows declaring variables without initialization, which can lead to `undefined` errors when trying to use array methods. In this project, `todos` was declared with `let todos;` but never initialized, causing array operations to fail.

**Solution**: Always explicitly initialize collections to empty arrays, even if they will be populated later:

```javascript
// ❌ Bad - Uninitialized
let todos;

// ✅ Good - Explicitly initialized
let todos = [];

// ✅ Also good - With initialization data
let todos = [
  { id: 1, title: 'First todo', completed: false, createdAt: new Date() }
];
```

**Related Files**:
- `packages/backend/src/app.js` - Todos array initialization

**Notes**: 
- This applies to any collection (arrays, maps, sets) that will have items added dynamically
- Initialization happens at module load time, before any requests are handled
- For this in-memory store, starting with empty array is correct behavior

---

## Your Patterns

[Document patterns discovered during your development here]

---
