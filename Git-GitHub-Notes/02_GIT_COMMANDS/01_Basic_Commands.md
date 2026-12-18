
# Basic Git Commands


## 1. What are Git Commands?

Git commands are instructions used to perform different operations in Git, such as creating repositories, tracking changes, checking file status and managing project history.


## 2. Important Basic Git Commands

### A. git --version

**Definition:** Used to check the installed Git version.

```bash
git --version
```

Example Output:

```text
git version 2.53.0.windows.1
```

### B. git config

**Definition:** Used to configure Git username, email and other settings.

Configure username:

```bash
git config --global user.name "Your Name"
```

Configure email:

```bash
git config --global user.email "your-email@example.com"
```

Check username and email:

```bash
git config user.name
git config user.email
```

### C. git init

**Definition:** Used to initialize a new Git repository in the current directory.

```bash
git init
```

It creates a hidden `.git` folder and initializes Git tracking.

### D. git status

**Definition:** Used to check the current state of files in a Git repository.

```bash
git status
```

It shows modified, untracked and staged files.

### E. git add

**Definition:** Used to add changes from the Working Directory to the Staging Area.

Add a particular file:

```bash
git add filename
```

Add all changes:

```bash
git add .
```

### F. git commit

**Definition:** Used to save staged changes in the Local Repository.

```bash
git commit -m "Add basic Git notes"
```

### G. git log

**Definition:** Used to display the commit history of a repository.

```bash
git log
```

Display short commit history:

```bash
git log --oneline
```

### H. git push

**Definition:** Used to upload local commits to a remote repository.

```bash
git push origin main
```

### I. git pull

**Definition:** Used to fetch changes from a remote repository and integrate them into the current branch.

```bash
git pull origin main
```


## 3. Quick Revision Table

| Command | Purpose |
|---|---|
| git --version | Check Git version |
| git config | Configure Git |
| git init | Initialize repository |
| git status | Check file status |
| git add | Stage changes |
| git commit | Save changes |
| git log | View commit history |
| git push | Upload commits |
| git pull | Fetch and integrate changes |


## 4. Interview Questions

**Q1. What is the purpose of git init?**

It initializes a new Git repository in the current directory.


**Q2. What is the difference between git add and git commit?**

git add stages changes, whereas git commit saves staged changes in the local repository.


**Q3. What is the use of git status?**

It displays the current state of files in the repository.


**Q4. How can you check commit history?**

Using the git log command.


**Q5. What is the difference between git push and git pull?**

git push uploads local commits to a remote repository, whereas git pull fetches and integrates remote changes.
