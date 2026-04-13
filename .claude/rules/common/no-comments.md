# No Unnecessary Comments

## Rule

Do NOT add comments to code unless explicitly requested or the code is genuinely non-obvious to a senior developer.

**CRITICAL**: When you feel the need to add a comment explaining what code does, EXTRACT that code into a well-named function instead.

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

## Extract Instead of Comment

**When code needs explanation, create a well-named function instead of adding a comment.**

### WRONG: Comments explaining what code does

```python
def process_user_registration(data):
    # Validate email format
    if not re.match(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$', data['email']):
        raise ValueError("Invalid email")
    
    # Hash the password with bcrypt
    salt = bcrypt.gensalt()
    hashed = bcrypt.hashpw(data['password'].encode(), salt)
    
    # Create user record
    user = {
        'email': data['email'],
        'password': hashed,
        'created_at': datetime.now()
    }
    
    # Save to database
    db.users.insert_one(user)
    
    # Send welcome email
    send_email(data['email'], 'Welcome!', 'Thanks for joining')
```

### CORRECT: Well-named functions

```python
def process_user_registration(data):
    validate_email(data['email'])
    hashed_password = hash_password(data['password'])
    user = create_user_record(data['email'], hashed_password)
    save_user_to_database(user)
    send_welcome_email(data['email'])

def validate_email(email):
    email_pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    if not re.match(email_pattern, email):
        raise ValueError("Invalid email")

def hash_password(password):
    salt = bcrypt.gensalt()
    return bcrypt.hashpw(password.encode(), salt)

def create_user_record(email, hashed_password):
    return {
        'email': email,
        'password': hashed_password,
        'created_at': datetime.now()
    }

def save_user_to_database(user):
    db.users.insert_one(user)

def send_welcome_email(email):
    send_email(email, 'Welcome!', 'Thanks for joining')
```

## When comments ARE appropriate

- **Genuinely non-obvious logic** — e.g. a bitmask trick, a workaround for an external bug, a non-trivial algorithm
- **Safety invariants** — e.g. `// SAFETY: ...` in unsafe Rust blocks, `# SAFETY:` for unsafe operations
- **Why, not what** — when the *reason* for a decision would otherwise be lost (e.g. `// axum requires the router to be built before spawning the server`)
- **Doc comments** — only when explicitly requested by the user or required by language conventions (e.g., `///` in Rust public APIs, docstrings in Python public functions)
- **TODO/FIXME** — temporary markers for known issues

## Guiding question

> Would a senior developer pause and wonder "why does this exist?" without the comment?

If yes → add it. If no → extract to a function with a descriptive name instead.

## Default behaviour

- Write no comments unless the above criteria are met
- Extract code blocks to well-named functions instead of commenting
- Add doc comments only when explicitly asked or required by conventions
- **Never remove existing comments** — preserve all comments already present in code being modified
