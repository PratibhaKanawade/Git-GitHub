
# Diff, Stash and Tags


## 1. Git Diff

**Definition:** `git diff` is used to show the differences between changes in files.

**In simple words:** It tells us what changes we have made in a file compared to the previous version.

### Command

```bash
git diff
```

### Example

Original file:

```text
Hello Git
```

Modified file:

```text
Hello GitHub
```

**Output:**

```diff
- Hello Git
+ Hello GitHub
```

### Meaning

- `-` means the old line was removed.
- `+` means the new line was added.

### Important Git Diff Commands

| Command | Use |
|---|---|
| `git diff` | Shows unstaged changes. |
| `git diff --staged` | Shows staged changes. |
| `git diff filename` | Shows changes in a particular file. |

### How to Read Diff Output

- `a/` – Original version of the file.
- `b/` – Updated version of the file.
- `---` – Marks the beginning of the original file.
- `+++` – Marks the beginning of the updated file.
- `@@` – Shows the line numbers and position of changes.

**Important:** File A and File B are the same file but different versions.

Git shows the changes between these two versions along with the line numbers where changes occurred.

### Comparing Two Branches

**Command:**

```bash
git diff branch-name-one branch-name-two
```

This command compares the differences between two branches.

**Example:**

```bash
git diff main feature
```

Another way:

```bash
git diff main..feature
```

### Comparing Two Commits

**Command:**

```bash
git diff commit-hash-one commit-hash-two
```

This command compares the differences between two commits.

**Example:**

```bash
git diff abc123 def456
```

### Interview Question

**Q. What is the use of git diff?**

Ans: It is used to see the differences between file changes, branches and commits.

---

## 2. Git Stash

**Definition:** `git stash` is used to temporarily save changes without committing them.

**In simple words:** It keeps our unfinished work safely so that we can work on something else and return to it later.

### Why Do We Use Git Stash?

Suppose you are working on a feature, but suddenly you need to switch to another branch.

Instead of committing your unfinished work, you can use `git stash` to save it temporarily.

### Command

```bash
git stash
```

This command saves your tracked changes temporarily and cleans your working directory.

### Naming the Stash

You can give a name to your stash using:

```bash
git stash push -m "work in progress"
```

This helps you identify your saved changes later.

### View the Stash List

**Command:**

```bash
git stash list
```

This command displays all saved stashes.

**Example Output:**

```text
stash@{0}: On main: work in progress
stash@{1}: On feature: update login page
```

### Apply the Most Recent Stash

**Command:**

```bash
git stash apply
```

This command restores the most recent stash but keeps it in the stash list.

### Apply a Specific Stash

**Command:**

```bash
git stash apply stash@{0}
```

This command applies a particular stash.

### Apply and Remove a Stash

**Command:**

```bash
git stash pop
```

This command applies the most recent stash and removes it from the stash list if it is successfully applied.

### Drop a Stash

**Command:**

```bash
git stash drop
```

This command deletes the most recent stash.

To delete a specific stash:

```bash
git stash drop stash@{0}
```

### Clear All Stashes

**Command:**

```bash
git stash clear
```

This command deletes all saved stashes.

**Important:** This action permanently removes all stash entries.

### Apply Stash on Another Branch

First, switch to the required branch:

```bash
git switch branch-name
```

Then apply the saved stash:

```bash
git stash apply stash@{0}
```

### Important Git Stash Commands

| Command | Use |
|---|---|
| `git stash` | Temporarily saves tracked changes. |
| `git stash push -m "message"` | Saves changes with a name. |
| `git stash list` | Displays all saved stashes. |
| `git stash apply` | Applies the latest stash but keeps it. |
| `git stash pop` | Applies and removes the latest stash. |
| `git stash drop` | Deletes a stash. |
| `git stash clear` | Deletes all stashes. |
| `git stash -u` | Saves tracked and untracked changes. |

### Difference Between Apply and Pop

| git stash apply | git stash pop |
|---|---|
| Restores saved changes. | Restores saved changes. |
| Keeps the stash in the list. | Removes the stash after successful application. |

### Interview Questions

**Q1. What is Git Stash?**

Ans: Git Stash temporarily saves unfinished changes without committing them.

**Q2. What is the difference between `git stash apply` and `git stash pop`?**

Ans: Apply restores changes but keeps the stash. Pop restores changes and removes the stash after successful application.

**Q3. Which command displays all saved stashes?**

Ans: `git stash list`

---

## 3. Git Tags

**Definition:** Git Tags are used to mark a specific point in the repository's history.

**In simple words:** Tags help us remember a particular version of our project.

**Example:** When a project reaches version 1.0, we can create a tag named `v1.0`.

### Creating a Tag

**Command:**

```bash
git tag tag-name
```

**Example:**

```bash
git tag v1.0
```

This command creates a tag named `v1.0` on the current commit.

### Creating an Annotated Tag

**Command:**

```bash
git tag -a v1.0 -m "Release 1.0"
```

This command creates an annotated tag with a name and message.

### List All Tags

**Command:**

```bash
git tag
```

This command displays all tags in the repository.

### Tagging a Specific Commit

**Command:**

```bash
git tag tag-name commit-hash
```

**Example:**

```bash
git tag v1.0 abc123
```

This command creates a tag on a specific commit.

### Push Tags to Remote Repository

To push a specific tag:

```bash
git push origin v1.0
```

To push all tags:

```bash
git push origin --tags
```

### Delete a Tag

To delete a local tag:

```bash
git tag -d v1.0
```

This command deletes the tag from your local repository.

### Delete a Tag from Remote Repository

**Command:**

```bash
git push origin --delete v1.0
```

This command deletes the tag from the remote repository.

### Important Git Tag Commands

| Command | Use |
|---|---|
| `git tag` | Lists all tags. |
| `git tag v1.0` | Creates a tag. |
| `git tag -a v1.0 -m "Release 1.0"` | Creates an annotated tag. |
| `git tag v1.0 commit-hash` | Tags a specific commit. |
| `git push origin v1.0` | Pushes a specific tag. |
| `git push origin --tags` | Pushes all tags. |
| `git tag -d v1.0` | Deletes a local tag. |
| `git push origin --delete v1.0` | Deletes a remote tag. |

### Interview Questions

**Q1. What are Git Tags?**

Ans: Git Tags are used to mark a specific point in the repository's history.

**Q2. Why do we use Git Tags?**

Ans: We use tags to identify specific versions or releases of a project.

**Q3. What is an annotated tag?**

Ans: An annotated tag stores extra information such as the tagger's name, date and message.

