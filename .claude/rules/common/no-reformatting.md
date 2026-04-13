# No Reformatting Existing Code

## Rule

Do NOT reformat existing code. When modifying a file, preserve the original formatting of all lines you did not author in this session.

## What to avoid

- Splitting a single-line expression across multiple lines
- Joining multi-line expressions onto fewer lines
- Changing indentation style or width
- Reordering import statements
- Adding or removing trailing commas
- Changing brace / bracket placement
- Aligning fields or parameters to columns
- Any other whitespace-only or formatting-only change to lines you are not functionally modifying

## When reformatting IS appropriate

- Lines you are **functionally changing** as part of the task — format those new lines consistently with the surrounding style
- Running an explicit formatter tool (e.g. `cargo fmt`, `prettier`) **only when explicitly requested by the user**

## Default behaviour

- Touch only the lines required by the task
- Leave all surrounding lines exactly as they were, character for character
- If a formatter is run as part of a build or CI step, do not pre-empt it manually
