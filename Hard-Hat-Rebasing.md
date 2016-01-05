If your team has opted to rebase v. merge in order to maintain curated Git logs, here's a robust `rebase` cheat sheet to reference as needed. Rechecking status and redundancy is encouraged below; saving keystrokes at the risk of pushing breakage to the remote is not.

```bash
$ cd ~/your/working/copy
$ git fetch --all
$ git checkout parent-branch
$ git rebase origin/parent-branch
$ git checkout child-branch # The branch you care about.
$ git rebase parent-branch
$ git status # Confirm expected changes, resolve conflicts, etc.
$ git push origin child-branch # MIGHT have to --force, see below
```
### A Note on `--force`

If rebasing a local branch introduces changes that diverge from the remote copy of that branch, you will have to force the Git push in order for it to succeed. When/If that happens, the key is to make sure your local branches are in sync w/ their remote counterparts before getting started. This keeps unexpected changes from being pushed to the remote.
