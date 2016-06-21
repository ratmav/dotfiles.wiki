# Issue is assigned to you.

# Create new branch for issue.

```bash
$ git checkout -b issue_branch # Creates local branch.
$ git push -u remote_name issue_branch # Creates remote branch.
$ git branch --set-upstream-to=remote_name/issue_branch issue_branch # Links local branch to remote branch.
```

# Work the issue in the issue branch.

# Sync branch w/ master.

```bash
$ git checkout master
$ git pull
$ git checkout issue_branch
$ git pull
$ git merge master
$ git push origin issue_branch
```

# Test the changes in the branch.

# Merge branch into master after tests pass, etc.

```bash
$ git checkout issue_branch
$ git pull
$ git checkout master
$ git pull
$ git merge issue_branch
$ git push origin master
```

# Remove remote branch.

```bash
$ git push origin --delete issue_branch
```

# Remove local branch.

```bash
$ git branch -D issue_branch
```