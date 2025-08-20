# `git reset`: Resetting a Branch Based on Another

## Overview
Resetting a branch in Git means moving the branch pointer to a different commit, effectively changing its history. This is often done to synchronize a branch with another branch (such as `main` or `develop`) or to discard unwanted commits.

## Table of Contents
- [`git reset`: Resetting a Branch Based on Another](#git-reset-resetting-a-branch-based-on-another)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Why Reset a Branch?](#why-reset-a-branch)
  - [How to Reset a Branch to Another Branch](#how-to-reset-a-branch-to-another-branch)
    - [Hard Reset (Destructive)](#hard-reset-destructive)
    - [Soft Reset (Preserve Changes)](#soft-reset-preserve-changes)
  - [Force Push (if branch is shared)](#force-push-if-branch-is-shared)
  - [Summary Table](#summary-table)
  - [Tips](#tips)

## Why Reset a Branch?

- **Undo Mistakes:** Remove unwanted commits or changes from your branch.
- **Sync with Another Branch:** Make your branch match the state of another branch (e.g., after rebasing or if you want to start fresh from `main`).
- **Resolve Divergence:** If your branch has diverged and you want to realign it with another branch, resetting is a quick way to do so.
- **Clean Up History:** Before merging or opening a pull request, you may want to tidy up your branch’s history.

## How to Reset a Branch to Another Branch

### Hard Reset (Destructive)
This will make your current branch point to the same commit as the target branch, discarding all local changes and commits that are not in the target branch.

```bash
git checkout feature/my-branch
git fetch origin
git reset --hard origin/main
```

- `--hard` will reset the working directory and staging area to match the target branch. **All uncommitted changes will be lost.**

### Soft Reset (Preserve Changes)
This will move the branch pointer but keep your changes staged or unstaged.

```bash
git checkout feature/my-branch
git fetch origin
git reset --soft origin/main
```

- `--soft` keeps your changes staged for commit.
- You can also use `--mixed` to keep changes unstaged.

## Force Push (if branch is shared)
If you have already pushed your branch to a remote and need to update it after a reset, you must force push:

```bash
git push --force-with-lease origin feature/my-branch
```

> **Warning:** Force pushing rewrites history and can affect collaborators. Use with caution.

## Summary Table

| Command | Effect |
|---------|--------|
| `git reset --hard origin/main` | Resets branch and working directory to match `origin/main` (destructive) |
| `git reset --soft origin/main` | Resets branch pointer, keeps changes staged |
| `git reset --mixed origin/main` | Resets branch pointer, keeps changes unstaged |
| `git push --force-with-lease` | Updates remote branch after rewriting history |

## Tips

- Always double-check the branch you are resetting to avoid losing important work.
- Use `git status` before and after a reset to understand your working directory state.
- Prefer `--force-with-lease` over `--force` when pushing after a reset to avoid overwriting others' work.
- Communicate with your team before rewriting history on shared branches.
- Consider creating a backup branch before performing destructive operations:
	```bash
	git branch backup/my-branch
	```
