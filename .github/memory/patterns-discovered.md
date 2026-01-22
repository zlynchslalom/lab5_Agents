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
