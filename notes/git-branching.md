# Git Branching – Quick Notes

## Why branch?
Branches let you work on a feature or fix without touching the main line of development.

## Common commands
- `git branch` – list local branches
- `git switch -c <name>` – create and switch to a new branch
- `git switch <name>` – move to an existing branch
- `git merge <name>` – merge a branch into the current one
- `git branch -d <name>` – delete a merged branch
- `git push -u origin <name>` – publish a branch and set its upstream

## Suggested workflow
1. Create a branch from `master`.
2. Commit small, focused changes.
3. Push the branch and open a pull request.
4. Merge after review, then delete the branch.
