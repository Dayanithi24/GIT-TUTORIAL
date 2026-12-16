# Resolving merge conflicts

## Why they happen
A conflict happens when Git can't combine two sets of changes on its own,
for example when two branches edit the same line of a file differently.

## Reading the conflict markers
After a merge stops, run `git status` to see the conflicted files.
Git marks each conflicting section like this:

```text
<<<<<<< HEAD
the version on your current branch
=======
the version on the branch being merged
>>>>>>> feature-branch
```

## Resolving a conflict
1. Open the file and edit the section into the version you want.
2. Delete the `<<<<<<<`, `=======` and `>>>>>>>` lines.
3. Stage the file: `git add <file>`
4. Finish the merge: `git commit`

## Backing out
To cancel the merge and return to the state before it, run:

```bash
git merge --abort
```

Commit or stash your own changes before merging, so that aborting can
restore them reliably.
