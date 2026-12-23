# Basic Git Commands – Beginner Guide

A short guide to the commands you will use most often. Every command below has a
one-line explanation and a small example, so you can try it in a scratch repository
while you read.

## `git init` – start a new repository

Creates a new empty Git repository in the current folder. Run it once, in the
folder where you want to keep your project.

```bash
git init my-first-repo
cd my-first-repo
```

## `git clone` – copy an existing repository

Downloads a remote repository and creates a local copy of it, already connected to
the original as `origin`.

```bash
git clone https://github.com/Dayanithi24/GIT-TUTORIAL.git
```

## `git status` – see what is going on

Shows which files are modified, which are staged, and which branch you are on.
This is the safest command to run when you are not sure what to do next.

```bash
git status
```

## `git add` – stage the changes you want to keep

Copies the current version of a file into the staging area, the list of changes
that the next commit will contain. Use `git add .` to stage everything in the
current folder.

```bash
git add notes/basic-git-commands.md
```

## `git commit` – save the staged changes

Records the staged changes as a new commit. Always pass a short `-m` message so
you can find the commit later.

```bash
git commit -m "Add beginner guide for basic Git commands"
```

## `git diff` – compare changes before you commit

Shows the line-by-line differences between your working copy and the last commit,
which is handy for checking what you are about to stage.

```bash
git diff
```

## `git push` – upload your commits

Sends your local commits to the remote repository. The first time you push a new
branch, add `-u` to remember the upstream branch.

```bash
git push -u origin main
```

## `git pull` – download remote changes

Fetches new commits from the remote and merges them into your current branch. Run
`git pull` before you start work in the morning so you are working on the latest
code.

```bash
git pull
```

## A typical first-day workflow

1. `git clone <url>` – get the project.
2. `git switch -c my-feature` – create a branch for your work.
3. `git status` – check what changed.
4. `git add .` – stage the changes.
5. `git commit -m "message"` – save them.
6. `git push -u origin my-feature` – publish the branch.
7. Open a pull request and ask for a review.

## Related notes

- `notes/git-basics.md` – quick cheat sheet of everyday commands.
- `notes/git-branching.md` – working with branches, merging and pull requests.
