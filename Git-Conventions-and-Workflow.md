# Git Conventions

## Workflow:

1. Issue is assigned to you.
2. Create new branch for issue.

        # Issue Branch Naming Convention:
        #   IssueType_#IssueNumber_Issue_Description
        #   Example:
        #     Bug_#3_Everythign_Is_Broken
        $ git checkout -b issue_branch
        $ git push -u remote_name issue_branch
        $ git branch --set-upstream remote_name/issue_branch issue_branch

3. Work the issue in the issue branch.

        # Be sure to start each commit message with the issue type and number.
        # Be sure to use `git status`, `git diff` and/or Meld to verify that changes 
        # being committed are what's intended. Please do this before **EVERY** commit.
        $ git commit -m "Bug #3: Unbreaking all the things!"

4. Be sure to keep the issue branch in sync with master **REGULARLY**.

        $ git checkout master
        $ git pull
        $ git checkout issue_branch
        $ git pull
        $ git merge master
        $ git push origin issue_branch


5. Test the changes in the branch.

6. Branch is tested on test server.

7. Merge branch into master.

        # Sucessful, perhaps even partially-successful merges, make commits.
        # Please keep making the checks (`git diff`, etc.) listed in Step 3 before
        # attempting a merge.
        $ git checkout issue_branch
        $ git pull
        $ git checkout master
        $ git pull
        $ git merge issue_branch
        $ git push origin master

8. Remove branch after production is updated.


        # Remove remote branch copy:
        $ git push origin --delete issue_branch
        # Remove local branch copy:
        $ git branch -D issue_branch