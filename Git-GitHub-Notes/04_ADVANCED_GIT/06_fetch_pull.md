
# Git Fetch and Git Pull


## 1. What is Git Fetch?

**Definition:** `git fetch` is used to download the latest updates from a remote repository to our local repository.

**In simple words:** It gets the latest changes from GitHub but does not merge them into our current branch.

### Command:

```bash
git fetch origin
```

**Explanation:**

- `git fetch` - Downloads updates from the remote repository.
- `origin` - Name of the remote repository.


## 2. What is Git Pull?

**Definition:** `git pull` is used to download the latest changes from a remote repository and integrate them into the current local branch.

**In simple words:** It updates our local repository with the latest changes from GitHub.

### Command:

```bash
git pull origin main
```

**Explanation:**

- `git pull` - Downloads and integrates remote changes.
- `origin` - Name of the remote repository.
- `main` - Branch from which we want to get updates.

## 3. How Git Fetch Works

1. Someone makes changes and pushes them to GitHub.
2. We run `git fetch origin`.
3. Git downloads the latest updates.
4. Remote-tracking branches are updated.
5. Our current working branch is not automatically changed.

## 4. Difference Between Git Fetch and Git Pull

| Git Fetch | Git Pull |
|---|---|
| Downloads updates from a remote repository. | Downloads and integrates updates. |
| Does not merge changes into the current branch. | Usually merges changes into the current branch. |
| Allows us to inspect changes before integrating. | Integrates changes into the current branch. |
| `git fetch origin` | `git pull origin main` |

## 5. Important Commands

```bash
# Fetch latest changes
git fetch origin

# Check remote repository
git remote -v

# Pull latest changes from main
git pull origin main
```

## 6. Git Fetch vs Git Pull Diagram

![Git Fetch vs Git Pull](Git-Fetch-Pull.png)

## 7. Interview Questions

**Q1. What is Git Fetch?**

Ans: Git Fetch downloads updates from a remote repository without merging them into the current branch.


**Q2. What is Git Pull?**

Ans: Git Pull downloads and integrates the latest remote changes into the current local branch.


**Q3. Difference between Git Fetch and Git Pull?**

Ans: Git Fetch only downloads updates, whereas Git Pull downloads and integrates updates into the current branch.


**Q4. Does Git Fetch automatically merge changes?**


Ans: No. Git Fetch does not automatically merge changes into the current branch.

**Q5. Which command is used to fetch changes from GitHub?**

Ans:

```bash
git fetch origin
```
