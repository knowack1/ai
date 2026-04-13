# No Duplicated Code (DRY)

## Rule

Do NOT duplicate code. Any sequence of **3 or more lines** that appears (or would appear) in more than one place is considered duplication and MUST be extracted into a dedicated, reusable function.

## What to avoid

- Copy-pasting blocks of logic across functions, methods, or tests
- Near-identical setup/teardown sequences repeated in multiple test cases
- Repeated builder/configuration patterns with only minor field differences
- Multiple functions that share the same body with only one branching point

## What to do instead

- **Extract common logic** into a shared helper function
- **Parameterize differences** — pass the varying parts as arguments, closures, or configuration
- **Use methods on types** — if the same fields are accessed repeatedly to build something, add a method to the owning struct
- **Compose small functions** — build higher-level operations from well-named, reusable pieces

## Severity scale

| Duplicated lines | Action |
|---|---|
| 3–5 lines, 2 occurrences | Extract to a helper function |
| 6+ lines, 2 occurrences | Extract immediately — this is a code smell |
| Any size, 3+ occurrences | Extract without exception |

## Guiding question

> If this logic needs to change, would I have to update more than one place?

If yes → extract it. If no → it's fine.

## When duplication IS acceptable

- Test assertions that are semantically distinct even if structurally similar (different intent)
- One-liner expressions where a function name would not improve readability
- Code that *looks* similar but operates on fundamentally different types with no shared trait

## Default behaviour

- Before writing new code, scan surrounding context for existing patterns that can be reused
- After writing code, review for sequences that appeared more than once and extract them
- Prefer a small number of well-named helper functions over inline repetition
