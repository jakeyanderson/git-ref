# `git cherry-pick`

## Overview
`git cherry-pick` is a command that allows you to select an individual commit from one branch and apply it onto another. This is in contrast to `git merge` or `git rebase`, which typically apply many commits at once.

Think of it like picking a *ripe cherry* from one tree and placing it onto a branch of another tree. You get just that one cherry, not the entire branch it came from.
## Table of Contents
- [`git cherry-pick`](#git-cherry-pick)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [When Should You Use `git cherry-pick`?](#when-should-you-use-git-cherry-pick)
    - [The Basic Workflow](#the-basic-workflow)
    - [Cherry-Picking Multiple Commits](#cherry-picking-multiple-commits)
    - [Important Options and Flags](#important-options-and-flags)
    - [Handling Conflicts](#handling-conflicts)
      - [Pitfalls and Best Practices](#pitfalls-and-best-practices)



## When Should You Use `git cherry-pick`?

This command is incredibly useful in several common scenarios:

1.  **Hotfixes:** You've fixed a critical bug on a development branch (e.g., `develop`) and need to apply that *exact* fix to your production branch (e.g., `main`) immediately, without bringing over any other unfinished features from `develop`.
2.  **Accidental Commits:** You accidentally made a commit to the wrong branch. You can switch to the correct branch and cherry-pick the commit from the incorrect one, then reset the incorrect branch.
3.  **Selective Feature Porting:** A feature branch contains several commits, but you only want to incorporate one or two of them into another branch for a demo or a partial release.
4.  **Collaboration:** A colleague has a useful commit on their feature branch that you need for your own work, but you don't want to merge their entire branch yet.

### The Basic Workflow

Let's walk through the fundamental steps.

**Step 1: Identify the Commit**

First, you need the hash of the commit you want to pick. You can find this using `git log`. Navigate to the branch that *has* the commit you want.

```bash
# Switch to the branch with the desired commit
git checkout feature-branch

# Find the commit hash
git log --oneline
```

Your output will look something like this:

```
a1b2c3d (HEAD -> feature-branch) Add new login validation
f4e5d6c Update user profile page
c7b8a9e (origin/main, main) Fix typo in header
```

Let's say you want to apply the `Add new login validation` commit (`a1b2c3d`) to your `main` branch. Copy its hash.

**Step 2: Switch to the Target Branch**

Now, check out the branch where you want to *apply* the commit.

```bash
git checkout main
```

**Step 3: Cherry-Pick the Commit**

Use the `git cherry-pick` command with the commit hash you copied.

```bash
git cherry-pick a1b2c3d
```

Git will now take the changes introduced by commit `a1b2c3d` and apply them to your current branch (`main`). It creates a **new commit** on `main` that has the same changes and commit message.

**Important Note:** The cherry-picked commit on the new branch will have a **different hash**. It's a new commit that happens to mirror the changes of the original.

### Cherry-Picking Multiple Commits

You can cherry-pick multiple commits at once.

**1. One by One (in order):**

You can list multiple commit hashes in the order you want them applied.

```bash
# Applies f4e5d6c first, then a1b2c3d
git cherry-pick f4e5d6c a1b2c3d
```

**2. A Range of Commits:**

This is very powerful. You can specify a range of commits. The syntax can be a bit tricky.

  * `git cherry-pick A..B`: This picks all commits **after** `A` up to and including `B`. `A` itself is *not* included.
  * `git cherry-pick A^..B`: This picks all commits from `A` up to and including `B`. `A` *is* included.

**Example:**
Imagine a history like this on `feature-branch`:
`D <-- C <-- B <-- A`

```bash
# On your target branch...

# This will pick commits B and C
git cherry-pick A..C

# This will pick commits A, B, and C
git cherry-pick A^..C
```

### Important Options and Flags

You can modify the behavior of `cherry-pick` with these useful flags:

  * `-e` or `--edit`:
    This will open your default text editor before the commit is made, allowing you to edit the commit message. This is useful for adding context about why the commit was cherry-picked.

    ```bash
    git cherry-pick a1b2c3d --edit
    ```

  * `-n` or `--no-commit`:
    This applies the changes from the commit to your working directory and stages them, but it **does not** create a new commit. This is useful if you want to cherry-pick several commits and then squash them into a single commit, or if you want to make additional changes before committing.

    ```bash
    git cherry-pick a1b2c3d --no-commit
    git cherry-pick f4e5d6c --no-commit
    # Now make any other changes...
    git commit -m "Incorporate login validation and profile updates"
    ```

  * `-x`:
    This is a best-practice flag. It automatically appends a line to the original commit message that says `(cherry picked from commit <original-commit-hash>)`. This is extremely helpful for future tracking to know where a commit came from.

    ```bash
    git cherry-pick a1b2c3d -x
    ```

### Handling Conflicts

Just like with a `merge` or `rebase`, you can run into conflicts if the changes in the picked commit overlap with changes in your target branch.

When a conflict occurs, `git cherry-pick` will pause.

**Step 1: Identify the Conflict**

Run `git status` to see which files have conflicts.

```bash
git status
# On branch main
# You are currently cherry-picking commit a1b2c3d.
#   (fix conflicts and run "git cherry-pick --continue")
#   (use "git cherry-pick --skip" to skip this patch)
#   (use "git cherry-pick --abort" to cancel the cherry-pick operation)
#
# Unmerged paths:
#   (use "git add <file>..." to mark resolution)
#         both modified:   src/app/login.js
```

**Step 2: Resolve the Conflict**

Open the conflicting file(s) (e.g., `src/app/login.js`). You will see the standard Git conflict markers:

```javascript
<<<<<< HEAD
  // Code from your current branch (main)
  const user = await AuthService.login(username);
=======
  // Code from the commit you are picking (a1b2c3d)
  const user = await LoginService.validateUser(username, password);
>>>>>> a1b2c3d... Add new login validation

// Git conflict markers slightly changed to prevent interpolation in IDE (removed one '<' and one '>').
```

Edit the file to resolve the differences. Remove the `<<<<<<<`, `=======`, and `>>>>>>>` markers, leaving only the code you want to keep.

**Step 3: Continue the Process**

Once you have resolved all conflicts in the file, stage it:

```bash
git add src/app/login.js
```

Then, tell Git to continue the cherry-pick process:

```bash
git cherry-pick --continue
```

Git will now create the commit.

**Aborting a Cherry-Pick:**
If you get overwhelmed by conflicts or decide you made a mistake, you can always cancel the operation and return your branch to its state before you started.

```bash
git cherry-pick --abort
```

#### Pitfalls and Best Practices

  * **Duplicate Commits:** Remember that `cherry-pick` creates *new* commits. If you later try to merge the branch you picked *from* (e.g., `feature-branch`) into the branch you picked *to* (e.g., `main`), Git might see the same changes applied twice and create conflicts. The `-x` flag helps, but it's something to be aware of.
  * **Use `merge` when appropriate:** If you need the *entire history* of a feature branch, a `git merge` is almost always a better and safer choice. Cherry-pick is for surgical, specific cases.
  * **Avoid on Public Branches:** Avoid cherry-picking commits from one public branch to another if possible, as it can confuse collaborators who see what appears to be duplicate work. A merge is often more transparent.
  * **Always Use `-x`:** It costs nothing and provides invaluable context for anyone (including your future self) looking at the git history.