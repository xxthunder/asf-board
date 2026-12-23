# AGENTS.md

Instructions for agents working in this repository.

## What this is

A web board across the backlogs of many repositories: React, TypeScript and Vite in the browser,
a FastAPI server behind it. There is no code yet; the design and the work are in the
[backlog](docs/backlog/README.md).

## Design rules

- The board has no truth of its own: an item's state is in the item, the order of the cards in the
  board file. The server keeps at most a cache that can be thrown away.
- The rules for items and cards belong to `backlog.py` and `board.py` in
  [xxthunder-agentic-skills](https://github.com/xxthunder/xxthunder-agentic-skills). Call them, do
  not rebuild them here.
- The board works in clones of its own and leaves the user's checkouts as they are.
- Paths, hosts and repositories come from the configuration. This repository is public: keep
  private host names, URLs and project names out of files and commit messages.

## Working here

- Test first: a change starts with a failing test.
- Code goes through a pull request into `develop`, from a feature branch
  `feature/<ITEM-ID>-<slug>`; history stays linear (rebase, no merge commits).
- Backlog and docs changes go straight onto `develop`.
- Everything here is English: code, comments, docs, backlog, commit messages.
- Commit messages follow Conventional Commits and name the item ID.
