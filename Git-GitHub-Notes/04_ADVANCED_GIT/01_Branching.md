
# Git Branching


## 1. What is a Branch in Git?

**Definition:** A branch in Git is a separate line of development/separate workspace that allows us to work on new features or changes without affecting the main branch.


## 2. Why Do We Use Branches?

1. To develop new features separately.
2. To fix bugs without disturbing the main code.
3. To work with multiple developers.
4. To test changes safely.
5. To keep the main branch stable.


## 3. Important Git Branch Commands

- A. Check Current Branch 

```bash
git branch 
```

Displays all local branches. The `*` indicates the current branch.


- B. lists all branches 

```bash
git branch -a
```
both your local branches and the remote-tracking branches


- C. Create a New Branch

```bash
git branch branch-name
```

Example:

```bash
git branch feature
```

- D. Switch to Another Branch

1. git switch is the modern command specifically for switching branches.
2. git checkout is the older command that can switch branches and restore files.


```bash
git switch branch-name
```
OR

```bash
git checkout branch-name
```

- E. Create and Switch to a New Branch

```bash
git switch -c branch-name
```
OR

```bash
git checkout -b branch-name
``` 

- F. Rename a Branch

```bash
git branch -m new-name
```

- G. Delete a Branch

```bash
git branch -d branch-name
```


### 4. Example:

Suppose we want to develop a feature branch separately.

```bash
git branch feature
git switch feature
```
Now we can work on the feature branch independently.


### Git Branching Diagram

![Git Branching Diagram](Git-Branching.png)


## 5. Interview Questions

**Q1. What is a branch in Git?**

Ans: A branch is a separate line of development/separate workspace used to work on changes independently.


**Q2. Why do we use branches?**

Ans: To develop features, fix bugs, and test changes without directly affecting the main branch.


**Q3. Difference between git branch and git switch?**

Ans: `git branch` is used to create or list branches, while `git switch` is used to switch between branches.


**Q4. What does git switch -c do?**

Ans: It creates a new branch and switches to it.
