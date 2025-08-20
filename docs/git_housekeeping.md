# Git Housekeeping

## Overview
Keeping your Git repository clean and efficient is important for productivity and collaboration. Housekeeping tasks help remove unnecessary files, branches, and references, and keep your repository up to date.

## Table of Contents

- [Git Housekeeping](#git-housekeeping)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Common Git Housekeeping Tasks](#common-git-housekeeping-tasks)
  - [Example Housekeepking Commands](#example-housekeepking-commands)
    - [Prune Stale Remote References](#prune-stale-remote-references)
    - [Delete Merged Local Branches (except main/develop)](#delete-merged-local-branches-except-maindevelop)
    - [Clean Untracked Files and Directories](#clean-untracked-files-and-directories)
    - [Run Garbage Collection](#run-garbage-collection)
    - [Fetch and Prune in One Step](#fetch-and-prune-in-one-step)
    - [Check Repository Status](#check-repository-status)
    - [Tips](#tips)
  - [Deleting Files with Sensitive Information](#deleting-files-with-sensitive-information)
    - [1. Remove the File and Commit the Change](#1-remove-the-file-and-commit-the-change)
    - [2. Remove the File from All History (Rewrite History)](#2-remove-the-file-from-all-history-rewrite-history)
      - [Using git filter-repo (recommended)](#using-git-filter-repo-recommended)
      - [Using git filter-branch (legacy)](#using-git-filter-branch-legacy)
    - [3. Invalidate Cached Data on GitHub](#3-invalidate-cached-data-on-github)
    - [Tips](#tips-1)

## Common Git Housekeeping Tasks

- **Prune Stale Remote References:** Remove references to remote branches that have been deleted.
- **Delete Merged Local Branches:** Clean up local branches that have already been merged.
- **Clean Untracked Files:** Remove files in your working directory that are not tracked by Git.
- **Garbage Collection:** Optimize the repository by cleaning up unnecessary files and optimizing the local database.
- **Fetch and Prune:** Update your local repository and remove stale tracking branches in one step.
- **Check Repository Status:** Regularly check the status of your repository to spot uncommitted changes or untracked files.

## Example Housekeepking Commands

### Prune Stale Remote References
```bash
git fetch --prune origin
```

### Delete Merged Local Branches (except main/develop)
```bash
git branch --merged develop | grep -v "\*\|develop\|main" | xargs -r git branch -d
```

### Clean Untracked Files and Directories
```bash
git clean -fd
```
- `-f`: force
- `-d`: remove directories as well as files

### Run Garbage Collection
```bash
git gc --prune=now --aggressive
```

### Fetch and Prune in One Step
```bash
git fetch -p
```

### Check Repository Status
```bash
git status
```

### Tips
- Always double-check before deleting branches or cleaning files.
- Use `git branch -r` to see all remote branches.
- Use `git branch -vv` to see which local branches track which remotes.
- Consider running these housekeeping tasks regularly, especially before pushing or pulling large changes.

## Deleting Files with Sensitive Information

If you accidentally committed files containing sensitive information (such as passwords, API keys, or credentials), you should remove them from your repository history as well as from the working directory.

### 1. Remove the File and Commit the Change
```bash
git rm --cached path/to/sensitive_file.txt
# Or, to remove from both working directory and index:
git rm path/to/sensitive_file.txt
git commit -m "Remove sensitive file from repository"
git push origin <branch>
```

### 2. Remove the File from All History (Rewrite History)
To completely remove a file from all commits, use the `git filter-repo` tool (recommended) or `git filter-branch` (older, slower):

#### Using git filter-repo (recommended)
```bash
pip install git-filter-repo  # if not already installed
git filter-repo --path path/to/sensitive_file.txt --invert-paths
```

#### Using git filter-branch (legacy)
```bash
git filter-branch --force --index-filter 'git rm --cached --ignore-unmatch path/to/sensitive_file.txt' --prune-empty --tag-name-filter cat -- --all
git push origin --force --all
git push origin --force --tags
```

> **Warning:** Rewriting history affects all collaborators. Coordinate with your team and force-push all branches and tags after cleaning.

### 3. Invalidate Cached Data on GitHub
If the sensitive data was pushed to GitHub, consider contacting GitHub support to invalidate cached data and rotate any exposed credentials.

### Tips
- Add sensitive files to `.gitignore` to prevent future accidental commits.
- Rotate any credentials that may have been exposed.
- Communicate with your team before rewriting history.
