# Working on two branches with worktrees

- `git worktree add ../hotfix hotfix-branch` checks out a second branch in its own folder.
- Lets you fix something urgent without stashing your current work.
- Remove it when done with `git worktree remove ../hotfix`.
