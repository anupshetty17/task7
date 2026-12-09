# SYNERGY TASK PHASE - GIT REBASE
Another way of working bwtwwen branches is rebasing.I came to know that it takes set of commits , copies them and plops them somewhere else
Advantage of rebasing is that it can be used to make a nice linear sequence of commits
I learnt that rebase make sthe the new commit to make it work in sequence but in reality they would be parallel

## Challenge objective
To complete this level, do the following

Checkout a new branch named bugFix
Commit once
Go back to main and commit again
Check out bugFix again and rebase onto main
Good luck!

## Solution
```
$ git switch -c bugFix
$ git commit
$ git switch main
$ git commit
$ git switch bugFIx
$ git rebase main
