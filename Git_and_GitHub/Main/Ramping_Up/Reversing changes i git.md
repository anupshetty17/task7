# SYNERGY TASK PHASE - reversing changes in git
There are  two ways to undo changes in git - git reset and git revert
git reset reverses changes by moving a branch refernce to an older commit and git revert is used while working with remote branches it doesn't delte the commit which has already made rather it creates another commit refering the commit to reversed

## Challenge objective
To complete this level, reverse the most recent commit on both local and pushed. You will revert two commits total (one per branch).

Keep in mind that pushed is a remote branch and local is a local branch -- that should help you choose your methods.

## Solution
```
$ git reset HEAD~1
$ git switch pushed
$ git revert HEAD~1
```
