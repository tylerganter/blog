# Committing, Pushing, and Pull Requests

## When to Commit

When the task calls for commits, group changes into logical units on the feature branch.

## How to Commit

```bash
git add -- path/to/changed-file
git commit -m "Brief summary of changes

Optional longer description of why.

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

### Commit Message Guidelines

- First line: Brief summary (50 chars or less)
- Blank line, then details if needed
- Focus on "why" not "what"
- Always include the co-author line

## Pushing Changes

```bash
# First push of a new branch
git push -u origin $(git branch --show-current)

# Subsequent pushes
git push
```

### Quick Reference

```bash
git add -- path/to/changed-file && git commit -m "Description

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>" && git push
```

## Creating Pull Requests

When authorized, open a PR for changes ready for review or a draft PR for work in progress.

Always add `tylerganter` as a reviewer unless explicitly instructed otherwise.

```bash
gh pr create --reviewer tylerganter --title "Add feature X" --body "## Summary
- What this PR does
- Why it's needed

## Test plan
- How to verify the changes"
```

### Draft PRs for Work in Progress

```bash
gh pr create --draft --reviewer tylerganter --title "WIP: Feature X" --body "Work in progress."
```

## Addressing Review Feedback

When the user has left comments on a PR:

```bash
# Make changes, then commit and push to the same branch
git add -- path/to/changed-file && git commit -m "Address review feedback

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>" && git push
```

The PR updates automatically when you push to the branch.

## PR Management Commands

```bash
gh pr status          # View your PR status
gh pr view <number>   # View specific PR
gh pr list            # List open PRs
gh pr checkout <n>    # Check out a PR locally
```

## Issue Commands

```bash
gh issue list
gh issue create --title "Bug: description" --body "Details"
gh issue view <number>
```
