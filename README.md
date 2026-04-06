# Git Self Learning Tasks
A collection of Git exercises completed as part of a self learning training.

## Setup
1. Make sure Git is installed:
```bash
git --version
```
If not, install it:
```bash
sudo apt install git        # Ubuntu/Debian
brew install git            # macOS
```

2. Configure your Git identity:
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

3. For pushing to GitHub, set up a Personal Access Token (PAT):
   - Go to GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)
   - Generate a new token with `repo` scope
   - Use this token as your password when Git prompts for credentials on push/pull

## Tasks

1. Initialize, Commit, and Branch Basics
   - Initialize a new Git repository with `git init`
   - Create files, stage and commit them
   - Create a branch, make changes, and merge back to main
   - Verify commit history with `git log`

2. Using .gitignore and Tracking Files
   - Set up a `.gitignore` file with patterns to exclude files
   - Verify ignored files are not tracked using `git status`

3. Undoing Changes and Reverting Commits
   - Use `git checkout`, `git restore`, `git revert`, and `git reset` to undo changes
   - Understand the difference between each approach

4. Simulating and Resolving Merge Conflicts
   - Create two branches from the same commit and modify the same lines
   - Observe the conflict on merge and resolve it manually
   - Use `git status` and `git diff` to identify conflicting changes

5. Interactive Rebasing for Clean Commit History
   - Create a series of commits and use `git rebase -i` to squash, reword and reorder them
   - Clean up commit messages before merging into main

6. Stashing Changes for Context Switching
   - Use `git stash` to save uncommitted work and switch context
   - Manage multiple stashes with `git stash list` and `git stash drop`
   - Reapply stashed changes with `git stash pop`

7. Cherry-Picking Commits Between Branches
   - Create two branches with distinct commits
   - Use `git cherry-pick` to selectively apply a commit from one branch to another
   - Handle conflicts that arise during cherry-pick

8. Using Git Hooks for Automated Checks
   - Create a pre-commit hook in `.git/hooks/`
   - Hook runs `flake8` for linting and `pytest` for tests before every commit
   - Commit is aborted if either check fails

9. Working with Remote Repositories and Collaboration
   - Push a local repo to GitHub
   - Create a feature branch, make commits, and push to remote
   - Open a Pull Request, do a code review, squash and merge on GitHub
   - Pull the merged changes back to local main

10. Comprehensive Workflow with Forced Pushes and Recovery
   - Multi-branch workflow with feature, bug-fix branches
   - Interactive rebase to squash commits, followed by a force push
   - Use git reflog to locate and recover commits lost after the force push
