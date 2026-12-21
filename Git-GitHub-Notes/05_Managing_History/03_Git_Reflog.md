
# Git Reflog

## 1. What is Git Reflog?

Git Reflog means Reference Logs.

It records the previous positions of HEAD and branch references in a local Git repository.

**In simple words:**

Git Reflog maintains a history of where HEAD has pointed. It helps us find and recover commits that seem lost.

### Why do we use Git Reflog?

- To recover accidentally deleted branches.
- To recover commits after an accidental reset.
- To find previous commit positions.
- To recover work that is no longer visible in normal Git history.

## 2. Basic Git Reflog Command

```bash
git reflog
```

This command displays the recent movements of HEAD.

### Example Output:

```text
a1b2c3d HEAD@{0}: commit: Add login feature
e4f5g6h HEAD@{1}: checkout: moving from main to feature
i7j8k9l HEAD@{2}: commit: Initial commit
```

### Understanding the Output

- `HEAD@{0}` – Most recent reference update.
- `HEAD@{1}` – Previous reference update.
- `HEAD@{2}` – Older reference update.
- Commit hash – Unique identification of a commit.
- Description – Shows what action was performed.

## 3. Git Reflog Diagram

![Git Reflog Diagram](Git-Reflog.png)

### Diagram Explanation

**Before Reset:**

- Our branch contains commits A, B, C and D.
- HEAD points to commit D.

**After Accidental Reset:**

- HEAD moves backwards to commit B.
- Commits C and D are no longer part of the current branch history.

**Reflog Records:**

- `HEAD@{0}` points to the current position B.
- `HEAD@{1}` remembers the previous position D.
- We can use the commit hash of D to recover our work.

## 4. How to Recover a Lost Commit?

Suppose we accidentally move our branch backwards and want to recover our previous commit.

### Step 1: Check Reflog

```bash
git reflog
```

### Step 2: Find the Commit Hash

Find the commit hash that you want to recover.

### Step 3: Create a New Branch

```bash
git branch recovered-work <commit-hash>
```

This creates a new branch pointing to the selected commit.

### Step 4: Switch to the New Branch

```bash
git switch recovered-work
```

Now you can access the recovered commit and its history.

## 5. Useful Git Reflog Commands

| Command | Use |
|---|---|
| `git reflog` | Shows recent HEAD movements |
| `git reflog --all` | Shows reflog entries for all available references |
| `git reflog show main` | Shows the reflog for the main branch |
| `git reflog expire` | Expires old reflog entries |

## 6. Difference Between Git Log and Git Reflog

| Git Log | Git Reflog |
|---|---|
| Shows commit history reachable from the selected reference. | Shows recent movements of references. |
| Helps us understand project history. | Helps us recover previous positions. |
| Does not normally show commits that are no longer reachable. | Can show commits that are no longer reachable through a branch. |

## 7. Important Points

- Git Reflog is stored locally.
- It helps recover accidentally lost commits.
- `HEAD@{0}` represents the latest reflog entry.
- Reflog entries are not permanent and can expire.
- Reflog is useful after accidental reset or branch deletion.
- Creating a new branch from a recovered commit is a safe way to preserve it.

**Note:** Reflog is not a replacement for a backup. Always be careful before using `git reset --hard`.

## 8. Interview Questions

**Q1. What is Git Reflog?**

Git Reflog records the previous positions of HEAD and branch references.


**Q2. What is the use of Git Reflog?**

It helps us find and recover commits that seem lost.


**Q3. Which command is used to view Reflog?**

```bash
git reflog
```


**Q4. What does HEAD@{0} mean?**

It represents the most recent entry in the reflog.


**Q5. What is the difference between Git Log and Git Reflog?**

Git Log shows commit history, whereas Git Reflog shows the previous movements of references.


**Q6. Can Git Reflog help recover a deleted branch?**

Yes. If the relevant reflog entry or commit is still available, we can find its commit hash and create a new branch from it.
