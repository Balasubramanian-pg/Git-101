# 03. Merging and Conflict Resolution

## Lesson Notes

- [Merging Branches](./Merging%20Branches.md)
- [Fast Forward vs Merge Commit](./Fast%20Forward%20VS%20Merge%20Commit.md)
- [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md)
- [Basic Conflict Resolution in a Team Context](./Basic%20Conflict%20Resolution%20in%20a%20Team%20Context.md)
- [Rebase](./Rebase.md)

## Git Functions Reference

| Git Function | Used For | Used When | Lesson Mentioned |
| :--- | :--- | :--- | :--- |
| `git checkout <branch>` | Switches to the target branch (e.g., `main` or `feature/user-auth`). | Preparing to merge into `main` or rebase a feature branch. | [Merging Branches](./Merging%20Branches.md), [Rebase](./Rebase.md) |
| `git fetch origin` | Downloads remote updates without modifying local files. | Getting the latest remote refs before merging or pulling. | [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md), [Merging Branches](./Merging%20Branches.md) |
| `git pull origin main` | Fetches and merges the latest `origin/main` into local `main`. | Updating local `main` before merging a feature branch. | [Merging Branches](./Merging%20Branches.md) |
| `git merge <branch>` | Integrates changes from another branch into the current branch. | Merging a completed feature branch or `origin/main`. | [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md), [Merging Branches](./Merging%20Branches.md) |
| `git merge --no-ff <branch>` | Always creates a merge commit, even when fast-forward is possible. | Preserving feature branch grouping/boundaries in history. | [Fast Forward vs Merge Commit](./Fast%20Forward%20VS%20Merge%20Commit.md) |
| `git merge --ff-only <branch>` | Only completes the merge if it can fast-forward cleanly. | Enforcing a strictly linear history without merge commits. | [Fast Forward vs Merge Commit](./Fast%20Forward%20VS%20Merge%20Commit.md) |
| `git merge --abort` | Aborts an in-progress merge and restores the pre-merge state. | Backing out of a merge conflict to restart or rethink the approach. | [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md) |
| `git add <file>` / `git add .` | Marks conflicted files as resolved after editing out conflict markers. | Finalizing conflict resolution during a merge or rebase. | [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md), [Rebase](./Rebase.md) |
| `git commit` | Creates the merge commit once all conflicts are resolved and staged. | Completing a merge after resolving conflicts. | [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md) |
| `git config --global merge.tool <tool>` | Sets the default visual merge tool (e.g., `vscode`). | Configuring a graphical editor to help resolve complex conflicts. | [Merge Conflicts and Resolution](./Merge%20Conflicts%20And%20Resolution.md) |
| `git push origin main` | Uploads merged commits on local `main` to the remote repository. | Publishing a completed merge to `origin`. | [Merging Branches](./Merging%20Branches.md) |
| `git branch -d <branch>` | Safely deletes a merged local branch. | Cleaning up a feature branch locally after merging. | [Merging Branches](./Merging%20Branches.md) |
| `git push origin --delete <branch>` | Deletes a branch from the remote repository. | Removing the remote feature branch after merging. | [Merging Branches](./Merging%20Branches.md) |
| `git log` / `git log --oneline` | Displays commit history (compactly with `--oneline`). | Checking history structure before/after a merge or rebase. | [Fast Forward vs Merge Commit](./Fast%20Forward%20VS%20Merge%20Commit.md), [Rebase](./Rebase.md) |
| `git log --merge` | Lists commits that are involved in an active merge conflict. | Understanding why a merge conflict occurred. | [Merging Branches](./Merging%20Branches.md) |
| `git revert -m 1 <merge-commit-hash>` | Creates a new commit that undoes a merge commit relative to parent `1`. | Safely rolling back a bad merge already pushed to a shared branch. | [Merging Branches](./Merging%20Branches.md) |
| `git rebase <branch>` | Replays commits from the current branch onto the tip of `<branch>`. | Moving a feature branch onto the latest `main` for a linear history. | [Rebase](./Rebase.md) |
| `git rebase --continue` | Resumes an in-progress rebase after resolving and staging conflicts. | Advancing to the next commit during a conflicting rebase. | [Rebase](./Rebase.md) |
| `git rebase --abort` | Cancels an in-progress rebase and restores the branch to its original state. | Stopping a rebase cleanly when conflicts become too complex. | [Rebase](./Rebase.md) |
| `git rebase --skip` | Skips the current conflicting commit and continues rebasing. | Dropping a commit whose changes are already present or unnecessary. | [Rebase](./Rebase.md) |
| `git rebase -i HEAD~<N>` | Opens interactive rebase to reorder, edit, or squash the last `N` commits. | Cleaning up local commit history before opening a pull request. | [Rebase](./Rebase.md) |
| `git bisect` | Binary-searches history to find the commit that introduced a bug. | Debugging regressions in a clean, linear (rebased) history. | [Rebase](./Rebase.md) |
| `git reflog` | Lists recent positions of `HEAD` and branch tips. | Locating the pre-rebase commit hash when recovering from a mistake. | [Rebase](./Rebase.md) |
| `git reset --hard HEAD@{n}` | Resets `HEAD`, index, and working directory to a previous reflog entry. | Recovering a branch after a botched rebase. | [Rebase](./Rebase.md) |

---

Merging combines the histories of two branches into a single timeline, and **conflict resolution** is what you do when Git cannot automatically decide which edits to keep. Most merges finish cleanly; conflicts only happen when two histories diverge on overlapping lines, file modes, or rename/delete operations.

## How Git Computes a Merge

Git performs a **3-way merge** using three snapshots:

1. **Merge base (common ancestor):** The commit where the two branches last shared history (`git merge-base main feat/auth`).
2. **Ours (`HEAD`):** The tip of your current branch.
3. **Theirs:** The tip of the branch being merged in.

For every changed region, Git compares `base -> ours` against `base -> theirs`. If only one side changed a line, Git takes that change. If both sides changed the same line differently, Git stops and writes conflict markers into the index and working tree.

---

## Merge Modes & Flags

| Command / Flag | What It Does | When to Use |
| --- | --- | --- |
| `git merge feat/auth` | Fast-forwards if `main` hasn't moved; otherwise creates a 2-parent merge commit. | Default local merge for feature branches. |
| `git merge --no-ff feat/auth` | Always creates a merge commit, even if a fast-forward is possible. | Preserving PR/feature boundaries in `git log --graph`. |
| `git merge --ff-only feat/auth` | Succeeds only if no merge commit is needed; aborts otherwise. | Keeping `main` strictly linear during syncs. |
| `git merge --squash feat/auth` | Stages all branch changes as one uncommitted diff without recording a merge parent. | Collapsing noisy WIP commits into one clean commit. |
| `git merge --no-commit --no-ff` | Pauses before committing so you can inspect or run tests first. | High-risk integrations or release branches. |

---

## Step-by-Step Conflict Resolution Workflow

1. **Start the merge & inspect:**
```bash
git switch main
git pull --ff-only
git merge feat/auth
git status

```


Look under **Unmerged paths** for `both modified`, `both added`, `deleted by us`, or `deleted by them`.
2. **Inspect all three versions if needed:**
```bash
git diff --ours
git diff --theirs
git show :1:path/to/file   # base
git show :2:path/to/file   # ours
git show :3:path/to/file   # theirs

```


3. **Resolve the file(s):** Edit out `<<<<<<<`, `=======`, and `>>>>>>>` so the resulting code preserves the intended behavior of both branches (not just blindly picking one side).
4. **Stage and finalize:**
```bash
git add path/to/file
git merge --continue

```


To abandon before committing, run `git merge --abort`.

---

## Special Conflict Cases

* **Delete/modify conflicts:** One branch deleted a file while the other edited it. Run `git add <file>` to keep the edited version, or `git rm <file>` to confirm deletion.
* **Rename/edit conflicts:** Git usually detects renames automatically, but if both sides renamed or modified heavily, verify both paths with `git status` before staging.
* **Binary conflicts:** Git cannot insert markers into binaries (images, lockfiles, archives). Choose a side with `git checkout --ours -- <file>` or `git checkout --theirs -- <file>`, regenerate if needed (e.g., lockfiles), and `git add <file>`.
* **Rebase label inversion:** During `git rebase`, `HEAD` / "ours" refers to the upstream branch you are rebasing *onto*, and "theirs" refers to your own commit being replayed.

---

## Preventing & Recovering from Bad Merges

* **Reduce overlap early:** Keep PRs small, separate formatting/refactors from logic, and merge `main` into long-lived branches frequently.
* **Use `rerere` cautiously:** `git config rerere.enabled true` remembers past conflict resolutions and reuses them—great for repeated rebases, risky if an earlier resolution had a bug.
* **Undo an uncommitted merge:** `git merge --abort` (or `git reset --merge` if you want to keep working-tree edits clear of merge state).
* **Undo a committed merge on `main`:** `git revert -m 1 <merge-commit-sha>` reverts back to parent `1` (`main`). Because Git remembers the merge happened, re-merging that same feature branch later usually requires reverting the revert first.

---

## Connected in Github-101

- [Merge Conflicts and Merge Strategies](https://github.com/Balasubramanian-pg/Github-101/blob/main/interface/pull-requests/merge-conflicts-and-strategies.md) — Bridges local Git merge concepts directly to GitHub's browser conflict editor and the three merge buttons inside every pull request.

> **Cross-repo map:** [Browse all 60 Git-101 ↔ Github-101 connections](https://github.com/Balasubramanian-pg/Git-101/blob/main/GITHUB-101-CONNECTIONS.md).
