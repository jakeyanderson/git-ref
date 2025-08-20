# Quick Reference

A one-page cheat sheet for common git/Github processes. Copy the commands and adapt branch names/tags as needed.


## Table of Contents

- [Create a feature](#create-a-feature)
- [Finish a feature (merge into develop)](#finish-a-feature-merge-into-develop)
- [Start a release](#start-a-release)
- [Finish a release (merge, tag, push)](#finish-a-release-merge-tag-push)
- [Hotfix (urgent)](#hotfix-urgent)
- [Date-based tag example](#date-based-tag-example)
- [Prune & clean](#prune--clean)
- [Quick conflict checklist](#quick-conflict-checklist)



## Create a feature

```bash
git checkout develop
git pull origin develop
git checkout -b feature/<short-description>
# work, commit, push
git push -u origin feature/<short-description>
```

- Open a PR targeting `develop`.
- Requirements: reviewer(s), passing CI, descriptive PR body.

## Finish a feature (merge into develop)

```bash
# after PR approved
git checkout develop
git pull origin develop
git merge --no-ff feature/<short-description>
git push origin develop
# delete remote branch
git push origin --delete feature/<short-description>
# delete local branch
git branch -d feature/<short-description>
```

## Start a release

```bash
git checkout develop
git pull origin develop
git checkout -b release/vX.Y.Z
git push -u origin release/vX.Y.Z
```

- Do final QA, update version numbers, small fixes only.

## Finish a release (merge, tag, push)

```bash
# Merge into main and tag
git checkout main
git pull origin main
git merge --no-ff release/vX.Y.Z
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin main --follow-tags

# Merge back into develop
git checkout develop
git pull origin develop
git merge --no-ff release/vX.Y.Z
git push origin develop

# cleanup
git push origin --delete release/vX.Y.Z
git branch -d release/vX.Y.Z
```

## Hotfix (urgent)

```bash
git checkout main
git pull origin main
git checkout -b hotfix/vX.Y.Z
# implement fix, test
git push -u origin hotfix/vX.Y.Z
# open PR -> target main
```

Finish hotfix (merge & tag, then back to develop):

```bash
git checkout main
git merge --no-ff hotfix/vX.Y.Z
git tag -a vX.Y.Z -m "Hotfix vX.Y.Z"
git push origin main --follow-tags

git checkout develop
git pull origin develop
git merge --no-ff hotfix/vX.Y.Z
git push origin develop

# cleanup
git push origin --delete hotfix/vX.Y.Z
git branch -d hotfix/vX.Y.Z
```

## Date-based tag example

Pattern: `vYYYY.MM.DD` (or append `.N` for multiple same-day releases)

```bash
# simple (local timezone)
TAG=v$(date +%Y.%m.%d)
git tag -a "$TAG" -m "Release $TAG"
git push origin "$TAG"
```

## Prune & clean

```bash
# fetch and prune stale remote-tracking refs
git fetch --prune origin

# show remote-tracking branches
git branch -r

# delete merged local branches (review list first)
git checkout develop
git fetch origin
git pull origin develop
git branch --merged develop | grep -v "\*\|develop\|main" | xargs -r git branch -d
```

## Quick conflict checklist

1. Reproduce locally: `git fetch origin` -> rebase or merge target into your branch.
2. Resolve conflicts using your editor or `git mergetool`.
3. Run tests locally.
4. Push resolved branch (`--force-with-lease` if rebased).
5. Update PR with notes and request final review.

---

If you want this cheatsheet appended to `gitflow.md` instead of a separate file, I can do that or convert it into a printable PDF. Which do you prefer?
