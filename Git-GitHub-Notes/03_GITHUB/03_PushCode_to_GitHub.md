
# Push Code to GitHub


## 1. What is Git Push?

**Definition:** `git push` is used to upload committed changes from a local repository to a remote repository (GitHub).


## 2. Steps to Push Code to GitHub

### Step 1: Check Remote Connection

```bash
git remote -v
```

Shows the connected remote repository.

### Step 2: Add Changes

```bash
git add .
```

Adds all changes to the staging area.

### Step 3: Commit Changes

```bash
git commit -m "Add new notes"
```

Saves staged changes in the local repository.

### Step 4: Push Changes

```bash
git push origin main
```

Uploads local commits to the main branch of the remote repository.

## 3. Meaning of origin and main

- `origin`: Name of the remote repository.
- `main`: Name of the branch.


## 4. Git Push vs Git Commit

| Git Commit | Git Push |
|---|---|
| Saves changes locally. | Uploads commits to GitHub. |
| Works without internet. | Requires network access. |
| Uses `git commit`. | Uses `git push`. |


## 5. Interview Questions

**Q1. What is git push?**

Ans: It uploads committed changes to a remote repository.


**Q2. What is origin?**

Ans: It is the default name commonly given to a remote repository.


**Q3. What is main?**

Ans: It is commonly used as the default branch name.


**Q4. Difference between git commit and git push?**

Ans: Commit saves changes locally, whereas push uploads commits to GitHub.
