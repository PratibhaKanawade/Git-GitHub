
# Merge Commits

## 1.What is Merge Commits?

**Definition:** A merge commit is a special commit created when Git merges two branches that have different histories.

**In simple words:** It joins the changes and histories of two branches into one branch.

### Understanding Merge Commit Diagram

- Orange circles represent commits in the `main` branch.
- Green circles represent commits in the `feature` branch.
- Lines represent the history of commits.
- Pink circle represents the merge commit.

**Steps:**

1. Start with the `main` branch.
2. Create a new `feature` branch.
3. Make commits in the feature branch.
4. Continue making commits in the main branch.
5. Merge the feature branch into main.
6. Git creates a merge commit to join both histories.

### Commands:

Switch to the main branch:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature
```

Push changes to GitHub:

```bash
git push origin main
```

### Important Points

- A merge commit joins two branch histories.
- It usually has two parent commits.
- It preserves the history of both branches.
- It can be created when both branches have new commits.



### Interview Questions

**Q1. What is a merge commit?**

Ans: A merge commit joins the histories of two branches.


**Q2. Which command is used to merge branches?**

Ans: `git merge branch-name`


**Q3. How many parents does a normal merge commit have?**

Ans: Two parent commits.
