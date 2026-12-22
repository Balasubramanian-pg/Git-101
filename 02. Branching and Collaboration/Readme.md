## How Git Branches Actually Work Under the Hood

A Git branch is **not** a copy of your working directory. It is a 41-byte text file inside `.git/refs/heads/` containing a single SHA-1 or SHA-256 commit hash. `HEAD` is a symbolic reference (usually pointing to `ref: refs/heads/<branch>`) that tells Git which branch your next commit will advance.

* **Fast-forward vs. 3-way merge:** If `main` has not moved since you branched off, Git simply moves the `main` pointer forward (fast-forward). If both branches have new commits, Git finds their **merge base** (lowest common ancestor), compares `base -> main` and `base -> feature`, and records a **merge commit** with two parents.
* **Remote-tracking branches (`refs/remotes/origin/*`):** Local caches of the remote's state. They update on `git fetch`, not automatically while you edit locally.
* **Detached `HEAD`:** Happens when you check out a raw commit hash or tag instead of a branch. Commits made there are valid, but orphan easily unless you attach a branch (`git switch -c recovery-branch`).

---

## Branching & Sync Command Reference

| Scenario | Command | Subtle Behavior / Guardrail |
| --- | --- | --- |
| Create from specific base | `git switch -c feat/api origin/main` | Anchors off the fetched remote state, not a stale local `main`. |
| Rename current branch | `git branch -m feat/auth-v2` | Updates local ref; push new name and delete old remote ref. |
| Track upstream explicitly | `git push -u origin feat/auth` | Sets `branch.feat/auth.remote` and `merge` for bare `git pull`/`push`. |
| Prune stale remote refs | `git fetch --prune` | Removes local `origin/*` pointers for branches deleted on the server. |
| Safe force update | `git push --force-with-lease` | Fails if someone else pushed since your last fetch; safer than `-f`. |
| Abort a messy operation | `git merge --abort` / `git rebase --abort` | Restores pre-operation state cleanly. |

---

## Integration Strategies: Deep Comparison

| Strategy | Resulting Graph | Best For | Main Risk |
| --- | --- | --- | --- |
| **Merge commit** (`--no-ff`) | Non-linear, explicit feature boundaries | Audit trails, release grouping, shared branches | Noisy `git log --graph` on high-volume repos |
| **Rebase** (`git rebase main`) | Linear, re-based commit sequence | Clean bisectability, small PR stacks | Rewriting shared history breaks teammates' checkouts |
| **Squash merge** | 1 commit per PR on `main` | Noisy WIP/typo commits during drafting | Loses granular commit-by-commit context unless noted in PR body |
| **Fast-forward** (`--ff-only`) | Strictly linear without rewriting | Single-author or tightly serialized updates | Fails whenever `main` advances concurrently |

### Rebase Mechanics & The `--force-with-lease` Rule

Rebasing computes the patch diff of each commit on your branch, checks out the target base, and applies those patches as **new commits with new hashes**. Because the hashes change, re-publishing an already-pushed branch requires replacing remote history:

1. Run `git fetch origin` so your lease expectation is current.
2. Run `git rebase origin/main` (resolve any per-commit stops with `git add` and `git rebase --continue`).
3. Run `git push --force-with-lease origin feat/auth`.

> If a teammate pushed a review fix to your branch while you were rebasing, `--force-with-lease` aborts instead of silently clobbering their commit.

---

## End-to-End Collaboration & Code Review Lifecycle

1. **Isolate & name clearly:** Use prefixes (`feat/`, `fix/`, `refactor/`, `docs/`, `chore/`) and link issue/ticket IDs so history is searchable.
2. **Keep commits atomic:** Each commit should represent one cohesive change that compiles or passes unit tests on its own—this makes `git revert` and `git bisect` reliable.
3. **Open a draft PR early:** Share architectural direction and edge cases before polishing every line.
4. **Respond to review in layers:** Separate mechanical nits from design changes; avoid force-pushing over resolved review threads if your team prefers commenting on specific commit SHAs.
5. **Enforce branch protections:** Require passing CI, up-to-date branches (or merge queues), and CODEOWNERS approval before merging.
6. **Clean up both sides:** Delete the remote branch on merge, then run `git switch main && git pull --ff-only && git fetch --prune && git branch -d <merged-branch>`.

---

## Conflict Resolution Playbook

When a conflict occurs, Git pauses and writes three-stage index entries (base, ours, theirs) plus markers in conflicted files:

```text
<<<<<<< HEAD          (current branch / "ours" during merge, or target base during rebase)
const timeoutMs = 5000;
=======
const timeoutMs = 10000;
>>>>>>> feat/retries  (incoming branch / "theirs" during merge, or your commit during rebase)

```

* **During `git merge`:** `HEAD` is your target branch; the incoming name is the branch being merged.
* **During `git rebase`:** **The labels invert mentally**—`HEAD` is the upstream commit you are rebasing *onto*, and the incoming block is *your* commit being replayed.
* **Inspecting both sides cleanly:** Use `git diff --ours`, `git diff --theirs`, or a visual tool (`git mergetool`). For **delete/modify** conflicts, `git status` tells you whether to keep the file (`git add`) or remove it (`git rm`).
* **Recovering from a bad resolution:** If you already committed a broken merge, `git revert -m 1 <merge-commit-sha>` undoes it on `main` (note: reverting a merge commit makes future re-merges of the original branch tricky unless you revert the revert or coordinate carefully).
