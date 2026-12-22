
# SSH Key Setup in GitHub


## 1. What is SSH?

SSH stands for **Secure Shell**.

SSH is used to securely connect your local computer to GitHub.

It allows you to authenticate with GitHub using SSH keys.

## 2. Why Do We Need SSH Key Setup?

Before pushing code to GitHub, we need to connect our local machine with our GitHub account.

SSH key authentication helps establish this connection securely.


## 3. Steps to Set Up an SSH Key

### Step 1: Generate a New SSH Key

Open your terminal and run:

```bash
ssh-keygen -t ed25519 -C "your-email@chaicode.com"
```

**Explanation:**

- `ssh-keygen` – Command used to generate an SSH key.
- `-t ed25519` – Specifies the type of SSH key.
- `-C` – Adds an email address as a label for the key.

Replace the example email with your GitHub email address.

### Step 2: Save the Key

After running the command, you will see a prompt:

```text
Enter a file in which to save the key
(/Users/YOU/.ssh/id_ALGORITHM):
```

Press **Enter** to save the key at the default location.

Next, you will be asked to enter a passphrase.

- You can enter a passphrase for additional protection.
- Or press Enter to leave it blank.

### Step 3: Add Key to SSH Agent

After saving the key, add it to your SSH Agent.

SSH Agent helps manage your SSH keys.

For detailed instructions, refer to the official GitHub documentation:

https://docs.github.com/en/authentication/connecting-to-github-with-ssh

### Step 4: Add Key to GitHub

Use the GitHub website to add your SSH key to your account.

Follow the instructions on GitHub to add the generated key.

Once the key is added, you can use SSH authentication to connect your local machine with GitHub.

## 4. Important Points to Remember

- SSH stands for Secure Shell.
- `ssh-keygen` is used to generate an SSH key.
- `ed25519` specifies the SSH key type.
- An email address can be added as a key label.
- A passphrase can be used to protect the SSH key.
- The generated key needs to be added to the SSH Agent.
- The SSH key must be added to your GitHub account.

## 5. Interview Questions and Answers

**Q1. What is SSH?**

SSH stands for Secure Shell. It provides a secure way to connect to remote systems.


**Q2. Which command is used to generate an SSH key?**

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```


**Q3. What is Ed25519?**

Ed25519 is a type of public-key cryptographic algorithm used for SSH authentication.


**Q4. What is a passphrase?**

A passphrase is an additional password used to protect an SSH private key.


**Q5. Why do we add an SSH key to GitHub?**

To authenticate our local computer with GitHub using SSH.
