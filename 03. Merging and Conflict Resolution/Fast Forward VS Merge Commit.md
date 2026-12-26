# Fast-Forward vs Merge Commit

## The Mechanical Difference

Git integrates branches in two distinct ways. Understanding which occurs and why matters for history clarity.

**Fast-forward** happens when the target branch has no new commits since the feature branch diverged. 
- Git simply moves the target branch pointer forward to match the feature branch. 
- No new commit is created. 
- The history remains linear because no actual merging occurred.
- The branches were never truly separate in terms of commit content.

**Merge commit** occurs when both branches have advanced independently. 
- Git creates a new commit with two parents: one from each branch.
- This preserves the fact that parallel development happened.
- The history shows a fork and rejoin pattern.

## When Each Occurs

Fast-forward is **automatic** when you branch from main, make commits, and no one else pushes to main during your work. 
The moment another developer merges their work to main while you are developing, _**fast-forward becomes impossible**_. 
- Your branches have diverged.
- Git must create a merge commit to reconcile the two lines of history.

You can force a merge commit even when fast-forward is possible using the `--no-ff` flag. \
This creates an **explicit integration point** in history regardless of whether it is technically necessary.

```bash
git merge --no-ff feature/user-auth
```

Conversely, you can prevent merge commits and force fast-forward only by using `--ff-only`. 

>[!Tip]
>If fast-forward is not possible, the merge fails entirely.

```bash
git merge --ff-only feature/user-auth
```

## Tradeoffs

### Fast-forward

| Advantages | Disadvantages |
|---|---|
| Clean linear history. | Loses information about when and how features were integrated. |
| No extra merge commits cluttering the log. | You cannot distinguish which commits belonged to which feature after the fact. |
| Easy to follow with simple tools like `git log --oneline`. | The branch structure disappears from history. |
| Works well for small teams or solo developers where branch divergence is rare. | |

### Merge commit

| Advantages | Disadvantages |
|---|---|
| Preserves topical grouping. | Clutters history with merge noise. |
| All commits from a feature remain visually connected through the merge commit. | Complex projects accumulate hundreds of merge commits that add little value. |
| Makes it easy to revert an entire feature by reverting the merge commit. | Makes `git log` output harder to read without filtering. |
| Provides audit trail showing when integration decisions were made. | |

## Team Conventions

- Most professional teams standardize on one approach. 
- Consistency matters more than which method you choose.
- Teams using pull request workflows often prefer `--no-ff` merges because the PR represents a logical unit of work worth preserving in history.
- The merge commit acts as a boundary marker between features.
- Teams practicing frequent rebasing before merge often end up with mostly fast-forward merges.
- By rebasing the feature branch onto the latest main before merging, they ensure the target has not moved.
- This produces linear history but requires discipline about keeping branches short.

## Visual Comparison

Here are two separate Mermaid diagrams using `flowchart LR` to mirror the process closely .

### 1. Fast-forward-style diagram

```mermaid
flowchart LR
    A["A"] --> B["B"] --> C["C"] --> D["D"] --> E["E (main)"]
    D --> F["F"] --> G["G (feature, then main points here too)"]
```

### 2. Merge commit diagram

```mermaid
flowchart LR
    A["A"] --> B["B"] --> C["C"] --> D["D"]
    D --> E["E"] --> F["F (feature)"]
    D --> H["H (main, merge commit)"]
    F --> H
```

Here `H` has two incoming edges: from `D` and from `F`, representing the merge commit.

## Recommendation

- For data engineering teams working on shared repositories, use `--no-ff` for feature branches merged to main.
- The merge commit provides clear boundaries between pipeline changes.
- Use fast-forward for trivial fixes or documentation updates where the overhead of a merge commit adds no value.
- Document your team's preference in the contributing guide.
- Enforce it through branch protection rules if your platform supports requiring merge commits or preventing them.

---

## Connected in Github-101

- [General: Pull Requests and Merge Options](https://github.com/Balasubramanian-pg/Github-101/blob/main/interface/settings/general/pull-requests-and-merge-options.md) — Links Git's merge commit mechanics to the repository Settings toggles that allow Merge commit, Squash and merge, or Rebase and merge.

> **Cross-repo map:** [Browse all 60 Git-101 ↔ Github-101 connections](https://github.com/Balasubramanian-pg/Git-101/blob/main/GITHUB-101-CONNECTIONS.md).
