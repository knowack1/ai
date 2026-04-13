# Git Workflow

## Commit Message Format
```
<type>: <description>

<optional body>
```

Types: feat, fix, refactor, docs, test, chore, perf, ci

Note: Attribution disabled globally via ~/.claude/settings.json.

## Remote Convention

- `origin` is always the personal fork — the only remote you push to.
- `upstream` is always the destination repository — **never push directly to it**.
- Always push branches to `origin` and open pull requests from `origin` to `upstream`.

## Pull Request Workflow

When creating PRs:
1. Analyze full commit history (not just latest commit)
2. Use `git diff [base-branch]...HEAD` to see all changes
3. Draft comprehensive PR summary
4. Include test plan with TODOs
5. Push to `origin` with `-u` flag if new branch
6. Open PR targeting `upstream` default branch

> For the full development process (planning, TDD, code review) before git operations,
> see [development-workflow.md](./development-workflow.md).
