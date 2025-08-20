# `git-ref`: Yet Another Git Reference

With some summarization and integrtation assistance from Github Copilot and Google Gemini, I'm using this repository to organize my notes/knowledge into a structured document to define a generalzied SOP that defines the Git methods I use (primarily [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/)). This SOP defines branch types and naming, PR and review rules, release and hotfix steps, tagging, conflict resolution, and cleanup. Use the sections/links/pages below for actionable commands and policies. If you find this repo useful and/or have additional contributions/revisions, fork it, and make a PR. I'd be happy to pull your ideas and knowledge into the repo and cite you as a contributor. 

### Table of Contents

- [`git-ref`: Yet Another Git Reference](#git-ref-yet-another-git-reference)
    - [Table of Contents](#table-of-contents)
  - [Generalized `GitFlow` Standardized Operating Procedure](#generalized-gitflow-standardized-operating-procedure)
    - [Purpose](#purpose)
    - [Scope](#scope)
    - [Roles \& Responsibilities](#roles--responsibilities)
    - [Branching model (high level)](#branching-model-high-level)
    - [Naming conventions](#naming-conventions)
    - [Preconditions](#preconditions)
    - [Procedures](#procedures)
      - [Feature work](#feature-work)
      - [Release process](#release-process)
      - [Hotfixes (urgent production fixes)](#hotfixes-urgent-production-fixes)
    - [PR / Review policy](#pr--review-policy)
    - [Merge and tagging rules](#merge-and-tagging-rules)
      - [Date-based version naming](#date-based-version-naming)
    - [Conflict resolution](#conflict-resolution)
    - [Cleanup](#cleanup)
    - [Exceptions and emergency processes](#exceptions-and-emergency-processes)
    - [Enforcement \& Automation](#enforcement--automation)
    - [References](#references)
  - [Additional Reference Documents](#additional-reference-documents)

## Generalized `GitFlow` Standardized Operating Procedure

### Purpose

[GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) is a branching model that teams/developers can follow to manage feature development, releases, and urgent production fixes. It provides a clear, repeatable process for managing branches, releases, and urgent production fixes. This SOP aims to keep `main` as a stable, tagged production history and `develop` as the primary integration branch for day-to-day development. 

### Scope

Applies to all repositories that adopt the GitFlow workflow in this organization. It covers branch naming, creation, merging, tagging, hotfixes, and cleanup. This reference also focuses on command line-based functionality. 

### Roles & Responsibilities

- Developers: create feature branches from `develop`, open PRs, and follow PR templates and CI checks.
- Release Manager (or lead): create release branches, coordinate QA, perform the final merge/tag to `main`.
- On-call / Ops: create hotfix branches from `main` and deploy urgent fixes.
- Reviewers: approve PRs and verify CI and tests before merging.

### Branching model (high level)

- `main`: production-ready, only contains tagged releases. No direct commits.
- `develop`: integration branch for completed features; deployable to staging.
- `feature/*`: short-lived branches branched from `develop` for new features or tasks.
- `release/*`: temporary branches created from `develop` to prepare a release.
- `hotfix/*`: urgent fixes branched from `main` and merged back to both `main` and `develop`.

### Naming conventions

- feature branches: `feature/<short-description>` (e.g., `feature/user-authentication`)
- bugfix branches: `bugfix/<issue-number>-<short>` (optional) (e.g., `bugfix/123-login-error`)
- release branches: `release/v<MAJOR>.<MINOR>.<PATCH>` (e.g., `release/v1.2.0`)
- hotfix branches: `hotfix/v<MAJOR>.<MINOR>.<PATCH>` (e.g., `hotfix/v1.2.1`)

### Preconditions

1. Always start from an up-to-date `develop` or `main`:

```bash
git fetch origin
git checkout develop
git pull origin develop
```

2. Ensure all local tests pass and CI status is green before opening a PR.

### Procedures

#### Feature work

1. Create branch from `develop`:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/<short-description>
```

2. Commit frequently with clear messages. Keep changes scoped to the feature.

3. Push branch and open a Pull Request targeting `develop`.

4. PR requirements before merge:
    - At least one approving reviewer.
    - All CI / automated checks passed.
    - Descriptive PR title and body (link to issue if applicable).

5. Merge into `develop` using `--no-ff` or the repository's squash strategy as agreed by the team.

```bash
git checkout develop
git merge --no-ff feature/<short-description>
git push origin develop
```

6. Delete the remote feature branch after merge.

#### Release process

1. When `develop` is ready for release, the Release Manager creates a release branch:

```bash
git checkout develop
git pull origin develop
git checkout -b release/vX.Y.Z
git push origin release/vX.Y.Z
```

2. On `release/*` perform final QA, update version numbers, and apply small bugfixes. No new features.

3. When approved, finish the release by merging into `main` and `develop`:

```bash
# Merge into main, tag the release
git checkout main
git pull origin main
git merge --no-ff release/vX.Y.Z
git tag -a vX.Y.Z -m "Release vX.Y.Z"
git push origin main --follow-tags

# Merge back into develop to propagate any fixes
git checkout develop
git pull origin develop
git merge --no-ff release/vX.Y.Z
git push origin develop
```

4. Delete the release branch after merges.

5. Deploy `main` to production according to release schedule.

#### Hotfixes (urgent production fixes)

1. Create hotfix branch from `main`:

```bash
git checkout main
git pull origin main
git checkout -b hotfix/vX.Y.Z
```

2. Implement fix, run tests, and push the branch.

3. Open PR targeting `main` (and mention that `develop` must also receive the change).

4. Merge into `main`, tag, and push. Then merge the same hotfix branch into `develop`:

```bash
# Merge into main and tag
git checkout main
git merge --no-ff hotfix/vX.Y.Z
git tag -a vX.Y.Z -m "Hotfix vX.Y.Z"
git push origin main --follow-tags

# Merge into develop
git checkout develop
git pull origin develop
git merge --no-ff hotfix/vX.Y.Z
git push origin develop
```

5. Delete the hotfix branch after merges.

### PR / Review policy

- All changes must go through a Pull Request.
- PRs must include a description, testing notes, and link to issues if relevant.
- At least one approval is required (two approvals recommended for major changes).
- CI must be green before merge.

### Merge and tagging rules

- Use `--no-ff` merges for `feature`, `release`, and `hotfix` merges to preserve context.
- Tag releases on `main` with annotated tags (`git tag -a vX.Y.Z`).
- Push tags with `git push --follow-tags` or `git push origin <tag>`.

#### Date-based version naming

If you prefer date-based version names use the `vX.Y.Z` pattern where:

- `X` = YEAR (four digits)
- `Y` = MONTH (two digits)
- `Z` = DAY (two digits)

Example: a release on August 15, 2025 becomes `v2025.08.15`.

If you need multiple releases on the same day append a numeric suffix: `v2025.08.15.1`, `v2025.08.15.2`, etc.

Quick commands (bash) to create and push a date-based tag:

```bash
# create a tag from today's date (local timezone)
TAG=v$(date +%Y.%m.%d)
git tag -a "$TAG" -m "Release $TAG"
git push origin "$TAG"

# if you need a suffix for multiple releases in one day
TAG_BASE=v$(date +%Y.%m.%d)
SUFFIX=1  # increment as needed
TAG=${TAG_BASE}.${SUFFIX}
git tag -a "$TAG" -m "Release $TAG"
git push origin "$TAG"
```

Notes:

- Use `date -u` if you want UTC-based names: `date -u +%Y.%m.%d`.
- If you adopt date-based releases, consider naming release branches similarly (e.g., `release/v2025.08.15`) to make mapping easier between branches, tags, and deployments.
- Document the chosen convention (local vs UTC, suffix policy) in this SOP so all release authors follow the same rule.

### Conflict resolution

Merge conflicts occur when two branches have divergent changes to the same lines or nearby areas of a file. Conflicts must be resolved carefully to avoid regressions.

1. Triage the conflict in the PR

    - The PR should clearly show which files have conflicts. The PR author adds a short note describing the reason (if known) and the planned approach to resolve.
    - If the conflict is trivial (small formatting or non-overlapping changes), the PR author may resolve it locally. For non-trivial conflicts, add a comment requesting reviewer assistance or a reviewer explicitly assigned to help.

2. Resolve locally (recommended workflow)

    ```bash
    # fetch latest remote refs
    git fetch origin

    # check out the target branch (e.g., develop or main)
    git checkout develop
    git pull origin develop

    # check out your feature branch and rebase or merge target into it
    git checkout feature/<short-description>

    # Option A (recommended for clean history): rebase onto the latest target
    git rebase develop

    # If conflicts occur during rebase, resolve the files, then
    git add <resolved-files>
    git rebase --continue

    # Option B: merge target into branch if your team prefers merges
    # git merge develop
    # resolve conflicts, git add <resolved-files>, git commit

    # run tests locally
    # push the resolved branch (if rebased, use --force-with-lease)
    git push --force-with-lease origin feature/<short-description>
    ```

    Notes:
    - Prefer `git rebase` to keep a linear history for feature branches; use `--force-with-lease` when pushing rebased branches to avoid clobbering others' work.
    - If your branch is shared and rebasing would disrupt collaborators, merge the target into your branch instead.

3. Use a merge tool when helpful

    - Use `git mergetool` or an IDE visual merge tool to make complex conflict resolution safer and clearer.

    ```bash
    git mergetool
    ```

4. Re-run automated checks

    - After resolving and pushing, ensure CI runs and tests pass. Include any manual QA notes in the PR.

5. When a conflict blocks a release or is complex

    - If the conflict affects a release branch or is likely to introduce risk, stop and escalate: notify the Release Manager and at least one reviewer. Consider pairing to resolve the conflict and run additional tests.

6. Aborting a problematic rebase or merge

    ```bash
    # abort a rebase in progress
    git rebase --abort

    # abort a merge in progress
    git merge --abort
    ```

7. Final steps

    - Update the PR description to explain how the conflict was resolved and why the chosen resolution is correct.
    - Request a final review and wait for CI to pass before merging.

Best practices

- Keep branches small and focused to reduce the frequency and complexity of conflicts.
- Pull or rebase frequently against the target branch while developing to catch conflicts early.
- Use clear commit messages for conflict-resolution commits (e.g., `chore: resolve merge conflicts with develop`).
- When in doubt, involve reviewers or the Release Manager as it’s better to take extra time than to introduce a regression into `develop` or `main`.

### Cleanup

- Delete feature, release, and hotfix branches after successful merges to keep the repo tidy.

    - Delete the remote branch after merging (recommended):

        ```bash
        # delete remote branch
        git push origin --delete feature/<short-description>
        # delete your local branch (if merged)
        git branch -d feature/<short-description>
        ```

    - If the local branch isn't merged and you want to force-delete it (use with caution):

        ```bash
        git branch -D feature/<short-description>
        ```

- Pruning remote-tracking branches and what that means

    - Remote-tracking branches are local references that record the state of branches on a remote (for example, `origin/main` or `origin/feature/x`). They live under `refs/remotes/` in your local repository and are updated when you run `git fetch` or `git pull`.

    - When a remote branch is deleted on the server (for example, after a merged PR), the corresponding remote-tracking reference remains in your local repository until you remove it. "Pruning" removes those stale remote-tracking refs so your local view of the remote is accurate.

    - Safe ways to prune:

        ```bash
        # Fetch and prune in one step (recommended)
        git fetch --prune origin

        # Or prune explicitly
        git remote prune origin
        ```

    - To see remote-tracking branches and their status:

        ```bash
        # list remote-tracking branches
        git branch -r

        # show which remote branch each local branch tracks (and whether it's ahead/behind)
        git branch -vv
        ```

    - Important: pruning only removes local references to branches that no longer exist on the remote. It does not delete anything on the remote server.

- Cleaning up merged local branches

    - You can safely delete local branches that have already been merged into a primary branch (for example, `develop`):

        ```bash
        # show branches merged into develop
        git checkout develop
        git fetch origin
        git pull origin develop
        git branch --merged develop

        # delete merged local branches (careful: review list first)
        git branch --merged develop | grep -v "\*\|develop\|main" | xargs -r git branch -d
        ```

    - For automation or CI cleanup, run `git fetch --prune` regularly (for example, in your local workflow before creating branches, and in scheduled CI maintenance jobs).

---

### Exceptions and emergency processes

- If a change must go directly to `main` (extremely rare), document the reason in the PR and notify the Release Manager and team.

### Enforcement & Automation

- Protect `main` with branch protection rules (require PRs, require passing CI, require reviews).
- Protect `develop` where appropriate (require PRs and CI).
- Use CI pipelines to run tests and linters on every PR.

### References

- Vincent Driessen's original GitFlow model: https://nvie.com/posts/a-successful-git-branching-model/
- GitHub documentation on protected branches and tags: https://docs.github.com/

---

This SOP converts the GitFlow explanation into an actionable process. If you want, I can add a one-page quick reference (cheat sheet) with the most-used commands for feature, release, and hotfix workflows and a short diagram. Would you like that added to `gitflow.md` or a separate `gitflow_cheatsheet.md`?

---

## Additional Reference Documents

Find more detailed guides and quick references in the `docs/` folder:

- [Quick References](docs/quick_references.md)
- [Git Merge](docs/git_merge.md)
- [Git Housekeeping](docs/git_housekeeping.md)
- [Git Reset](docs/git_reset.md)
- [Git Stash](docs/git_stash.md)
- [Git Cherry-pick](docs/git_cherry-pick.md)

