
# Git Clone, Fork and Pull


## 1. What is Git Clone?

**Definition:** `git clone` is used to copy a remote repository from GitHub to our local computer.

**In simple words:** It downloads a copy of a repository to our computer.

### Command:

```bash
git clone repository-url
```

### Example:

```bash
git clone https://github.com/username/project.git
```


## 2. What is Fork in GitHub?

**Definition:** Forking means creating your own copy of someone else's repository on your GitHub account.

**In simple words:** It allows us to make changes to our own copy without directly changing the original repository.

### Steps to Fork:

1. Open someone's repository on GitHub.
2. Click the Fork button.
3. Select your GitHub account.
4. GitHub creates a copy in your account.

**Note:** Fork is a GitHub feature, not a normal Git terminal command.



## 3. What is Git Pull?

**Definition:** `git pull` is used to download the latest changes from a remote repository and integrate them into the current local branch.

**In simple words:** It updates our local repository with the latest changes from GitHub.

### Command:

```bash
git pull origin main
```


## 4. Difference Between Clone, Fork and Pull

| Clone | Fork | Pull |
|---|---|---|
| Copies a repository to your computer. | Creates your own copy on GitHub. | Updates your local repository. |
| Used on your computer. | Used on GitHub. | Used in the terminal. |
| `git clone` | Fork button | `git pull` |


## 5. Important Commands

```bash
# Clone a repository
git clone repository-url

# Check remote repository
git remote -v

# Pull latest changes
git pull origin main
```

## 6. Interview Questions

**Q1. What is git clone?**

Ans: It copies a remote repository to a local computer.


**Q2. What is forking?**

Ans: It creates a personal copy of someone else's repository on GitHub.


**Q3. What is git pull?**

Ans: It downloads and integrates the latest remote changes into the current local branch.


**Q4. Difference between git clone and git pull?**

Ans: Clone copies a repository for the first time, whereas pull updates an existing local repository.


**Q5. Is forking a Git command?**

Ans: No. Forking is a GitHub feature.
