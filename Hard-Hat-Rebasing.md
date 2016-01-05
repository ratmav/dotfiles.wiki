If your team has opted to rebase v. merge in order to maintain curated Git logs, here's a robust `rebase` cheat sheet to reference as needed. Rechecking status and redundancy is encouraged below; saving keystrokes at the risk of pushing breakage to the remote is not.

```bash
$ cd ~/your/working/copy
$ git fetch --all
$ git checkout parent-branch
$ git rebase origin/parent-branch
$ git checkout child-branch # The branch you care about.
$ git rebase parent-branch
$ git status # Confirm expected changes, resolve conflicts, etc.
$ git push origin child-branch
```