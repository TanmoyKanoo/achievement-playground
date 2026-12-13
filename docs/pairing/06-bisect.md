# Finding a bug with git bisect

- Start with `git bisect start`, mark the current commit `git bisect bad`, and an older working one `git bisect good <sha>`.
- Git checks out commits halfway between; test each and answer `good` or `bad` until it names the first bad commit.
- Finish with `git bisect reset` to return to your original branch.
