# Git Rebase

## 2.What is Git Rebase?

**Definition:** `git rebase` is used to move or replay commits from one branch onto another branch.

**In simple words:** Rebase takes the commits from a feature branch and places them on top of the latest commit of another branch.

### Why Do We Use Git Rebase?

- To keep Git history clean and organized.
- To create a linear commit history.
- To include the latest changes from another branch.

### Understanding Rebase Diagram:



![Git Rebase Diagram](Git-Rebase.png)


**Before Rebase:**

- `main` has a new commit called B.
- `feature` has two commits called C and D.
- Both branches started from the same commit A.

The branches have moved in different directions.

**After Rebase:**

- Git takes the commits from the feature branch.
- It replays them on top of the latest main commit.
- Git creates new versions of those commits.
- All commits appear in a straight line.

**Important:** Replayed commits have new commit IDs (hashes).

### Commands:

First, switch to the feature branch:

```bash
git switch feature
```

Rebase the feature branch onto main:

```bash
git rebase main
```

This command replays the feature branch commits on top of the latest main branch commit.

### Resolving Rebase Conflicts

If a conflict occurs, follow these steps:

**Step 1:** Open the file showing the conflict.

**Step 2:** Resolve the conflict manually.

**Step 3:** Stage the resolved file.

```bash
git add filename
```

**Step 4:** Continue the rebase.

```bash
git rebase --continue
```

To cancel the rebase:

```bash
git rebase --abort
```

### Difference Between Git Merge and Git Rebase

| Git Merge | Git Rebase |
|---|---|
| Joins two branch histories. | Replays commits onto another base. |
| Can create a merge commit. | Does not create a merge commit. |
| Preserves original branch history. | Rewrites the commits being replayed. |
| History may have branches. | Creates a linear history. |

### Important Points

- Rebase helps maintain a clean and linear history.
- Rebase does not create a merge commit.
- Rebase creates new commit IDs for replayed commits.
- Avoid rebasing commits on shared branches.

### Interview Questions

**Q1. What is Git Rebase?**

Ans: Git Rebase is used to move commits from one branch onto another branch.


**Q2. Why do we use Git Rebase?**

Ans: To keep Git history clean and linear.


**Q3. Which command is used for rebase?**

Ans: `git rebase branch-name`


**Q4. What is the difference between Merge and Rebase?**

Ans: Merge joins branch histories, whereas Rebase replays commits onto another branch.


**Q5. Which command cancels a rebase?**

Ans: `git rebase --abort`
