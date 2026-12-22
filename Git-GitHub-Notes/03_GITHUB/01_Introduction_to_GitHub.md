
# Introduction to GitHub


## 1. What is GitHub?

**Definition:** GitHub is a cloud-based platform used to store, manage, and share Git repositories.

Git manages our code and its history, while GitHub allows us to store our code online.


### Some other alternative of Github are:

- Gitlab
- Bitbucket
- Azure Repos
-Gitea

But mainstream popular tool these days is Github.


## 2. Why do we use GitHub?

1. **Code Storage:** Store projects online.
2. **Collaboration:** Work with other developers.
3. **Backup:** Keep a remote copy of projects.
4. **Version Control:** Track project changes.
5. **Portfolio:** Showcase projects to recruiters.
6. **Open Source:** Contribute to other developers' projects.


## 3. Difference Between Git and GitHub

| Git | GitHub |
|---|---|
| Version control system | Cloud-based platform |
| Installed on our computer | Accessed online |
| Tracks code changes | Hosts Git repositories |
| Works offline | Internet is generally needed |


## 4. Important GitHub Features

- **Repository:** Stores project files and their history.
- **README:** Explains the project.
- **Issues:** Tracks bugs and tasks.
- **Pull Requests:** Proposes changes.
- **Fork:** Creates a copy of another repository.
- **GitHub Actions:** Automates workflows.
- **Stars:** Show appreciation for a repository.


## 5. Local Repository vs Remote Repository

| Local Repository | Remote Repository |
|---|---|
| Stored on our computer | Stored online |
| Can work offline | Usually accessed through internet |
| Managed using Git | Synchronized using Git commands |


## 6. Important GitHub Commands

```bash
git remote -v
git push
git pull
git clone repository-url
```

1. Displays connected remote repositories with name and its url

```bash
git remote -v
```

Example output:
```bash
origin  https://github.com/username/Git-GitHub-Notes.git (fetch)
origin  https://github.com/username/Git-GitHub-Notes.git (push)
```

 - -v= -v means verbose. It displays the remote name along with its URL
 - origin= Default name given to the remote repository
 - URL=	 GitHub repository address
 - fetch= Used to get information and changes from remote
 - push=  Used to upload your commits to remote

2. Creates a local copy of a remote repository

```bash
git clone repository-url
```

## 7. Interview Questions

**Q1. What is GitHub?**

Ans: GitHub is a cloud-based platform used to host and manage Git repositories.


**Q2. What is the difference between Git and GitHub?**

Ans: Git is a version control system, whereas GitHub is a platform for hosting Git repositories.


**Q3. What is a repository?**

Ans: A repository stores project files and their version history.


**Q4. What is open source?**

Ans: Open source software makes its source code available under a license that allows others to use, study, modify, or distribute it under specified conditions.
