---
name: github
description: Git and GitHub workflows for the blog devcontainer. Use when working with git operations, creating branches, committing code, pushing changes, opening PRs, or managing issues. Activates automatically when code changes need to be committed or pushed.
---

# Git & GitHub Workflow

## Prerequisites

```bash
gh auth status
```

If authentication fails, see [SETUP.md](./SETUP.md) for one-time setup.

## Token Refresh

GitHub App tokens expire after **1 hour**. If you see authentication errors during a session, refresh the token:

```bash
.claude/skills/github/scripts/gh-app-token.sh | gh auth login --with-token
```

This regenerates the token using the stored app credentials. Run `gh-setup` only for initial setup or to reconfigure credentials.

## Core Principle

Use feature branches and approved PRs for changes headed to `main`. Follow [the repository instructions](../../../AGENTS.md) for local work and authorization to push or open a PR.

## The Workflow Loop

```
┌─────────────────────────────────────────────────────────────┐
│  1. Sync with main          →  SYNC.md                      │
│  2. Create feature branch   →  SYNC.md                      │
│  3. Work, commit, push      →  COMMIT.md                    │
│  4. Create PR               →  COMMIT.md                    │
│  5. User merges on GitHub   (branch auto-deleted)           │
│  6. Return to step 1                                        │
└─────────────────────────────────────────────────────────────┘
```

## What Are You Doing?

| Task | Guide |
|------|-------|
| Starting new work or returning after PR merged | [SYNC.md](./SYNC.md) |
| Made changes, need to commit/push | [COMMIT.md](./COMMIT.md) |
| Ready to create a PR or address review feedback | [COMMIT.md](./COMMIT.md) |
| Authentication or setup issues | [SETUP.md](./SETUP.md) |
