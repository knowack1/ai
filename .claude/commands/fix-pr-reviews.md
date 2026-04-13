# Fix PR Review Comments

Fix all review comments on a GitHub Pull Request, amend each fix into the correct commit, push, reply to comments, and re-request review.

**Usage:** `/fix-pr-reviews <PR_URL> [--reviewer=copilot]`

**Arguments:**
- `$ARGUMENTS` — GitHub PR URL (e.g., `https://github.com/owner/repo/pull/123`)
- Optional `--reviewer=<name>` to filter by reviewer (default: `copilot`)

## Workflow

Read the skill file at `~/.claude/skills/fix-pr-reviews/SKILL.md` and execute its full workflow against the provided PR URL.

### Steps (summary)

1. **Parse** the PR URL from `$ARGUMENTS` to get owner, repo, PR number
2. **Fetch** all review comments via `gh api`
3. **Filter** to actionable comments (from specified reviewer, unresolved, with file+line)
4. **Fix** each comment in the codebase
5. **Amend** each fix into the correct commit using `git commit --fixup` + `git rebase -i --autosquash`
6. **Push** with `git push --force-with-lease`
7. **Reply** "Fixed." to each resolved comment via `gh api`
8. **Re-request** review from the reviewer via `gh api`

### Important

- Ensure `gh auth status` succeeds before starting
- Ensure working tree is clean before starting
- If rebase conflicts occur, stop and ask the user
- Report a summary at the end: how many comments fixed, any skipped, push status
