
# Git Installation and Configuration


## 1. Git Installation

Git is a free and open-source software. We need to install Git before using Git commands on our computer.

Official Website: https://git-scm.com/install/windows

### Steps to Install Git

1. Visit the official Git website.
2. Download Git for Windows.
3. Run the downloaded installer.
4. Follow the installation instructions.
5. Complete the installation.


## 2. Verify Git Installation

To check whether Git is installed successfully, use:

```bash
git --version
```

Example Output:

```text
git version 2.53.0.windows.1
```

The version may be different depending on the installed version.


## 3. Git Configuration

After installing Git, we need to configure our username and email address.

Git uses this information to identify the author of each commit.

### A. Configure Username

Syntax:

```bash
git config --global user.name "Your Name"
```

Example:

```bash
git config --global user.name "Pratibha Kanawade"
```

### B. Configure Email

Syntax:

```bash
git config --global user.email "your-email@example.com"
```

GitHub account email or GitHub noreply email can be used.


#### What is GitHub Noreply Email?

A GitHub noreply email is a special email address provided by GitHub.
It allows developers to make commits without exposing their personal email address publicly.

It is useful for protecting email privacy while working on public repositories.


## 4. What is --global?

The --global option applies the configuration to all Git repositories belonging to the current user account.

Example:

```bash
git config --global user.name "Your Name"
```

## 5. Check Git Configuration

Check username:

```bash
git config user.name
```

Check email:

```bash
git config user.email
```

Display all configurations:

```bash
git config --list
```

Example OUTPUT:
```bash
user.name=Pratibha Kanawade
user.email=your-email@example.com
```


## 6. Types of Git Configuration

Git has three configuration levels:

| Level | Description |
|---|---|
| System | Applies to all users on the computer. |
| Global | Applies to all repositories of the current user. |
| Local | Applies only to the current repository. |

Commands:

```bash
git config --system
git config --global
git config --local
```

These commands specify configuration scopes.


## 7. Important Interview Questions

**Q1. How do you check the Git version?**

```bash
git --version
```


**Q2. How do you configure your Git username?**

```bash
git config --global user.name "Your Name"
```


**Q3. How do you configure your email?**

```bash
git config --global user.email "your-email@example.com"
```


**Q4. What is the use of --global?**

It applies Git configuration to all repositories belonging to the current user account.


**Q5. What are the three levels of Git configuration?**

System, Global and Local.
