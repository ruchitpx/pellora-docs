# Git Troubleshooting Guide

## 1. Purpose

This document explains how to identify, diagnose, and resolve common Git and GitHub problems encountered during Pellora development.

It covers:

- Git installation and configuration.
- GitHub authentication.
- Repository cloning and remote configuration.
- Branch management.
- Commit and push errors.
- Pull and merge conflicts.
- Accidental changes and deleted files.
- Git history recovery.
- GitHub pull request problems.
- Multi-repository troubleshooting.

The instructions apply to:

- `pellora-back`
- `pellora-front`
- `pellora-app`
- `pellora-docs`

Each repository has its own Git history, branches, commits, and pull requests. Troubleshoot each repository independently.

---

## 2. General Troubleshooting Process

Before running corrective commands, identify the current repository state.

### Step 1: Confirm the Repository

```bash
pwd
git rev-parse --show-toplevel
```

### Step 2: Check Git Status

```bash
git status
```

### Step 3: Check the Current Branch

```bash
git branch --show-current
```

### Step 4: Check Remote Configuration

```bash
git remote -v
```

### Step 5: Inspect Recent Commits

```bash
git log --oneline -10
```

### Step 6: Inspect Differences

```bash
git diff
git diff --cached
```

Do not immediately reset, delete, or force-push. First understand which changes are local, staged, committed, or already pushed.

---

## 3. Git Installation Problems

### Problem: Git Command Not Found

Example:

```text
git: command not found
```

**Possible causes:**
- Git is not installed.
- Git is not available in the system PATH.
- The terminal was opened before Git installation completed.

**Resolution:**

Install Git using the appropriate installer for your operating system.

Verify installation:

```bash
git --version
```

Restart the terminal if Git was installed but is still unavailable.

### Problem: Git Version Is Outdated

Check the installed version:

```bash
git --version
```

Update Git using the appropriate package manager or official installer.

---

## 4. Git Configuration Problems

### Problem: Author Identity Unknown

Example:

```text
Author identity unknown
```

**Cause:** Git does not have a configured username or email address.

**Resolution:**

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Verify:

```bash
git config --global --list
```

For a repository-specific identity:

```bash
git config user.name "Your Name"
git config user.email "your-email@example.com"
```

### Problem: Incorrect Commit Author

Check the latest commit:

```bash
git log -1 --format=fuller
```

If the latest commit has not been shared:

```bash
git commit --amend --reset-author
```

This changes the latest commit metadata and may open the configured editor.

If the commit has already been pushed, coordinate with the team before rewriting history.

---

## 5. GitHub Authentication Problems

### Problem: Permission Denied (Publickey)

Example:

```text
Permission denied (publickey).
fatal: Could not read from remote repository.
```

**Possible causes:**
- SSH key is missing.
- SSH key is not loaded.
- SSH key is not registered with GitHub.
- Incorrect SSH remote URL.
- Insufficient repository permissions.

**Resolution:**

Check whether SSH keys exist:

```bash
ls -la ~/.ssh
```

Check SSH authentication:

```bash
ssh -T git@github.com
```

If necessary, generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Add the public key to your GitHub account using GitHub's SSH key settings.

Start the SSH agent and add the key where required by your operating system:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Retry:

```bash
git fetch origin
```

### Problem: Authentication Failed Using HTTPS

**Possible causes:**
- Invalid or expired credentials.
- Personal access token is incorrect.
- Repository permissions are missing.
- Credential manager contains outdated credentials.

**Resolution:**

1. Verify that your GitHub account has repository access.
2. Use an approved authentication method.
3. If using HTTPS, authenticate using an appropriate personal access token when required.
4. Update stored credentials through your operating system's credential manager.
5. Retry the operation.

Do not put access tokens directly in Git remote URLs or commit them to files.

### Problem: Repository Access Denied

Check:

```bash
git remote -v
```

Confirm:
- Repository owner or organization is correct.
- Repository name is correct.
- Your GitHub account has access.
- Organization access requirements have been completed.

---

## 6. Repository Cloning Problems

### Problem: Repository Not Found

Example:

```text
ERROR: Repository not found.
```

**Possible causes:**
- Incorrect repository URL.
- Repository does not exist.
- Repository is private and access is missing.
- Incorrect GitHub organization or username.

**Resolution:**

Verify the repository URL and permissions.

Clone again:

```bash
git clone git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-back.git
```

### Problem: Destination Path Already Exists

Example:

```text
fatal: destination path 'pellora-back' already exists
```

Check the existing directory:

```bash
cd pellora-back
git status
```

If it is already the correct repository, continue using it.

Do not delete the directory without checking whether it contains local work.

### Problem: Not a Git Repository

Example:

```text
fatal: not a git repository
```

**Cause:** The command was executed outside a Git repository.

**Resolution:**

Navigate into the repository:

```bash
cd pellora-back
```

Verify:

```bash
git status
```

If the directory is intended to be a new repository, initialize it only after confirming that it is not supposed to be cloned from an existing remote:

```bash
git init
```

---

## 7. Remote Configuration Problems

### Problem: Origin Already Exists

Example:

```text
error: remote origin already exists.
```

Check existing remotes:

```bash
git remote -v
```

If the URL is incorrect, update it:

```bash
git remote set-url origin <CORRECT_REPOSITORY_URL>
```

If the remote is missing:

```bash
git remote add origin <REPOSITORY_URL>
```

### Problem: No Configured Push Destination

Example:

```text
fatal: No configured push destination.
```

Add the remote if necessary:

```bash
git remote add origin <REPOSITORY_URL>
```

Set the upstream while pushing:

```bash
git push -u origin <BRANCH_NAME>
```

### Problem: Incorrect Remote URL

Check:

```bash
git remote get-url origin
```

Update:

```bash
git remote set-url origin git@github.com:<GITHUB-ORG-OR-USERNAME>/pellora-back.git
```

Use the appropriate repository URL for the repository you are working in.

---

## 8. Branch Problems

### Problem: Branch Does Not Exist

Example:

```text
error: pathspec 'feature/123-user-registration' did not match any file(s) known to git
```

List available branches:

```bash
git branch -a
```

Create the branch if it does not exist:

```bash
git checkout -b feature/123-user-registration
```

If it exists remotely:

```bash
git fetch origin
git checkout -b feature/123-user-registration origin/feature/123-user-registration
```

### Problem: Cannot Switch Branch Because of Local Changes

Example:

```text
error: Your local changes would be overwritten by checkout
```

**Resolution options:**

Commit the changes:

```bash
git add .
git commit -m "chore: save current development changes"
```

Or stash them:

```bash
git stash push -u -m "Temporary work"
```

Switch branches:

```bash
git checkout main
```

Restore the stash later:

```bash
git stash pop
```

Review any conflicts before continuing.

### Problem: Branch Is Behind Main

Update the feature branch:

```bash
git fetch origin
git checkout feature/123-user-registration
git merge origin/main
```

Resolve conflicts if necessary.

Alternatively, use rebase when permitted by the team's workflow and when rewriting the branch history will not disrupt collaborators:

```bash
git rebase origin/main
```

### Problem: Accidentally Committed to Main

First, inspect the commit:

```bash
git log --oneline -5
```

If the commit has not been pushed and should be moved to a feature branch:

```bash
git branch feature/123-recovered-work
```

Then restore local `main` to its previous commit:

```bash
git reset --hard HEAD~1
```

**Warning:** This reset is appropriate only after verifying that the latest commit is the accidental commit and that the branch has no other changes that need preserving.

Switch to the recovery branch:

```bash
git checkout feature/123-recovered-work
```

If the commit was already pushed to `main`, do not reset or force-push. Contact the repository maintainer and use an approved revert or recovery procedure.

---

## 9. Commit Problems

### Problem: Nothing to Commit

Example:

```text
nothing to commit, working tree clean
```

This means Git does not detect any new changes.

Check:

```bash
git status
```

If you expected changes:
- Confirm that files were saved.
- Confirm that you are in the correct repository.
- Check whether the files are ignored.
- Check whether the files are already committed.

### Problem: Changes Are Not Being Tracked

Check whether a file is ignored:

```bash
git check-ignore -v path/to/file
```

Check tracked and untracked files:

```bash
git status --short
```

If a file is ignored intentionally, do not force-add it.

If a file should be tracked and is incorrectly ignored, review the relevant `.gitignore` rule before changing it.

### Problem: Accidentally Committed Sensitive Information

Treat exposed credentials as compromised.

Immediate actions:

1. Revoke or rotate the exposed credential.
2. Notify the appropriate project maintainer.
3. Identify affected repositories and commits.
4. Remove the sensitive information from the working files.
5. Follow the approved Git history-cleanup procedure if required.
6. Review access logs where applicable.

**Important:** Removing a secret from Git history does not invalidate the secret. Rotation or revocation is essential.

---

## 10. Push Problems

### Problem: Non-Fast-Forward Push Rejected

Example:

```text
! [rejected] feature/example -> feature/example (non-fast-forward)
```

**Cause:** The remote branch contains commits that are not in your local branch.

**Resolution:**

Fetch remote changes:

```bash
git fetch origin
```

Inspect differences:

```bash
git log --oneline HEAD..origin/feature/example
```

Merge the remote branch:

```bash
git merge origin/feature/example
```

Resolve conflicts if necessary.

Push again:

```bash
git push
```

If your team permits rebase and the branch is not being used by other developers, rebasing may be an alternative.

### Problem: Push Rejected by Branch Protection

Example:

```text
remote: error: GH006: Protected branch update failed
```

**Cause:** The branch is protected by repository rules.

**Resolution:**

- Do not attempt to bypass protection.
- Create a feature branch.
- Push the feature branch.
- Open a pull request targeting `main`.
- Complete required checks and approvals.

### Problem: Push Rejected by Secret Scanning

**Cause:** GitHub detected a possible secret in the commit.

**Resolution:**

1. Identify the detected secret.
2. Revoke or rotate it.
3. Remove it from the code and configuration.
4. Check whether it exists in earlier commits.
5. Follow the repository's history-cleanup procedure if required.
6. Push the corrected branch.

Never bypass secret scanning simply to make a push succeed.

---

## 11. Pull Problems

### Problem: Pull Cannot Proceed Because of Local Changes

Example:

```text
error: Your local changes would be overwritten by merge
```

Check:

```bash
git status
```

Commit or stash your changes before pulling.

```bash
git stash push -u -m "Temporary local changes"
git pull origin main
git stash pop
```

Resolve conflicts if they occur.

### Problem: Pull Creates Unexpected Merge Commits

Check the configured pull behavior:

```bash
git config --get pull.rebase
```

Pellora's default configuration uses merge-based pulls:

```bash
git config --global pull.rebase false
```

Do not change repository history strategy without considering the team's workflow.

### Problem: Local Main and Remote Main Have Diverged

Inspect the differences:

```bash
git fetch origin
git log --oneline --graph --decorate main origin/main
```

If the local `main` has no unique commits and the working tree is clean:

```bash
git checkout main
git reset --hard origin/main
```

**Warning:** This discards local commits on `main` that are not present remotely. Verify the commit history and preserve any required work before using it.

If both branches contain unique commits, coordinate with the maintainer and integrate them using the agreed merge or recovery strategy.

---

## 12. Merge Conflict Problems

### Problem: Merge Conflict Occurs

Check:

```bash
git status
```

Git identifies the conflicting files.

Open each file and locate conflict markers:

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> origin/main
```

Edit the file and resolve the conflict.

Stage the resolved file:

```bash
git add path/to/file
```

Complete the merge:

```bash
git commit
```

### Problem: Too Many Conflicts

Recommended approach:

1. Stop and inspect the affected files.
2. Identify the source branches.
3. Determine which changes are expected.
4. Resolve related files together.
5. Run the relevant tests.
6. Ask another developer to review complex conflicts.

Do not blindly choose one side for all files.

### Problem: Need to Cancel a Merge

```bash
git merge --abort
```

This returns the repository to the state before the merge, where possible.

### Problem: Rebase Conflict

Check:

```bash
git status
```

Resolve each conflict and stage the corrected files:

```bash
git add path/to/file
```

Continue:

```bash
git rebase --continue
```

To cancel the rebase:

```bash
git rebase --abort
```

Avoid rebasing shared branches unless the team explicitly coordinates the operation.

---

## 13. Accidental File Deletion or Modification

### Problem: Deleted a File Accidentally

If the deletion is unstaged:

```bash
git restore path/to/file
```

If the deletion is staged:

```bash
git restore --staged path/to/file
git restore path/to/file
```

### Problem: Modified a File and Want to Discard Changes

```bash
git restore path/to/file
```

This permanently discards unstaged changes in that file.

### Problem: Need to Recover a File from an Earlier Commit

Find the commit:

```bash
git log --oneline -- path/to/file
```

Restore the file from a specific commit:

```bash
git restore --source=<COMMIT_HASH> -- path/to/file
```

Review and commit the restored file if appropriate.

---

## 14. Recovering Lost Commits

### Problem: Commit Disappeared After Reset

Git's reflog can help locate recent HEAD movements.

Inspect:

```bash
git reflog
```

Find the required commit hash.

Create a recovery branch:

```bash
git branch recovery/restore-work <COMMIT_HASH>
```

Inspect the recovered branch:

```bash
git checkout recovery/restore-work
git log --oneline -10
```

If the work is correct, integrate it into the appropriate feature branch through a reviewed process.

### Problem: Accidentally Deleted a Local Branch

Inspect the reflog:

```bash
git reflog
```

Locate the last commit belonging to the deleted branch.

Recover it:

```bash
git checkout -b recovery/deleted-branch <COMMIT_HASH>
```

### Problem: Accidentally Deleted a Remote Branch

Check whether another developer still has the branch locally.

If the commits are recoverable, coordinate with the maintainer to restore the branch from the appropriate commit.

Do not recreate the branch using an arbitrary commit without checking its original history.

---

## 15. GitHub Pull Request Problems

### Problem: Pull Request Cannot Be Merged

Check:
- Required approvals.
- CI/CD checks.
- Merge conflicts.
- Branch protection rules.
- Required conversations.
- Required status checks.

Resolve the blocking condition before merging.

### Problem: Pull Request Targets the Wrong Branch

Edit the pull request's base branch on GitHub.

Verify that the intended base branch is `main`.

If the branch contains commits from another unrelated feature branch, review the commit history before changing the base.

### Problem: Pull Request Contains Unrelated Commits

Inspect:

```bash
git log --oneline main..HEAD
```

If unrelated commits are present, coordinate with the maintainer to clean up the feature branch.

Do not rewrite a shared branch without informing collaborators.

### Problem: CI Checks Fail

Review the failed GitHub Actions workflow.

Identify:
- The failing job.
- The failing step.
- Error messages.
- Test failures.
- Environment or dependency issues.

Fix the underlying problem locally, run the relevant checks, commit the correction, and push again.

Do not disable required checks just to merge a pull request.

---

## 16. Multi-Repository Troubleshooting

Pellora contains four separate repositories.

A feature may involve more than one repository, but each repository must be handled independently.

### Problem: One Repository Is Updated but Another Is Not

Check all repositories:

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "================================"
    echo "$repo"
    git -C "$repo" status --short --branch
    git -C "$repo" log -1 --oneline
done
```

Identify which repositories contain uncommitted or unpushed work.

Complete the required operations separately.

### Problem: Frontend Depends on an Unreleased Backend API

Check:
- API contract.
- Endpoint path.
- HTTP method.
- Request schema.
- Response schema.
- Authentication requirements.
- Error response format.

Coordinate the backend and frontend pull requests.

Do not assume that merging one repository automatically updates another.

### Problem: Documentation Does Not Match Implementation

Check the latest merged implementation and API contracts.

Update the relevant documentation in `pellora-docs`.

Use a separate documentation branch and pull request.

### Problem: Inconsistent Release Versions

Check the latest release tags in all repositories:

```bash
for repo in pellora-back pellora-front pellora-app pellora-docs
do
    echo "================================"
    echo "$repo"
    git -C "$repo" tag --sort=-version:refname | head -5
done
```

Remember that repository versions are independent unless a coordinated product release explicitly defines a shared release version.

---

## 17. Repository-Specific Troubleshooting

Git problems are generally shared across repositories, but development tools introduce additional issues.

### 17.1 Backend: `pellora-back`

Common development problems:

- Accidentally committed environment files.
- Database configuration contains credentials.
- Migration files conflict.
- Dependency lock or requirements files are inconsistent.
- Backend tests fail after merging.

Useful commands:

```bash
git status
git diff
git diff --cached
git log --oneline -- migrations/
```

Before merging backend changes:
- Review database migrations.
- Verify environment configuration.
- Run relevant tests.
- Confirm that no secrets are tracked.

### 17.2 Frontend: `pellora-front`

Common development problems:

- Incorrect environment configuration.
- Dependency lockfile conflicts.
- Build failures.
- Generated files committed accidentally.
- API contract mismatch.

Useful commands:

```bash
git status
git diff
git diff -- package.json
git diff -- package-lock.json
```

Before merging:
- Verify dependency changes.
- Run the production build.
- Check API integration.
- Ensure no private credentials are included in frontend configuration.

Remember that frontend environment values bundled into browser code are publicly accessible.

### 17.3 Mobile: `pellora-app`

Common development problems:

- Dependency lockfile conflicts.
- Platform-specific configuration changes.
- Generated build files committed accidentally.
- API integration mismatches.
- Signing credentials or configuration exposed.

Useful commands:

```bash
git status
git diff
git diff -- pubspec.yaml
git diff -- pubspec.lock
```

Before merging:
- Verify dependency changes.
- Run Flutter analysis and tests.
- Check platform-specific configuration.
- Ensure signing credentials and secrets are not committed.

### 17.4 Documentation: `pellora-docs`

Common development problems:

- Broken Markdown formatting.
- Incorrect relative links.
- Duplicate documentation.
- Documentation inconsistent with implementation.
- Accidental inclusion of private information.

Useful checks:

```bash
git status
git diff
git diff --check
```

Before merging:
- Review Markdown formatting.
- Verify internal links.
- Check filenames and headings.
- Confirm technical accuracy.

---

## 18. Preventing Common Git Problems

Follow these practices:

1. Always check `git status` before making changes.
2. Keep `main` stable.
3. Use separate feature branches.
4. Pull the latest `main` before beginning work.
5. Commit small, logical changes.
6. Use meaningful commit messages.
7. Push branches regularly.
8. Review diffs before committing.
9. Avoid force-pushing shared branches.
10. Never commit credentials or private keys.
11. Review merge conflicts carefully.
12. Run tests before opening pull requests.
13. Keep repositories independent.
14. Coordinate cross-repository changes.
15. Review release tags before publishing.

---

## 19. When to Ask for Help

Contact the repository maintainer or project lead when:

- Access to a private repository is unavailable.
- A protected branch needs an administrative change.
- Shared Git history needs rewriting.
- A release tag needs correction.
- A secret has been exposed.
- Important commits or branches have been lost.
- A merge conflict affects critical functionality.
- A production hotfix requires coordination.
- Multiple repositories have inconsistent release states.

When reporting a problem, provide:

- Repository name.
- Current branch.
- Command executed.
- Complete error message.
- `git status` output.
- Relevant commit hash, if applicable.
- Steps already attempted.

Never include passwords, access tokens, private keys, or other credentials in troubleshooting reports.

---

## 20. Final Guidelines

The safest troubleshooting approach is to inspect first and modify second.

Before running a potentially destructive command:

1. Check the current repository.
2. Check the current branch.
3. Review uncommitted changes.
4. Inspect recent commits.
5. Preserve important work.
6. Confirm the intended outcome.
7. Run the corrective command.
8. Verify the repository state afterward.

When uncertain, stop and ask for a review rather than risking project history or source code.

This guide should be used alongside the other documents in the Pellora Git documentation.