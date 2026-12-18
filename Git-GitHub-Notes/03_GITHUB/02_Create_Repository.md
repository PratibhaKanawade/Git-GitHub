
# Create a GitHub Repository


## 1. What is a GitHub Repository?

**Definition:** A GitHub repository is an online storage location where we keep project files, code, documentation, and their version history.

## 2. Steps to Create a Repository

1. Open GitHub.
2. Log in to your account.
3. Click the **+** icon.
4. Select **New repository**.
5. Enter the repository name.
6. Add a description (optional).
7. Select Public or Private.
8. Choose whether to add a README file.
9. Click **Create repository**.


## 3. Public vs Private Repository

| Public Repository | Private Repository |
|---|---|
| Anyone can view it. | Only authorized people can view it. |
| Useful for portfolios. | Useful for private projects. |
| Code is publicly visible. | Code is not publicly visible. |


## 4. Important Repository Settings

### A. README File

A README file explains the project, its purpose, and usage instructions.

### B. .gitignore

A `.gitignore` file tells Git which files or folders should not be tracked.

Example:

```gitignore
*.exe
*.log
```

### C. .gitkeep
A .gitkeep file is used to keep an empty folder in a Git repository.

Example:

```bash
images/
    .gitkeep
```

-  Git does not track empty folders.
- .gitkeep is usually an empty file.
- It helps keep an empty folder in GitHub.


### D. License

A license explains how others are allowed to use, modify, and distribute a project.

## 5. Repository URL

Example:

```text
https://github.com/username/project-name.git
```

This URL is used to connect a local repository with a GitHub repository.


## 6. Interview Questions

**Q1. What is a GitHub repository?**

Ans: It is an online storage location for project files and their version history.


**Q2. What is the difference between public and private repositories?**

Ans: Public repositories are visible to everyone, whereas private repositories are accessible only to authorized users.


**Q3. What is a README file?**

Ans: A README file provides information about a project.


**Q4. What is .gitignore?**

Ans: It specifies files and folders that Git should ignore.
