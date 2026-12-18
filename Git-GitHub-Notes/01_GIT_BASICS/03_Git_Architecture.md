
# Git Architecture


## 1. What is Git Architecture?

Git Architecture describes how Git manages files and tracks changes in a project.

Git mainly works with four important areas:

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository


## 2. Working Directory

**Definition:**

Working Directory is the folder where we create, edit, delete and modify project files.

Example:

Creating or modifying a file in VS Code is an operation performed in the Working Directory.


## 3. Staging Area

**Definition:**

Staging Area is an intermediate area where we select changes that we want to include in our next commit.

Command:

```bash
git add .
```

We can also add individual files:

```bash
git add README.md
```


## 4. Local Repository

**Definition:**

Local Repository stores committed changes and their history on our computer.

Command:

```bash
git commit -m "Add Git basics notes"
```

The `.git` hidden folder stores Git's internal data, including commit history and configuration.


## 5. Remote Repository

**Definition:**

Remote Repository is a version of our repository hosted on a remote server such as GitHub.

Command:

```bash
git push origin main
```

It allows us to store our project online and collaborate with other developers.


## 6. Git Workflow

The basic Git workflow is:
```bash
Working Directory
        |
        | git add
        v
Staging Area
        |
        | git commit
        v
Local Repository
        |
        | git push
        v
Remote Repository (GitHub)
```

## 7. Important Git Commands

| Command | Purpose |
|---|---|
| git status | Check file status |
| git add . | Add all changes to staging |
| git commit -m "message" | Save staged changes |
| git push origin main | Upload commits to GitHub |
| git pull origin main | Fetch and integrate remote changes |


## 8. Important Interview Questions

**Q1. What is Working Directory?**

It is the folder where we create and modify project files.


**Q2. What is Staging Area?**

It is an intermediate area where changes are prepared before committing.


**Q3. What is Local Repository?**

It stores committed changes and project history on the local computer.


**Q4. What is Remote Repository?**

It is a repository hosted on a remote server such as GitHub.


**Q5. What is the use of git add?**

It moves selected changes from the Working Directory to the Staging Area.


**Q6. What is the use of git commit?**

It saves the staged changes as a commit in the Local Repository.
