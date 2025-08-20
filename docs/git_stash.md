#  `git stash` 

## Overview
`git stash` is a powerful command that temporarily shelves (or stashes) changes you've made to your working directory so you can work on something else, and then come back and re-apply the changes later on. It's a lifesaver when you need to quickly switch contexts without committing half-done work.

## Table of Contents

- [`git stash`](#git-stash)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Why use `git stash`?](#why-use-git-stash)
  - [Basic commands](#basic-commands)
    - [git stash (or `git stash save`)](#git-stash-or-git-stash-save)
    - [git stash list](#git-stash-list)
    - [git stash pop](#git-stash-pop)
    - [git stash apply](#git-stash-apply)
    - [git stash show](#git-stash-show)
  - [Advanced usage](#advanced-usage)
    - [Stashing untracked files (`-u`)](#stashing-untracked-files--u)
    - [Stashing specific changes interactively (`-p`)](#stashing-specific-changes-interactively--p)
    - [Deleting stashes](#deleting-stashes)
  - [Handling conflicts](#handling-conflicts)


## Why use `git stash`?

Imagine you're in the middle of a new feature, and an urgent bug report comes in. Your work isn't ready to be committed, but you need a clean working directory to create a hotfix branch. This is the perfect scenario for `git stash`.

You can stash your current changes, switch to a new branch to fix the bug, and then come back to your feature branch and reapply your stashed changes to continue where you left off.

## Basic commands

Here are the most common commands you'll use.

### git stash (or `git stash save`)

This is the main command. It takes your uncommitted changes (both staged and unstaged) and saves them in a "stash stack" for later use, leaving you with a clean working directory.

```bash
# Stash your current changes
git stash

# You can also add a descriptive message for context
git stash save "Working on the new user profile layout"
```

### git stash list

Shows all stashes you have saved. Each stash is given an index, with `stash@{0}` being the most recent.

```bash
git stash list
```

Example output:

```
stash@{0}: On feature-branch: Working on the new user profile layout
stash@{1}: On main: WIP: Refactoring the login component
```

### git stash pop

Applies the most recent stash (`stash@{0}`) to your current working directory and removes it from the stash stack.

```bash
# Apply the most recent stash and remove it from the list
git stash pop

# Apply the stash at index 1 and remove it
git stash pop stash@{1}
```

### git stash apply

Like `pop`, but it applies the stash without removing it from the stash stack. Useful when you want to apply the same changes to multiple branches.

```bash
# Apply the most recent stash but keep it in the list
git stash apply

# Apply a specific stash
git stash apply stash@{1}
```

### git stash show

Shows a summary of the changes in a stash (most recent by default).

```bash
# Show a summary of the most recent stash
git stash show

# Show a full diff of the stash
git stash show -p

# Show a summary of a specific stash
git stash show stash@{1}
```

## Advanced usage

`git stash` has several options for more complex scenarios.

### Stashing untracked files (`-u`)

By default, `git stash` only stashes modified and staged files. It does not stash new files you haven't staged yet (untracked files) or ignored files. To include untracked files, use the `-u` or `--include-untracked` flag.

```bash
# Stash modified, staged, AND untracked files
git stash -u
```

### Stashing specific changes interactively (`-p`)

If you only want to stash some of the changes in your working directory, use the `--patch` or `-p` flag. Git will walk you through each "hunk" of changes and ask whether you want to stash it.

```bash
git stash -p
```

You'll be prompted with options like `y` (yes), `n` (no), `q` (quit), `s` (split into smaller hunks), etc.

### Deleting stashes

If you no longer need a stash, you can remove it manually.

```bash
# Delete the most recent stash
git stash drop

# Delete a specific stash
git stash drop stash@{2}

# Delete ALL stashes (use with caution!)
git stash clear
```

## Handling conflicts

Sometimes, when you `pop` or `apply` a stash, you might get a merge conflict. This happens if the changes in the stash conflict with changes you've made in your branch since you created the stash.

If this occurs, Git will insert the standard conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) into the affected files. You'll need to resolve these conflicts manually, just like with a regular git merge conflict. Once you've resolved them, stage the files and continue your work.

Note: `git stash pop` will not remove the stash from the list if there's a conflict, so you'll have to `git stash drop` it manually after you're done.

---

If you'd like, I can also add quick examples showing a hotfix workflow that uses `git stash` (stash → switch branch → fix → switch back → apply/pop). Want that added? 
