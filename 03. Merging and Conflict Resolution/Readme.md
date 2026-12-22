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
