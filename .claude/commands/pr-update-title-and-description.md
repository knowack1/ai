Update the title and description of the pull request at: $ARGUMENTS

Rules for the PR description:
- Do NOT list or describe individual commits separately.
- Write a general overview of what the PR changes and what consequences it has for users or the system.
- Prefer free-flowing text over bullet points.
- Be concise — a few sentences are usually enough.
- Add an issue reference at the end with the appropriate prefix (`Closes:` for features, `Fixes:` for bugs). Infer the issue identifier from commit messages or branch name.

Rules for the PR title:
- Summarize the overall change in one short sentence.
- Use imperative mood (e.g. "Add ...", "Fix ...", "Implement ...").
- Do not repeat the issue number in the title.

Workflow:
1. Read the full commit history and diff for this branch against the base branch.
2. Draft a new title and description following the rules above.
3. Update the PR with the new title and description.
