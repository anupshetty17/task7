# SYNERGY TASK PHASE - Locally Stacked Commits

## Challenge objective
This is a later level so we will leave it up to you to decide which command you want to use, but in order to complete the level, make sure main receives the commit that bugFix references.

## Solution
```
$ git rebase -i HEAD~3
$ git switch main
$ git cherry-pick C4
```
