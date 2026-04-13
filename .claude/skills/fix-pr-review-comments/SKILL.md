---
name: fix-pr-review-comments
description: Fix Copilot (or any reviewer) comments on a GitHub PR, create one fixup commit per comment, and prepare a responses file. Does NOT rebase or push. Single-prompt workflow.
origin: ECC
---

# Fix PR Review Comments

End-to-end workflow: fetch review comments from a GitHub PR, apply fixes, create one fixup commit per comment, and prepare a `pr-{pr_number}-responses.md` file with drafted replies for each resolved comment. Does **not** rebase or push.

## When to Activate

- User says "fix copilot comments", "fix PR reviews", "address review feedback"
- User provides a GitHub PR URL and asks to resolve review comments
- User invokes `/fix-pr-review-comments <PR_URL>`

## Prerequisites

- `gh` CLI authenticated (`gh auth status`)
- Working tree is clean (`git status --porcelain` is empty)
- Current branch matches the PR branch (or the skill checks out the correct branch)

## Input

A GitHub PR URL in any of these formats:
- `https://github.com/{owner}/{repo}/pull/{number}`
- `{owner}/{repo}#{number}`
- `#{number}` (uses current repo from `gh repo view --json nameWithOwner`)

## Workflow

### Phase 1: Setup and Fetch

```bash
# 1. Parse PR URL to extract owner, repo, pr_number
# Example: https://github.com/scylladb/scylladb/pull/28675
#   owner=scylladb  repo=scylladb  pr_number=28675

# 2. Verify gh auth
gh auth status

# 3. Get PR metadata
gh pr view {pr_number} --repo {owner}/{repo} --json headRefName,baseRefName,number,title

# 4. Ensure we're on the correct branch
BRANCH=$(gh pr view {pr_number} --repo {owner}/{repo} --json headRefName -q .headRefName)
git checkout "$BRANCH"

# 5. Fetch all review comments (not issue comments)
gh api repos/{owner}/{repo}/pulls/{pr_number}/comments --paginate
```

### Phase 2: Filter Review Comments

Filter comments to only actionable ones:

```bash
# Get all review comments as JSON
COMMENTS=$(gh api repos/{owner}/{repo}/pulls/{pr_number}/comments --paginate)

# Filter criteria:
# - Author is "copilot" or contains "copilot" in login
#   (adjust filter for other reviewers as needed)
# - Comment is not already resolved/outdated
# - Comment has a file path and line number
```

For each comment, extract:
- `id` — comment ID (for the responses file)
- `path` — file path relative to repo root
- `line` / `original_line` — line number in the diff
- `body` — the review comment text (contains the suggestion)
- `diff_hunk` — surrounding diff context
- `commit_id` — the commit SHA the comment was made on
- `in_reply_to_id` — skip if this is a reply to another comment (not a top-level comment)

Build a list of `(comment_id, file_path, line, body, diff_hunk)` tuples.

### Phase 3: Apply Fixes — One Fixup Commit Per Comment

For each comment, in order:

1. **Read the file** at the referenced path and line range to understand context
2. **Understand the suggestion** from the comment body — Copilot comments typically contain:
   - A description of the issue
   - A suggested code change (often in a ```suggestion block)
   - Apply the suggestion or implement the fix following project conventions
3. **Stage the change and create a fixup commit** referencing the comment:
   ```bash
   git add {file_path}
   git commit -m "fixup: address review comment {comment_id} in {file_path}:{line}"
   ```
   Create **one commit per comment**, even if multiple comments touch the same file. This keeps each fix traceable to its comment.

### Phase 4: Prepare Responses File

After all fixup commits are created, write a file named `pr-{pr_number}-responses.md` in the repo root:

```markdown
# PR #{pr_number} Review Responses

## Comment {comment_id} — {file_path}:{line}

**Reviewer comment:**
> {comment body}

**Response:**
Fixed in commit `{fixup_commit_sha}`. {brief description of what was changed}

---

## Comment {comment_id} — {file_path}:{line}

...
```

For each comment include:
- The original comment text (quoted)
- The fixup commit SHA that addresses it
- A one-sentence explanation of the change made
- If the comment was skipped (requires discussion), note that and explain why

Print the path to the responses file at the end.

## Error Handling

| Error | Action |
|-------|--------|
| `gh auth` fails | Stop — ask user to run `gh auth login` |
| PR not found | Stop — verify URL is correct |
| Branch mismatch | Checkout the PR branch automatically |
| Dirty working tree | Stop — ask user to stash or commit changes |
| Comment reply fails | Record as skipped in the responses file |

## Example Invocation

```
Fix copilot comments in https://github.com/scylladb/scylladb/pull/28675.
Create one fixup commit per comment and prepare the responses file.
```

Or via slash command:

```
/fix-pr-review-comments https://github.com/scylladb/scylladb/pull/28675
```

## Tips

- **One commit per comment**: Do not batch multiple comments into one commit — this keeps each fix independently reviewable and traceable.
- **Responses file**: The generated `pr-{pr_number}-responses.md` can be used to manually post replies to comments after reviewing the fixes.
- **Verify build**: After applying all fixes, optionally run the project's build/test commands to verify nothing is broken before the user pushes.
- **Partial fixes**: If a comment requires discussion rather than a code fix, skip it and note the reason in the responses file.
- **Non-Copilot reviewers**: The workflow works for any reviewer — just adjust the author filter in Phase 2.

## gh API Quick Reference

| Operation | Command |
|-----------|---------|
| List review comments | `gh api repos/{o}/{r}/pulls/{n}/comments --paginate` |
| List reviews | `gh api repos/{o}/{r}/pulls/{n}/reviews` |
| Reply to comment | `gh api repos/{o}/{r}/pulls/{n}/comments/{id}/replies -f body="..."` |
| PR branch info | `gh pr view {n} --repo {o}/{r} --json headRefName,baseRefName` |
| PR diff | `gh pr diff {n} --repo {o}/{r}` |
