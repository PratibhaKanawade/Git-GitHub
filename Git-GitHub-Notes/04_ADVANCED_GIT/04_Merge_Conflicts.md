
# Git Merge Conflicts


## 1. What is a Merge Conflict?

**Definition:** A merge conflict happens when Git cannot automatically combine changes from two branches.

**In simple words:** When two developers make different changes to the same line in a file, Git may not know which change to keep. This is called a merge conflict.

## 2. Why Do Merge Conflicts Occur?

1. Two developers modify the same line of a file.
2. One developer deletes a line while another modifies it.
3. Different branches make conflicting changes to the same part of a file.

## 3. How Does a Merge Conflict Look?

```text
<<<<<<< HEAD
Welcome to Git
=======
Welcome to GitHub
>>>>>>> feature
```

### Meaning of Conflict Markers

| Symbol | Meaning |
|---|---|
| `<<<<<<< HEAD` | Starting point of current branch changes. |
| `=======` | Separates the two versions. |
| `>>>>>>> feature` | Ending point of incoming branch changes. |

## 4. How to Resolve a Merge Conflict?

#### Step 1: Check the Conflict

```bash
git status
```

#### Step 2: Open the Conflicted File

Open the file in VS Code.

#### Step 3: Choose the Correct Changes

Choose one of these options:

- Accept Current Change
- Accept Incoming Change
- Accept Both Changes

You can also edit the file manually.

**Important:** Remove all conflict markers after resolving the conflict.

#### Step 4: Add the Resolved File

```bash
git add filename
```

#### Step 5: Complete the Merge

```bash
git commit -m "Resolve merge conflict"
```

## 5. Important Commands

```bash
# Check conflict status
git status

# Add resolved file
git add filename

# Complete merge
git commit -m "Resolve merge conflict"

# Cancel an unfinished merge
git merge --abort
```

## 6. Interview Questions

**Q1. What is a merge conflict?**

Ans: A merge conflict happens when Git cannot automatically combine changes from two branches.


**Q2. Why do merge conflicts occur?**

Ans: They occur when different branches make conflicting changes to the same part of a file.


**Q3. How can we resolve a merge conflict?**

Ans: Open the conflicted file, choose the correct changes, remove conflict markers, stage the file and complete the merge.


**Q4. What is the use of git merge --abort?**

Ans: It cancels an unfinished merge and returns the working tree to its state before the merge started.
