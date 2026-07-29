# Module 11 — Version Control (Git)

A self-contained learning + hands-on repository covering Git version control
concepts, built as part of the Cognizant Digital Nurture 5.0 Java Full Stack
Engineer track.

## Learning Objectives

- Explain version control concepts.
- Demonstrate branch, clone, code push, and forking operations.
- Explain branch workflow concepts (Feature Branching, Release Branching,
  Gitflow, Forking Workflow).

## Contents

| Doc | Covers |
|---|---|
| [`docs/01-version-control-concepts.md`](docs/01-version-control-concepts.md) | What version control is, why it matters, local vs centralized vs distributed VCS |
| [`docs/02-understanding-git.md`](docs/02-understanding-git.md) | Git as a DVCS, the working directory / staging area / repository model |
| [`docs/03-setting-up-git.md`](docs/03-setting-up-git.md) | Installing Git, configuring identity, `init` vs `clone` |
| [`docs/04-basic-git-commands.md`](docs/04-basic-git-commands.md) | `add`, `commit`, `status`, `log` in depth |
| [`docs/05-branching-and-merging.md`](docs/05-branching-and-merging.md) | Creating/switching branches, merging, conflict resolution, branching strategies |
| [`docs/06-remote-repositories.md`](docs/06-remote-repositories.md) | Remotes, `push`/`pull`, tracking remote branches |
| [`docs/07-collaborating-with-git.md`](docs/07-collaborating-with-git.md) | Forking, pull requests, collaboration workflow comparison |

## Hands-On: This Repo's Own Commit History

Rather than just describing branching and merging, this repository's `.git`
history is itself the hands-on exercise. After cloning, run:

```bash
git log --graph --oneline --all --decorate
```

You'll see:

- **`main`** — the stable line of history.
- **`develop`** — integration branch (Gitflow-style).
- **`feature/login-validation`** — a feature branch built off `develop`,
  merged back in with a real merge commit.
- **`hotfix/typo-fix`** — a hotfix branched from `main`, merged into both
  `main` and `develop`, demonstrating the hotfix pattern.
- **A resolved merge conflict** in `demo/shared-config.md`, where `main` and
  a feature branch edited the same lines differently — check the commit
  message on the merge commit for how it was resolved.
- **A tag** (`v1.0.0`) marking a release point on `main`.

Explore any of it directly:

```bash
git log --oneline main
git diff main develop
git show <merge-commit-hash>     # see exactly how a conflict was resolved
git tag                          # list tags
```

## Practicing Fork + Pull Request (once this is on GitHub)

1. Push this repo to `github.com/pradheepraj3032006-boop/git-module11`.
2. From a second GitHub account (or ask a friend), fork it.
3. Clone the fork, branch, make a small doc edit, push to the fork.
4. Open a pull request back to this repo — this exercises the exact
   forking + PR workflow described in `docs/07-collaborating-with-git.md`.

## Author

Pradheep Raj — Cognizant Digital Nurture 5.0, Java Full Stack Engineer track.
