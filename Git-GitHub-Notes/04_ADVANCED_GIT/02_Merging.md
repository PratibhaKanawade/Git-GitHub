
# Git Merging


## 1. What is Merging in Git?

**Definition:** Merging in Git means combining changes from one branch into another branch.


## 2. Why Do We Use Merging?

1. To combine changes from different branches.
2. To add completed features to the main branch.
3. To combine work done by different developers.
4. To keep project development organized.


## 3. Git Merge Commands

### Step 1: Switch to Main Branch

```bash
git switch main
```

### Step 2: Merge Feature Branch

```bash
git merge feature
```

Combines changes from the feature branch into the current branch.

### Step 3: Push Changes to GitHub

```bash
git push origin main
```

## 4. Types of Merging

### A. Fast-Forward Merge

A fast-forward merge happens when the target branch has no new commits since the feature branch was created. Git moves the target branch pointer forward.

### B. Three-Way Merge

A three-way merge happens when both branches have new commits. Git combines their changes using a common earlier commit.

## 5. Branching vs Merging

| Branching | Merging |
|---|---|
| Creates a separate workspace. | Combines changes from branches. |
| Allows separate work. | Brings work together. |
| Uses `git branch`. | Uses `git merge`. |


### Git Merging Diagram:


![Git Merging Diagram](Git-Merging.png)


## 6. Interview Questions

**Q1. What is merging in Git?**

Ans: Merging combines changes from one branch into another branch.


**Q2. Which command is used for merging?**

Ans: `git merge branch-name`


**Q3. What is a fast-forward merge?**

Ans: It moves the target branch pointer forward when no new commits exist on the target branch.


**Q4. What is a three-way merge?**

Ans: It combines changes from two branches using their common ancestor commit.
