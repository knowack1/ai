---
name: pr-update-title-and-description
description: Update a GitHub PR title and description based on the full commit history and diff. Generates a concise overview rather than listing individual commits.
origin: ECC
---

# Update PR Title and Description

Generate and apply a new title and description for a GitHub Pull Request based on the actual commit history and diff against the base branch.

## When to Activate

- User says "update PR title", "update PR description", "fix PR summary"
- User provides a GitHub PR URL and asks to improve or rewrite the title/description
- User invokes `/pr-update-title-and-description <PR_URL>`

## Prerequisites

- `gh` CLI authenticated (`gh auth status`)
- Access to the repository (read for diff, write for PR update)

## Rules for the PR Description

- Do NOT list or describe individual commits separately.
- Write a general overview of what the PR changes and what consequences it has for users or the system.
- Prefer free-flowing text over bullet points.
- Be concise — a few sentences are usually enough.
- Add an issue reference at the end with the appropriate prefix (`Closes:` for features, `Fixes:` for bugs). Infer the issue identifier from commit messages or branch name.

## Rules for the PR Title

- Summarize the overall change in one short sentence.
- Use imperative mood (e.g. "Add ...", "Fix ...", "Implement ...").
- Do not repeat the issue number in the title.

## Workflow

1. Parse the PR URL to extract owner, repo, and PR number.
2. Fetch PR metadata: `gh pr view <number> --repo <owner>/<repo> --json baseRefName,headRefName,commits`
3. Get the full diff: `gh pr diff <number> --repo <owner>/<repo>`
4. Read the commit log: `git log --oneline <base>..<head>`
5. Draft a new title and description following the rules above.
6. Update the PR:
   ```bash
   gh pr edit <number> --repo <owner>/<repo> --title "<title>" --body "<description>"
   ```
7. Confirm the update was applied.

## Output

- Print the new title and description to the user for review.
- Confirm the PR was updated successfully.
