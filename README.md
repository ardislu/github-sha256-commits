# GitHub SHA-256 Commits

> [!NOTE]  
> SHA-256 git repositories on GitHub [entered public preview on 2026-12-03](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/). The instructions below are no longer relevant.

This repo is using SHA-256 for its commit hashes. 

To confirm, clone this repo and then run:

```
$ git rev-parse --show-object-format
sha256
```

## Reproduce

1. Create a fork of https://github.com/bk2204/talk-rust-in-git

2. [Detach the fork](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/detaching-a-fork).

3. Start a new orphan branch and merge the orphan to `main`:

```
git switch --orphan new-root
git add -A
git commit -m "Initial commit"
git branch -M main
```

4. Force push to overwrite old commits:

```
git push --force origin main
```
