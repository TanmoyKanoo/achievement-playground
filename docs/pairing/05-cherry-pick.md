# Copying one commit with cherry-pick

- `git cherry-pick <sha>` applies a single commit from another branch onto your current branch.
- Useful for pulling a bug fix into a release branch without merging everything else.
- If there is a conflict, fix it, then run `git cherry-pick --continue` (or `--abort` to cancel).
