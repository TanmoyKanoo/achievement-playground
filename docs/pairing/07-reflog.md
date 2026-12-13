# Recovering lost work with reflog

- `git reflog` lists where HEAD has pointed recently, including commits no branch references any more.
- Found the commit you thought you lost? `git branch rescue <sha>` brings it back.
- Reflog entries are local and expire after a while, so recover soon.
