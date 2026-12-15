# First-Time Git and GitHub Setup

## 1. Introduction

This document explains how to configure Git and GitHub for the first time before starting development on Pellora.

Follow these steps on every development machine.

The setup covers:

- Git installation
- Git identity configuration
- GitHub authentication
- SSH key generation and configuration
- Repository cloning
- Local project directory structure
- Initial verification

---

## 2. Prerequisites

Before starting, ensure you have:

- A GitHub account with access to the Pellora repositories.
- Git installed on your machine.
- A terminal or command-line application.
- Access to the private Pellora repositories.

Pellora repositories:

| Repository | Purpose |
|---|---|
| `pellora-back` | Backend API |
| `pellora-front` | Angular web application |
| `pellora-app` | Flutter mobile application |
| `pellora-docs` | Project documentation |

All repositories use `main` as the default branch.

---

## 3. Install Git

### Windows

Download Git from:

https://git-scm.com/downloads/win

Install Git using the recommended default options.

After installation, open Git Bash or PowerShell and verify:

```bash
git --version
```

### macOS

Install Git using Homebrew:

```bash
brew install git
```

Verify:

```bash
git --version
```

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install git -y
```

Verify:

```bash
git --version
```

---

## 4. Configure Git Identity

Configure your Git username and email.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

Use the email address associated with your GitHub account, or your GitHub-provided private noreply email.

Verify:

```bash
git config --global --list
```

Expected configuration:

```text
user.name=Your Name
user.email=your-github-email@example.com
```

These settings determine the author information attached to your commits.

---

## 5. Configure Default Git Settings

Configure the following recommended settings:

```bash
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global core.autocrlf input
```

For Windows users, `core.autocrlf true` is also a common choice. Use one consistent line-ending policy across the team.

Check the configuration:

```bash
git config --global --list
```

---

## 6. Configure GitHub Authentication Using SSH

SSH authentication allows Git to communicate securely with GitHub without repeatedly asking for credentials.

### Step 1: Check Existing SSH Keys

```bash
ls -al ~/.ssh
```

If you already have a suitable SSH key, you may reuse it.

Otherwise, generate a new key.

### Step 2: Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "your-github-email@example.com"
```

When prompted:

- Press Enter to use the default file location.
- Set a passphrase for additional security.

### Step 3: Start the SSH Agent

```bash
eval "$(ssh-agent -s)"
```

Add your private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

### Step 4: Copy the Public Key

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output.

**Important:** Never share or upload your private key (`id_ed25519`). Only the public key (`id_ed25519.pub`) should be added to GitHub.

### Step 5: Add SSH Key to GitHub

1. Open GitHub.
2. Navigate to Settings.
3. Open SSH and GPG keys.
4. Select New SSH key.
5. Enter a recognizable title, such as `Personal Development Laptop`.
6. Paste your public key.
7. Save the key.

GitHub settings:

https://github.com/settings/keys

### Step 6: Test SSH Authentication

```bash
ssh -T git@github.com
```

A successful authentication response should indicate that GitHub has recognized your account.

---

## 7. Create a Local Pellora Workspace

Create a dedicated directory for all Pellora repositories.

Example:

```bash
mkdir pellora
cd pellora
```

Recommended local structure:

```text
pellora/
│
├── pellora-back/
│
├── pellora-front/
│
├── pellora-app/
│
└── pellora-docs/
```

Keep all four repositories inside the same workspace directory.

This structure makes it easier to work across multiple Pellora repositories.

---

## 8. Clone Pellora Repositories

Navigate to your local Pellora workspace:

```bash
cd pellora
```

Clone the backend:

```bash
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-back.git
```

Clone the frontend:

```bash
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-front.git
```

Clone the mobile application:

```bash
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-app.git
```

Clone the documentation repository:

```bash
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-docs.git
```

Replace `<GITHUB-ORG-OR-USERNAME>` with the actual GitHub organization or username that owns the repositories.

If you prefer HTTPS authentication, use the repository's HTTPS clone URL instead.

---

## 9. Verify Repository Setup

Navigate into each repository and check its remote configuration.

Example:

```bash
cd pellora-back
git remote -v
```

Expected output:

```text
origin  git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-back.git (fetch)
origin  git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-back.git (push)
```

Check the current branch:

```bash
git branch
```

Check the repository status:

```bash
git status
```

Repeat these checks for all four repositories.

---

## 10. Update Local Repositories

Before starting development, synchronize each repository with its remote `main` branch.

```bash
git checkout main
git pull origin main
```

Run these commands separately inside each repository.

This ensures that your local code is based on the latest committed version.

---

## 11. Recommended Editor Setup

Use an editor or IDE that supports Git integration.

Recommended tools:

| Tool | Purpose |
|---|---|
| Visual Studio Code | General development and Git integration |
| PyCharm | Python and Django development |
| Android Studio | Flutter and Android development |
| IntelliJ IDEA | General-purpose development |
| GitHub Desktop | Optional graphical Git interface |

The choice of editor is flexible. Git commands and repository conventions remain the same.

---

## 12. Initial Setup Checklist

Before starting development, verify the following:

- [ ] Git is installed.
- [ ] Git username is configured.
- [ ] Git email is configured.
- [ ] Default Git branch is configured as `main`.
- [ ] GitHub account has access to all required repositories.
- [ ] SSH key is generated or an existing key is configured.
- [ ] SSH public key is added to GitHub.
- [ ] GitHub SSH authentication works.
- [ ] Local `pellora` workspace is created.
- [ ] `pellora-back` is cloned.
- [ ] `pellora-front` is cloned.
- [ ] `pellora-app` is cloned.
- [ ] `pellora-docs` is cloned.
- [ ] All repositories are on the `main` branch.
- [ ] All repositories are synchronized with their remote branches.

---

## 13. Important Guidelines

1. Never commit private SSH keys or credentials.
2. Never share personal access tokens or authentication credentials.
3. Always verify the repository before executing Git commands.
4. Keep all Pellora repositories inside the recommended workspace.
5. Do not directly commit development work to `main`.
6. Always create a feature branch before implementing a new feature.
7. Pull the latest changes before starting new development.
8. Keep Git identity consistent across development machines.

---

## 14. Next Documentation

Continue with:

[`03-branching-strategy.md`](03-branching-strategy.md)

This document defines the branching strategy, branch naming conventions, feature branches, bug-fix branches, and rules for merging changes into `main`.