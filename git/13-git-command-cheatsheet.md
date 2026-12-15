# Git Command Reference

## 1. Purpose

This document provides commonly used Git commands for Pellora development.

It covers:

- Git configuration.
- Repository setup.
- Cloning repositories.
- Branch management.
- Committing changes.
- Pushing and pulling.
- Pull request preparation.
- Merge conflict resolution.
- Stashing changes.
- Tags and releases.
- Undoing mistakes.
- Repository inspection.
- Multi-repository operations.

All commands assume that the developer has Git installed and appropriate access to the Pellora GitHub repositories.

---

## 2. Git Installation Verification

Check whether Git is installed:

```bash
git --version
```

Example output:

```text
git version 2.x.x
```

Check Git configuration:

```bash
git config --list
```

Check a specific configuration value:

```bash
git config --global user.name
git config --global user.email
```

---

## 3. Initial Git Configuration

Configure your Git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Configure the default branch name:

```bash
git config --global init.defaultBranch main
```

Configure the default pull behavior:

```bash
git config --global pull.rebase false
```

Configure colored output:

```bash
git config --global color.ui auto
```

Verify configuration:

```bash
git config --global --list
```

These settings apply globally unless overridden by repository-specific configuration.

---

## 4. Clone Pellora Repositories

Create a local workspace:

```bash
mkdir pellora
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

Clone the documentation:

```bash
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-docs.git
```

Replace `<GITHUB-ORG-OR-USERNAME>` with the actual GitHub organization or username.

### Clone Using HTTPS

Alternatively:

```bash
git clone https://github.com/<GITHUB-ORG-OR-USERNAME>/pellora-back.git
```

Use an approved authentication method when GitHub requires authentication.

---

## 5. Repository Status Commands

Check current repository status:

```bash
git status
```

Show a shorter status:

```bash
git status --short
```

Show the current branch:

```bash
git branch --show-current
```

Show all local branches:

```bash
git branch
```

Show local and remote branches:

```bash
git branch -a
```

Show the latest commits:

```bash
git log --oneline -5
```

Show a graphical commit history:

```bash
git log --oneline --graph --decorate --all
```

---

## 6. Branch Management

Pellora uses `main` as the stable integration branch.

### Switch to Main

```bash
git checkout main
```

### Create a Feature Branch

```bash
git checkout -b feature/123-user-registration
```

### Create a Bug Fix Branch

```bash
git checkout -b fix/145-login-validation
```

### Create a Hotfix Branch

```bash
git checkout -b hotfix/201-authentication-error
```

### Create a Documentation Branch

```bash
git checkout -b docs/160-api-documentation
```

### Switch Between Branches

```bash
git checkout feature/123-user-registration
```

### List Branches

```bash
git branch
```

### Delete a Local Branch

```bash
git branch -d feature/123-user-registration
```

### Force Delete a Local Branch

```bash
git branch -D feature/123-user-registration
```

Use force deletion only when you are certain that unmerged work is no longer needed.

### Rename Current Branch

```bash
git branch -m feature/123-new-name
```

---

## 7. Synchronizing with Main

Before starting development, update your local `main`.

```bash
git checkout main
git pull origin main
```

Create your feature branch:

```bash
git checkout -b feature/123-user-registration
```

If a feature branch already exists and needs updates:

```bash
git checkout feature/123-user-registration
git merge main
```

This merges the latest local `main` into the feature branch.

Alternatively, if your team permits rebasing and the branch has not been shared or other developers are not depending on its history:

```bash
git rebase main
```

Do not casually rebase shared branches because rewriting published history can disrupt collaborators.

---

## 8. Adding and Committing Changes

Check modified files:

```bash
git status
```

Review unstaged changes:

```bash
git diff
```

Stage a specific file:

```bash
git add path/to/file
```

Stage multiple files:

```bash
git add file1 file2
```

Stage all changes:

```bash
git add .
```

Review staged changes:

```bash
git diff --cached
```

Commit changes:

```bash
git commit -m "feat(auth): add user registration endpoint"
```

### Commit Message Convention

Pellora follows:

```text
<type>(<scope>): <short description>
```

Common types:

| Type | Usage |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `style` | Formatting changes |
| `refactor` | Code restructuring |
| `test` | Test changes |
| `chore` | Maintenance |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |
| `build` | Build system changes |

More details are available in `04-commit-message-convention.md`.

---

## 9. Pushing Changes to GitHub

Push a newly created branch:

```bash
git push -u origin feature/123-user-registration
```

Push additional commits:

```bash
git push
```

Push a specific branch:

```bash
git push origin feature/123-user-registration
```

Check remote configuration:

```bash
git remote -v
```

Show configured remote details:

```bash
git remote show origin
```

---

## 10. Pulling Changes from GitHub

Update the current branch:

```bash
git pull
```

Pull from a specific remote branch:

```bash
git pull origin main
```

Fetch remote changes without merging:

```bash
git fetch origin
```

Fetch all remote branches:

```bash
git fetch --all
```

Remove references to deleted remote branches:

```bash
git fetch --prune
```

Show differences between local and remote main:

```bash
git diff main origin/main
```

---

## 11. Comparing Changes

Show unstaged changes:

```bash
git diff
```

Show staged changes:

```bash
git diff --cached
```

Compare two branches:

```bash
git diff main feature/123-user-registration
```

Show changed files between branches:

```bash
git diff --name-only main feature/123-user-registration
```

Show commits not yet present in main:

```bash
git log main..feature/123-user-registration --oneline
```

Show commits present in remote main but not local main:

```bash
git log main..origin/main --oneline
```

---

## 12. Stashing Changes

Stash current changes:

```bash
git stash
```

Stash with a description:

```bash
git stash push -m "WIP user registration"
```

Include untracked files:

```bash
git stash push -u -m "WIP user registration"
```

List stashes:

```bash
git stash list
```

Apply the latest stash:

```bash
git stash apply
```

Apply a specific stash:

```bash
git stash apply stash@{0}
```

Apply and remove the latest stash:

```bash
git stash pop
```

Delete a stash:

```bash
git stash drop stash@{0}
```

Delete all stashes:

```bash
git stash clear
```

Be careful with `git stash clear` because it permanently removes all saved stashes.

---

## 13. Merge Operations

Merge main into the current feature branch:

```bash
git checkout feature/123-user-registration
git merge main
```

Show the merge result in history:

```bash
git log --oneline --graph --decorate -10
```

Abort an in-progress merge:

```bash
git merge --abort
```

Complete a merge after resolving conflicts:

```bash
git add .
git commit
```

For normal Pellora development, pull requests should be used to merge feature branches into `main`.

---

## 14. Resolving Merge Conflicts

Check conflict status:

```bash
git status
```

Open conflicting files and locate conflict markers:

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> main
```

Resolve the conflict manually.

Remove the conflict markers and keep the correct final content.

Stage resolved files:

```bash
git add path/to/file
```

Complete the merge:

```bash
git commit
```

If the merge should be cancelled:

```bash
git merge --abort
```

Always test the affected functionality after resolving conflicts.

---

## 15. Undoing Changes

Git provides different ways to undo changes.

Choose the appropriate command based on whether the change is staged, committed, or already pushed.

### 15.1 Discard Unstaged Changes in a File

```bash
git restore path/to/file
```

This discards local modifications to that file.

### 15.2 Unstage a File

```bash
git restore --staged path/to/file
```

This removes the file from the staging area but keeps its local changes.

### 15.3 Discard All Unstaged Changes

```bash
git restore .
```

This discards unstaged modifications throughout the working directory.

### 15.4 Undo the Latest Commit but Keep Changes Staged

```bash
git reset --soft HEAD~1
```

### 15.5 Undo the Latest Commit but Keep Changes Unstaged

```bash
git reset --mixed HEAD~1
```

### 15.6 Undo the Latest Commit and Discard Changes

```bash
git reset --hard HEAD~1
```

**Warning:** `git reset --hard` permanently discards affected uncommitted changes. Verify the working tree before using it.

### 15.7 Revert an Existing Commit

```bash
git revert <COMMIT_HASH>
```

This creates a new commit that reverses the changes introduced by the selected commit.

Prefer `git revert` for undoing changes that have already been shared through GitHub.

---

## 16. Inspecting Commit History

Show recent commits:

```bash
git log --oneline -10
```

Show full commit details:

```bash
git show <COMMIT_HASH>
```

Show commits by author:

```bash
git log --author="Developer Name"
```

Show commits affecting a file:

```bash
git log -- path/to/file
```

Show the last commit affecting a file:

```bash
git log -1 -- path/to/file
```

Show a specific commit's changed files:

```bash
git show --stat <COMMIT_HASH>
```

---

## 17. Tags and Releases

List tags:

```bash
git tag
```

Create an annotated release tag:

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
```

Push a specific tag:

```bash
git push origin v1.0.0
```

Push all local tags:

```bash
git push origin --tags
```

Show tag information:

```bash
git show v1.0.0
```

Delete a local tag:

```bash
git tag -d v1.0.0
```

Delete a remote tag:

```bash
git push origin --delete v1.0.0
```

Do not delete or move established release tags without an approved reason.

---

## 18. Managing Remote Repositories

Show remotes:

```bash
git remote -v
```

Add a remote:

```bash
git remote add origin <REPOSITORY_URL>
```

Change the remote URL:

```bash
git remote set-url origin <REPOSITORY_URL>
```

Rename a remote:

```bash
git remote rename origin upstream
```

Remove a remote:

```bash
git remote remove upstream
```

Check remote information:

```bash
git remote show origin
```

---

## 19. Finding Information with Git

Search tracked files for text:

```bash
git grep "search-term"
```

Search within a specific branch:

```bash
git grep "search-term" main
```

Find which commit introduced a line:

```bash
git blame path/to/file
```

Search commit messages:

```bash
git log --all --grep="authentication"
```

Find commits that changed a particular file:

```bash
git log --follow -- path/to/file
```

---

## 20. Multi-Repository Commands

Run these commands from the parent `pellora` directory.

### 20.1 Check All Repository Statuses

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "================================"
    echo "Repository: $repo"
    git -C "$repo" status --short --branch
done
```

### 20.2 Check Current Branches

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "$repo: $(git -C "$repo" branch --show-current)"
done
```

### 20.3 Fetch All Repositories

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "Fetching $repo"
    git -C "$repo" fetch --all --prune
done
```

### 20.4 Update Main in All Repositories

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "Updating $repo"

    git -C "$repo" checkout main
    git -C "$repo" pull origin main
done
```

Only use this command when all four repositories have clean working trees and no local work needs to be preserved.

### 20.5 View Latest Commit in Each Repository

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "================================"
    echo "$repo"
    git -C "$repo" log -1 --oneline
done
```

These commands operate on separate Git repositories. Each operation should be checked independently.

---

## 21. Common Daily Workflow

A typical Pellora feature development workflow:

### Step 1: Navigate to the Repository

```bash
cd pellora-back
```

### Step 2: Update Main

```bash
git checkout main
git pull origin main
```

### Step 3: Create Feature Branch

```bash
git checkout -b feature/123-user-registration
```

### Step 4: Implement Changes

Modify the required files.

### Step 5: Review Changes

```bash
git status
git diff
```

### Step 6: Stage Changes

```bash
git add .
git diff --cached
```

### Step 7: Commit

```bash
git commit -m "feat(auth): add user registration endpoint"
```

### Step 8: Push

```bash
git push -u origin feature/123-user-registration
```

### Step 9: Create Pull Request

Open GitHub and create a pull request targeting `main`.

### Step 10: Review and Merge

Complete the required checks and review process before merging.

---

## 22. Common Git Errors and Solutions

### Error: Authentication Failed

Possible causes:
- Invalid credentials.
- Expired personal access token.
- SSH key not configured.
- Insufficient repository permissions.

Check SSH authentication:

```bash
ssh -T git@github.com
```

Verify the configured remote:

```bash
git remote -v
```

### Error: Branch Has No Upstream

Set the upstream branch:

```bash
git push -u origin <BRANCH_NAME>
```

### Error: Local Changes Would Be Overwritten

Check:

```bash
git status
```

Commit or stash the changes before switching branches or pulling.

### Error: Non-Fast-Forward Push Rejected

Fetch remote changes:

```bash
git fetch origin
```

Review the differences:

```bash
git log --oneline HEAD..origin/<BRANCH_NAME>
```

Integrate the remote changes using the agreed merge or rebase approach.

Then push again.

Do not use force push as the default solution.

### Error: Detached HEAD

Check:

```bash
git status
```

Return to an existing branch:

```bash
git checkout main
```

If you created commits while detached, create a branch first if those commits need to be preserved:

```bash
git checkout -b recovery/preserve-work
```

---

## 23. Useful Git Aliases

Optional aliases can reduce repetitive typing.

Configure:

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.last "log -1 HEAD"
git config --global alias.lg "log --oneline --graph --decorate --all"
```

Usage:

```bash
git st
git co main
git br
git ci -m "feat(auth): add login API"
git last
git lg
```

Aliases are personal configuration preferences and do not change repository history or shared project standards.

---

## 24. Commands to Use Carefully

Some Git commands can permanently remove work or rewrite shared history.

| Command | Risk |
|---|---|
| `git reset --hard` | Discards changes |
| `git clean -fd` | Deletes untracked files and directories |
| `git push --force` | Rewrites remote branch history |
| `git branch -D` | Force-deletes a branch |
| `git stash clear` | Deletes all stashes |
| `git filter-repo` | Rewrites repository history |
| `git tag -d` | Deletes a local tag |

### Safer Force Push

If rewriting a branch is explicitly approved and necessary:

```bash
git push --force-with-lease
```

This is safer than `--force` because it checks that the remote branch has not changed unexpectedly.

It still rewrites remote history. Use it only when appropriate.

Never force-push to Pellora's protected `main` branch.

---

## 25. Git Command Quick Reference

| Task | Command |
|---|---|
| Check status | `git status` |
| Check branch | `git branch --show-current` |
| List branches | `git branch` |
| Create branch | `git checkout -b <branch>` |
| Switch branch | `git checkout <branch>` |
| Update main | `git pull origin main` |
| Fetch changes | `git fetch origin` |
| Stage file | `git add <file>` |
| Stage all changes | `git add .` |
| Commit | `git commit -m "message"` |
| Push branch | `git push -u origin <branch>` |
| Pull changes | `git pull` |
| Show differences | `git diff` |
| Show staged changes | `git diff --cached` |
| Stash changes | `git stash` |
| Apply stash | `git stash pop` |
| Show history | `git log --oneline` |
| Show commit details | `git show <hash>` |
| Merge branch | `git merge <branch>` |
| Abort merge | `git merge --abort` |
| Delete branch | `git branch -d <branch>` |
| Create tag | `git tag -a v1.0.0 -m "Release v1.0.0"` |
| Push tag | `git push origin v1.0.0` |
| Revert commit | `git revert <hash>` |
| Show remotes | `git remote -v` |

---

## 26. Final Guidelines

For Pellora development:

1. Always check repository status before starting work.
2. Update `main` before creating a feature branch.
3. Use the documented branch naming convention.
4. Follow Conventional Commits.
5. Review staged changes before committing.
6. Push feature branches to GitHub.
7. Use pull requests to merge changes.
8. Avoid rewriting shared history.
9. Be careful with destructive commands.
10. Operate on each repository independently.
11. Keep release tags consistent with versioning standards.
12. Never commit credentials or sensitive information.

This command reference should be used alongside the other documents in the Pellora Git documentation.