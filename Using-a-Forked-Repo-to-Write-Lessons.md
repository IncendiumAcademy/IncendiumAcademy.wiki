# After submitting the Pull Request

After submitting the PR, tag thejammerr for the code review. After checking the lesson you'll be given feedback/comments on things you need to edit. If there's nothing to be changed and everything looks good, your branch will be merged into the master branch.

## Now what?

Go into your terminal in either IDE/editor or bash/zshrc and delete the branch you were working on.
```
# Delete the branch you were working on.

// delete branch locally
git branch -d branchName

// delete branch remotely
git push master --delete branchName
```

Now you want to update your master branch from the website's master branch. 
Do this by:

```
# Add the remote, call it "upstream":

git remote add upstream git://github.com/IncendiumAcademy/IncendiumAcademy.git

# Fetch all the branches of that remote into remote-tracking branches

git fetch upstream

# Make sure that you're on your master branch:

git checkout master

# Rewrite your master branch so that any commits of yours that
# aren't already in upstream/master are replayed on top of that
# other branch:

git rebase upstream/master
```