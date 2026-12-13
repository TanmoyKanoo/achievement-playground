# Keeping files out with .gitignore

- List patterns such as `node_modules/`, `*.log` or `.env` in a `.gitignore` file at the repo root.
- Ignoring only affects untracked files. If a file is already tracked, run `git rm --cached <file>` first.
- Never commit secrets such as API keys or passwords, even in a private repo.
