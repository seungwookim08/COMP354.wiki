**Process to follow:**
***

**Before creating a PR:**

1. Make sure to have your own local branch extended from master - Refer to wiki page
2. Check **git status** on your local branch to see if there are any pending changes that haven't been added/commited
    * If there are changes that haven't been added and committed, then **git add .** and **git commit -m "MESSAGE HERE STATING WHAT YOU DID WITH YOUR CODE"**
3. Once all changes have been added and committed, **git checkout master** 
4. From master branch, **git pull**
5. **git checkout LOCAL_BRANCH_NAME** to change back to your local branch
6. **git merge master** into your local branch
7. Fix any merge conflicts - if any. If no merge conflicts **skip to step 10**
8. Once all merge conflicts are fixed, **git add .**
9. **git commit -m "Fixed merge conflicts"**
10. **git push** to push all changes to the remote repository. If a message comes up about setting upstream, just copy paste the git command it tells you to use
11. Go to the github page, and click on "Pull Requests"
12. Create new Pull Request
13. Choose "master" as "base:" branch, and "compare:" to your local branch 
14. Complete the process of writing a name for your PR and some comments on more specific things you did with your code


**NOTE:**
You can have a hyperlink to the issue by writing "#ISSUE_NUMBER"