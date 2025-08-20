# `git merge`

## Overview
`git merge` is a fundamental command in Git used to integrate changes from one branch into another. It takes the independent lines of development created by `git branch` and incorporates them into a single branch.

The most common scenario is merging a feature branch back into the main branch (e.g., `main`) after work on the feature is complete.

## Table of Contents

- [`git merge`](#git-merge)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [General `git merge` Usage/Commands](#general-git-merge-usagecommands)
    - [1. Standard Merge](#1-standard-merge)
    - [2. Merge Without Fast-Forward](#2-merge-without-fast-forward)
    - [3. Squash Merge](#3-squash-merge)
    - [4. Aborting a Merge](#4-aborting-a-merge)
  - [Git Merge Arguments](#git-merge-arguments)
  - [Examples of Git Merge Usage](#examples-of-git-merge-usage)
    - [Merge a feature branch into develop](#merge-a-feature-branch-into-develop)
    - [Merge a hotfix into main and then into develop](#merge-a-hotfix-into-main-and-then-into-develop)
    - [Merge a release branch into main, tag, and back-merge into develop](#merge-a-release-branch-into-main-tag-and-back-merge-into-develop)
    - [Abort a merge with conflicts](#abort-a-merge-with-conflicts)
    - [Squash merge a feature branch](#squash-merge-a-feature-branch)
    - [Merge with strategy option to favor current branch changes](#merge-with-strategy-option-to-favor-current-branch-changes)

## General `git merge` Usage/Commands

### 1. Standard Merge
This is the most basic merge command. Git will attempt to fast-forward the merge if possible. If not, it will create a merge commit.

**What is a fast-forward merge?**

In Git, a fast-forward merge occurs when the branch you are merging into has not diverged from the branch you are merging. Instead of creating a new merge commit, Git simply moves the pointer of the target branch forward to the latest commit of the merged branch. This results in a linear history, as if all the work had been done on a single branch.

If there have been new commits on both branches since they diverged, Git will create a merge commit instead of fast-forwarding.

```bash
# Switch to the branch you want to merge into (e.g., main)
git checkout main

# Merge the feature branch into main
git merge feature-branch
```

---

### 2. Merge Without Fast-Forward
A fast-forward merge moves the pointer of the base branch to the tip of the merged branch, without creating a merge commit. This can make it difficult to see the historical context of a feature branch. Using the `--no-ff` flag forces Git to create a merge commit, even if a fast-forward is possible. This preserves the history of the feature branch.

```bash
git merge --no-ff feature-branch
```

---

### 3. Squash Merge
This command takes all the commits from the feature branch, "squashes" them into a single commit, and then applies that one commit to the target branch. This is useful for keeping the history of the main branch clean and concise.

```bash
git merge --squash feature-branch

# After a squash merge, you must create the commit manually
git commit -m "feat: Implement new feature from feature-branch"
```

---

### 4. Aborting a Merge
If you encounter merge conflicts and decide you're not ready to resolve them, you can abort the merge process. This will return your branch to the state it was in before you started the merge.

```bash
git merge --abort
```

---

## Git Merge Arguments

The `git merge` command has several arguments that can modify its behavior. Here is a table describing the most common ones:

| Argument / Shorthand | Description |
|----------------------|-------------|
| `--commit`           | Performs the merge and creates a merge commit automatically. This is the default behavior. |
| `--no-commit`        | Performs the merge but stops before creating a merge commit, giving the user a chance to inspect and modify the result before committing. |
| `--ff`               | Allows the merge to be "fast-forwarded" if the tip of the merged branch is a direct descendant of the current branch's tip. This is the default behavior. |
| `--no-ff`            | Creates a merge commit even if the merge could be resolved as a fast-forward. This is useful for preserving the historical existence of a feature branch. |
| `--squash`           | Combines all commits from the source branch into a single changeset on the destination branch. A commit is not created automatically. |
| `--no-squash`        | Performs a merge commit. This is the default behavior and the opposite of `--squash`. |
| `--edit`, `-e`       | Opens an editor to let you modify the auto-generated merge commit message. |
| `--no-edit`          | Uses the auto-generated merge commit message without opening an editor. |
| `--message`, `-m`    | Specifies the commit message to be used for the merge commit. |
| `--abort`            | Aborts the current merge process, which is useful when there are conflicts. |
| `--continue`         | After a merge fails, this command can be used to continue the merge after resolving conflicts. |
| `--strategy`, `-s`   | Specifies the merge strategy to use. Common strategies include `ort` (default), `recursive`, `resolve`, `octopus`, `ours`, and `subtree`. |
| `--strategy-option`, `-X` | Passes a strategy-specific option through to the merge strategy. For example, `-X ours` or `-X theirs` can be used to auto-resolve conflicts by favoring one side. |
| `--quiet`, `-q`      | Operates in quiet mode, suppressing feedback messages. |
| `--verbose`, `-v`    | Operates in verbose mode. |

---

## Examples of Git Merge Usage
These may be redundant with above examples. 
### Merge a feature branch into develop
```bash
git checkout develop
git pull origin develop
git merge feature/login-form
```

### Merge a hotfix into main and then into develop
```bash
# Merge hotfix into main
git checkout main
git pull origin main
git merge hotfix/urgent-bugfix
git push origin main

# Merge the same hotfix into develop
git checkout develop
git pull origin develop
git merge hotfix/urgent-bugfix
git push origin develop
```

### Merge a release branch into main, tag, and back-merge into develop
```bash
# Merge release into main and tag
git checkout main
git pull origin main
git merge release/v1.2.0
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin main --follow-tags

# Merge release back into develop
git checkout develop
git pull origin develop
git merge release/v1.2.0
git push origin develop
```

### Abort a merge with conflicts
```bash
git merge feature/experimental
# (conflicts happen)
git merge --abort
```

### Squash merge a feature branch
```bash
git checkout main
git merge --squash feature/cleanup-logs
git commit -m "chore: squash all cleanup-logs changes"
```

### Merge with strategy option to favor current branch changes
```bash
git merge feature/legacy-support -X ours
```

