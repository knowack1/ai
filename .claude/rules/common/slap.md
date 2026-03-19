# Single Level of Abstraction (SLAP)

Each function must operate at exactly ONE level of abstraction:
- **High-level** functions orchestrate steps by calling named helpers — no inline detail
- **Low-level** functions do one concrete thing — no orchestration logic
- If a function mixes high-level flow with low-level detail, extract the detail into a dedicated function
- Aim for functions of 5–15 lines; anything longer is a signal to split further

```
// Pseudocode
WRONG:
  process_order(order):
    validate fields one by one    ← low-level detail
    INSERT INTO db ...            ← low-level detail
    send_email(order.email, ...) ← mixed concern

CORRECT:
  process_order(order):
    validate_order(order)         ← same abstraction level
    save_order(order)             ← same abstraction level
    notify_customer(order)        ← same abstraction level
```

Rationale: Readers should be able to understand what a function does without switching mental gears between "what" and "how".

## Code Quality Checklist Addition

- [ ] Each function operates at a single level of abstraction (SLAP)
