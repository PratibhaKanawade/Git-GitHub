
# Git Add and Commit


## 1. What is git add?

**Definition:** git add is used to move changes from the Working Directory to the Staging Area.

It tells Git which changes we want to include in our next commit.

### Syntax:

- Add a particular file:

```bash
git add filename
```

- Add all changes:

```bash
git add .
```

- Add multiple files:

```bash
git add file1 file2
```

### Example:

```bash
git add index.html
```

This adds only index.html to the Staging Area.

## 2. What is git commit?

**Definition:** git commit is used to save staged changes in the Local Repository.

A commit is a saved snapshot of the project at a particular point in time.

### Syntax:

```bash
git commit -m "commit message"
```

### Example:

```bash
git commit -m "Add homepage"
```

Here:

- git commit: Saves staged changes.
- -m: Allows us to provide a message.
- "Add homepage": Describes the changes.


## 3. Difference Between git add and git commit

| git add | git commit |
|---|---|
| Adds changes to staging area | Saves staged changes |
| Prepares changes | Records changes |
| Does not create a commit | Creates a commit |
| Used before commit | Used after add |

## 4. Git Add and Commit Workflow
```bash
Working Directory
        |
        | git add .
        v
Staging Area
        |
        | git commit -m "message"
        v
Local Repository
```

## 5. Important Additional Commands

- Check file status:

```bash
git status
```


- Unstage a file:

**Definition:** Unstage means removing a file from the Staging Area without deleting it from the computer or losing its modifications.

**Use:** When we accidentally stage a file but don't want to include it in the next commit.

```bash
git restore --staged filename
```

Example:

```bash
git restore --staged README.md
```


- Modify the previous commit message:

```bash
git commit --amend -m "New commit message"
```

Note: git commit --amend replaces the previous commit.


## 6. Important Interview Questions

**Q1. What is staging in Git?**

Staging is the process of selecting changes that will be included in the next commit.


**Q2. What is a commit?**

A commit is a saved snapshot of staged changes in the Git repository.


**Q3. Can we commit without using git add?**

Normally, we stage changes first using git add. There are special options such as git commit -a for tracked files.


**Q4. What is the purpose of -m in git commit?**

It allows us to provide a commit message directly in the terminal.


**Q5. How can we unstage a file?**

```bash
git restore --staged filename
```
