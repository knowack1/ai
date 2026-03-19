# No Unnecessary Comments

## Rule

Do NOT add comments to code unless explicitly requested or the code is genuinely non-obvious to a senior developer.

## What to avoid

- Restating what the code clearly does:
  ```
  // Increment counter
  counter += 1;

  // Return the user
  return user;

  // Check if the list is empty
  if list.is_empty() { ... }
  ```
- Section dividers and labels (`// Setup`, `// Main logic`, `// Cleanup`)
- Describing parameters or return values when the types and names are self-explanatory
- Summarizing a function body inside the function

## When comments ARE appropriate

- **Genuinely non-obvious logic** — e.g. a bitmask trick, a workaround for an external bug, a non-trivial algorithm
- **Safety invariants** — e.g. `// SAFETY: ...` in unsafe Rust blocks
- **Why, not what** — when the *reason* for a decision would otherwise be lost (e.g. `// axum requires the router to be built before spawning the server`)
- **Doc comments** — only when explicitly requested by the user

## Guiding question

> Would a senior developer pause and wonder "why does this exist?" without the comment?

If yes → add it. If no → leave it out.

## Default behaviour

- Write no comments unless the above criteria are met
- Add doc comments only when explicitly asked
