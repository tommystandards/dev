---
name: branching
description: Use when creating, switching to, updating, reusing or deleting a branch or worktree, or starting work that needs one, to find existing work and choose the base and name.
metadata:
  covers-commands: ["git switch", "git checkout -b", "git worktree add", "git worktree remove", "git branch -d", "git branch -D", "git branch -m", "git checkout -B", "gh pr checkout", "git merge", "git rebase", "git pull", "git push --delete"]
  loads-on: {run: git switch -c fix/export}
  not-on: {run: git status}
---

# Branching

Owns finding existing work, the branch base and name, and checkout reuse and cleanup.

- Before branching, search open PRs, unmerged remote branches and the tracker's planned changes for the same area. Put a correction to existing work on its PR's branch, and separately requested work on its own.
- Branch from the freshly fetched `origin/<default>`, resolving the default from the remote. Merge the base into a reused branch that is clean and behind it.
- When another goal's open PR or planned change will restructure the same code, branch from that PR's branch instead and open yours against it, or wait for the change to merge. When nobody is working on the planned change, write new code as [refactors](../refactors/SKILL.md) says: in today's shape until the change's owner accepts it, then as its item says. Ask the user how to proceed when an accepted one doesn't say, when nobody is working on the parent PR, or when the parent closes unmerged.
- Name a branch `<type>/<kebab-name>` in lowercase, with the repository's existing types such as `feature/`, `fix/`, `refactor/`, `docs/` and `chore/`.
- Create every worktree at `<repository root>/.worktrees/<name>`, with `/.worktrees/` in the clone's `.git/info/exclude`.
- Reuse a checkout only once its work is preserved and no writer, build or session uses it, checking its branch and status first. A worktree takes agent guidance only from its own tracked checkout.
- Delete only provably dead branches: a merged or closed PR's, or one whose commits `git cherry` shows upstream, since `git branch --merged` misses squash merges. Use `git branch -d`, and `-D` only after that content check. Keep branches a worktree holds, an open PR is based on or the repository names as persistent.

```sh
git fetch origin --prune --quiet
default=$(gh repo view --json defaultBranchRef --jq .defaultBranchRef.name)
gh pr list --state open --search export --json number,headRefName,title
git branch -r --no-merged "origin/$default" --list '*export*'
gh issue list --state open --search export
git worktree add -b feature/csv-export .worktrees/csv-export "origin/$default"   # no search found the work
```

## Check

Check that work continues the branch or PR that covers it, another goal's restructuring of the same code is built on, waited for or, when nobody is working on it, handled as [refactors](../refactors/SKILL.md) says, a new branch is a lowercase `<type>/<kebab-name>` in `.worktrees/` from the fresh default or that goal's PR, and only provably dead branches are deleted.
