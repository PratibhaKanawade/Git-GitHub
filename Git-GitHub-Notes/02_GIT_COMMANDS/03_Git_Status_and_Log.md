
# Git Status and Git Log


## 1. Git Status

**Definition:** `git status` checks the current status of files in a Git repository.

**Command:**
```bash
git status
```

It shows:
- Modified files
- Staged files
- Untracked files
- Changes waiting to be committed

## 2. Git Log

**Definition:** `git log` displays the commit history of a Git repository.

**Command:**
```bash
git log
```

It displays:
- Commit ID
- Author name
- Date and time
- Commit message

### Short Commit History

```bash
git log --oneline
```

It displays each commit in a single line.

## Difference Between Git Status and Git Log

| Command | Purpose |
|---|---|
| `git status` | Checks current file status |
| `git log` | Shows commit history |
| `git log --oneline` | Shows short commit history |

## Interview Questions

**Q1. What is the use of `git status`?**

Ans: It checks the current status of files in the repository.


**Q2. What is the use of `git log`?**

Ans: It displays the commit history.


**Q3. What is `git log --oneline`?**

Ans: It displays commit history in a short, one-line format.
