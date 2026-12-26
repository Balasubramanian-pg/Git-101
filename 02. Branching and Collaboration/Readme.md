# 02. Branching and Collaboration

## Lesson Notes

- [Why Branches Matter](./Why%20Branches%20Matter.md)
- [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md)
- [Feature Branch Workflow](./Feature%20Branch%20Workflow.md)
- [Remote Repositories](./Remote%20Repositories.md)
- [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md)
- [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md)
- [Submodules](./Submodules.md)

## Git Functions Reference

| Git Function | Used For | Used When | Lesson Mentioned |
| :--- | :--- | :--- | :--- |
| `git checkout <branch>` | Switches the working directory to an existing branch (e.g., `main` or `feature/user-auth`). | Moving between branches during development or before syncing/merging. | [Feature Branch Workflow](./Feature%20Branch%20Workflow.md), [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git checkout -b <branch>` | Creates a new branch and immediately switches to it. | Starting isolated work on a new feature or submodule update. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Feature Branch Workflow](./Feature%20Branch%20Workflow.md), [Submodules](./Submodules.md) |
| `git branch -vv` | Lists local branches along with their configured upstream tracking branches. | Checking which remote branch each local branch tracks. | [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md), [Remote Repositories](./Remote%20Repositories.md) |
| `git branch --set-upstream-to=<remote>/<branch> <local>` | Links an existing local branch to a remote tracking branch. | Setting upstream tracking after creating a branch without `-u`. | [Remote Repositories](./Remote%20Repositories.md) |
| `git branch -d <branch>` | Deletes a merged local branch safely. | Cleaning up local feature branches after they have been merged. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Feature Branch Workflow](./Feature%20Branch%20Workflow.md) |
| `git remote -v` | Lists configured remote repositories and their fetch/push URLs. | Verifying remote names and URLs after adding or updating a remote. | [Remote Repositories](./Remote%20Repositories.md) |
| `git remote add <name> <url>` | Registers a new remote repository (e.g., `upstream`). | Tracking an original repository alongside your fork (`origin`). | [Remote Repositories](./Remote%20Repositories.md) |
| `git remote remove <name>` | Removes a configured remote from the local repository. | Cleaning up an obsolete or unused remote. | [Remote Repositories](./Remote%20Repositories.md) |
| `git remote rename <old> <new>` | Renames an existing remote reference. | Changing a remote alias (e.g., renaming `origin` to `main-repo`). | [Remote Repositories](./Remote%20Repositories.md) |
| `git remote set-url <name> <new-url>` | Updates the URL of an existing remote. | Pointing a remote to a moved repository or switching between HTTPS/SSH. | [Remote Repositories](./Remote%20Repositories.md) |
| `git fetch <remote>` | Downloads objects and references from a remote without modifying the working directory. | Safely inspecting incoming remote changes before merging or rebasing. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md), [Remote Repositories](./Remote%20Repositories.md), [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git fetch --prune` | Fetches updates and removes stale local remote-tracking refs deleted on the server. | Keeping local `origin/*` references clean after remote branches are deleted. | [Feature Branch Workflow](./Feature%20Branch%20Workflow.md) |
| `git log HEAD..origin/main` | Shows commits present on `origin/main` that are not yet in local `HEAD`. | Reviewing incoming remote commits after `git fetch` and before merging. | [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md), [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git pull` / `git pull <remote> <branch>` | Fetches from the remote and immediately merges into the current branch. | Quickly updating your current branch with remote changes (prefer `fetch` + inspect when conflicts are likely). | [Feature Branch Workflow](./Feature%20Branch%20Workflow.md), [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md), [Remote Repositories](./Remote%20Repositories.md), [Submodules](./Submodules.md), [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git push <remote> <branch>` | Uploads local commits to the specified remote branch. | Sharing committed work with your team on a remote repository. | [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md), [Remote Repositories](./Remote%20Repositories.md), [Submodules](./Submodules.md), [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git push -u <remote> <branch>` | Pushes a branch and sets up upstream tracking in one step. | Publishing a new local branch for the first time so future bare `git pull`/`push` work. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md), [Remote Repositories](./Remote%20Repositories.md) |
| `git push <remote> --delete <branch>` | Deletes a branch from the remote repository. | Removing a feature branch remotely after its PR is merged. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Feature Branch Workflow](./Feature%20Branch%20Workflow.md), [Push, Pull, Fetch, Upstream Branches](./Push%20Pull%20Fetch%20Upstream%20Branches.md) |
| `git merge <branch>` | Integrates changes from another branch (e.g., `origin/main` or `main`) into the current branch. | Syncing local `main` with `origin/main` or updating a feature branch with `main`. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git merge --abort` | Cancels an in-progress merge and restores the pre-merge state. | Backing out cleanly when a sync merge produces unexpected conflicts. | [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git rebase <branch>` | Replays current branch commits on top of the target branch (e.g., `main`). | Keeping a feature branch up to date with linear history before merging. | [Syncing Local Main With Remote](./Syncing%20Local%20Main%20With%20Remote.md) |
| `git add .` / `git add <submodule-dir>` | Stages changes in the working directory or updates a submodule pointer commit. | Staging resolved conflict edits or committing a new submodule reference in the parent repo. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Submodules](./Submodules.md) |
| `git commit` / `git commit -m "<message>"` | Records staged changes (including merge resolutions or submodule updates). | Finalizing conflict resolutions or updating the parent repo's submodule pointer. | [Branch, Remote, Merge, and Pull Request Workflow](./Branch,%20Remote,%20Merge,%20and%20Pull%20Request%20Workflow.md), [Submodules](./Submodules.md) |
| `git clone --recurse-submodules <url>` | Clones a repository and initializes/updates all nested submodules at once. | Cloning a parent repo that depends on submodules in a single command. | [Submodules](./Submodules.md) |
| `git submodule init` | Initializes local configuration for submodules listed in `.gitmodules`. | Setting up submodules after a standard (non-recursive) clone. | [Submodules](./Submodules.md) |
| `git submodule update` | Checks out the exact submodule commits recorded in the parent repository. | Populating submodule files after `git submodule init`. | [Submodules](./Submodules.md) |
| `git submodule update --remote` | Fetches and updates submodules to the latest commit on their tracked remote branch. | Pulling newer upstream commits for submodules into your project. | [Submodules](./Submodules.md) |

---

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

---

## Connected in Github-101

- [Pull Requests Tab Overview](https://github.com/Balasubramanian-pg/Github-101/blob/main/interface/pull-requests/README.md) — Branches create safe parallel workspaces locally; GitHub Pull Requests are how teams review, discuss, test, and merge those branches back together.

> **Cross-repo map:** [Browse all 60 Git-101 ↔ Github-101 connections](https://github.com/Balasubramanian-pg/Git-101/blob/main/GITHUB-101-CONNECTIONS.md).
