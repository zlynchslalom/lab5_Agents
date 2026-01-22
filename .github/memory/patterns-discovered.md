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

## Pattern: ID Auto-Increment Counter

**Context**: When implementing REST APIs with in-memory data stores

**Problem**: Each new resource needs a unique identifier. Without a counter, IDs would need to be calculated from the array (error-prone) or would collide.

**Solution**: Maintain a module-level counter that increments with each new resource:

```javascript
let nextId = 1;

app.post('/api/todos', (req, res) => {
  const newTodo = {
    id: nextId++,  // Post-increment: use current value, then increment
    title: req.body.title,
    // ... other fields
  };
  todos.push(newTodo);
  res.status(201).json(newTodo);
});
```

**Related Files**:
- `packages/backend/src/app.js` - Todos ID generation

**Notes**: 
- Use `nextId++` (post-increment) not `++nextId` (pre-increment) for clarity
- For production systems, use database auto-increment or UUID generation
- Counter never resets during app lifetime, ensuring uniqueness

---

## Pattern: Toggle Boolean State

**Context**: When implementing toggle functionality (complete/incomplete, on/off, etc.)

**Problem**: Toggle endpoints need to flip boolean state regardless of current value. Setting to a hardcoded value (`completed = true`) breaks bidirectional toggling.

**Solution**: Use the NOT operator to invert the current boolean state:

```javascript
app.patch('/api/todos/:id/toggle', (req, res) => {
  const todo = todos.find(t => t.id === parseInt(req.params.id));
  
  if (!todo) {
    return res.status(404).json({ error: 'Todo not found' });
  }
  
  // Toggle: flip current state
  todo.completed = !todo.completed;
  
  res.json(todo);
});
```

**Related Files**:
- `packages/backend/src/app.js` - Toggle endpoint

**Notes**: 
- Works for any boolean property
- Alternative: `todo.completed = todo.completed ? false : true` (more verbose)
- Always test both directions: false→true and true→false

---

## Pattern: Input Validation with Early Returns

**Context**: When validating request data in REST endpoints

**Problem**: Invalid input should be rejected with appropriate error codes before processing.

**Solution**: Use early returns with guard clauses for validation:

```javascript
app.post('/api/todos', (req, res) => {
  const { title } = req.body;
  
  // Validate: check for missing or empty title
  if (!title || title.trim() === '') {
    return res.status(400).json({ error: 'Title is required' });
  }
  
  // Process valid input
  const newTodo = { /* ... */ };
  todos.push(newTodo);
  res.status(201).json(newTodo);
});
```

**Related Files**:
- `packages/backend/src/app.js` - POST endpoint validation

**Notes**: 
- Check both falsy values (`!title`) and empty strings after trimming
- Return 400 (Bad Request) for validation errors, not 500
- Use `return` to prevent further execution
- Trim input to handle whitespace-only strings

---

## Pattern: Array Mutation for Delete Operations

**Context**: When removing items from in-memory arrays

**Problem**: Need to find and remove an item by ID, handling non-existent IDs appropriately.

**Solution**: Use `findIndex` + `splice` pattern with 404 for not found:

```javascript
app.delete('/api/todos/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const todoIndex = todos.findIndex(t => t.id === id);
  
  if (todoIndex === -1) {
    return res.status(404).json({ error: 'Todo not found' });
  }
  
  todos.splice(todoIndex, 1);
  res.json({ message: 'Todo deleted successfully' });
});
```

**Related Files**:
- `packages/backend/src/app.js` - DELETE endpoint

**Notes**: 
- `findIndex` returns -1 if not found (not undefined like `find`)
- `splice(index, 1)` removes exactly one item at index
- Don't use `filter` as it creates new array (unnecessary overhead)
- Alternative: `todos = todos.filter(t => t.id !== id)` but mutating is more efficient

---

## Pattern: Defensive Programming with Fallback Values

**Context**: When returning data that might be null or undefined

**Problem**: Returning `null` for arrays breaks client expectations and can cause frontend errors.

**Solution**: Use the OR operator to provide fallback values:

```javascript
app.get('/api/todos', (req, res) => {
  // Return empty array if todos is null/undefined
  res.json(todos || []);
});
```

**Related Files**:
- `packages/backend/src/app.js` - GET endpoint

**Notes**: 
- Applies to any endpoint returning collections
- Frontend code expects arrays, not null
- In this project, todos is initialized, but defensive coding prevents future bugs
- Alternative: nullish coalescing `todos ?? []` (only for null/undefined, not other falsy values)

---

## Pattern: ESLint Error Resolution - Unused Variables

**Context**: When ESLint reports no-unused-vars errors

**Problem**: Variables declared but never used create dead code, waste memory, and confuse developers about intent.

**Solution**: Remove unused variables entirely unless they serve documentation purposes:

```javascript
// ❌ Bad - Unused variable
const unusedDebugFlag = true;
let todos = [];

// ✅ Good - Remove if truly unused
let todos = [];

// ✅ Also good - Use underscore prefix if intentionally unused (e.g., function parameters)
const handleClick = (_event, data) => {
  console.log(data);
};
```

**Related Files**:
- `packages/backend/src/app.js` - Removed unusedDebugFlag

**Notes**: 
- ESLint rule: `no-unused-vars`
- Exceptions: Function parameters that match an interface/signature
- Use underscore prefix (`_variable`) for intentionally unused parameters
- Clean code principle: delete unused code, version control preserves history

---

## Pattern: ESLint Error Resolution - Console Statements

**Context**: When ESLint reports no-console warnings in production code

**Problem**: Console statements are debugging tools, not production logging. They clutter output, expose internal details, and can't be controlled or filtered.

**Solution**: Replace console statements with proper logging or remove entirely:

```javascript
// ❌ Bad - Console.log in production code
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

// ✅ Good - Use proper logger or comment
app.listen(PORT, () => {
  // Server started successfully on specified port
  // In production, use: logger.info(`Server running on port ${PORT}`);
});

// ✅ Also good - Remove if not needed
const handleClick = (id) => {
  // Was: console.log('Delete todo:', id);
  // TODO: Implement actual delete functionality
};
```

**Related Files**:
- `packages/backend/src/index.js` - Replaced console.log with comment
- `packages/frontend/src/App.js` - Removed console.log from mutations

**Notes**: 
- ESLint rule: `no-console`
- For production: Use logging libraries (winston, pino, bunyan)
- For debugging: Use debugger statements or IDE breakpoints
- For placeholders: Replace with TODO comments
- Console.log is acceptable in build scripts and dev-only code

---

## Pattern: Systematic Lint Error Resolution

**Context**: When multiple ESLint errors need fixing across a codebase

**Problem**: Fixing lint errors randomly can introduce bugs, miss related issues, and waste time.

**Solution**: Categorize and fix lint errors systematically by type:

```javascript
// Step 1: Identify all errors
// Run: npm run lint

// Step 2: Group by error type
// - no-unused-vars: 1 error
// - no-console: 3 errors

// Step 3: Fix one category at a time
// Fix all no-unused-vars first, then all no-console

// Step 4: Verify after each category
// Run tests to ensure nothing broke

// Step 5: Final validation
// Run: npm run lint (should show 0 errors)
```

**Workflow**:
1. Run lint to identify all errors
2. Group errors by rule/type
3. Fix similar errors together (batch efficiency)
4. Run tests after each batch
5. Verify zero errors at end

**Related Files**:
- `packages/backend/src/` - Backend lint cleanup
- `packages/frontend/src/` - Frontend lint cleanup

**Notes**: 
- Systematic > random fixing
- Category-based approach reduces context switching
- Test after each batch prevents accumulating breakage
- Easier to review in diffs
- Teaches separation of concerns

---
