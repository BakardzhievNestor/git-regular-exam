# Git Regular Exam

## Exam Tasks Summary

### Task 1: Branching, Hotfix and Release

- Created feature-auth and feature-dashboard branches.
- Added multiple commits in each branch.
- Introduced and fixed a critical security bug using hotfix-security.
- Rebasing was used for feature-auth.
- Squash merge was used for feature-dashboard.
- Conflict in config.json was resolved manually.
- Final stable state was tagged as v1.0-release.

### Task 2: Git Hooks and CI/CD

- Added pre-commit hook for commit message format and formatting checks.
- Added pre-push hook for running tests before push.
- Added GitHub Actions CI workflow.
- Copied hooks to project-hooks because .git/hooks are not tracked by Git.

### Task 3: Recovering Lost Work

- Created legacy-archive branch.
- Simulated deleted authentication logic.
- Created multiple commits representing lost work.
- Used git reset to simulate overwritten history.
- Used git reflog to find and restore lost commits.
- Used interactive rebase to clean the branch history.
