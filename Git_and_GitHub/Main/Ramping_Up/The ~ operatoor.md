# SYNERGY TASK PHASE - The ~(tilde) operator AND BRANCH FORCING
~ takes the number which specifies the number of parents we want to move up
WE can directly reassign the branch to a commit with -f option
```
git branch -f main HEAD~3
```
it refers that moves (by force) the main branch to three parents behind HEAD


## Challenge objective
Now that you have seen relative refs and branch forcing in combination, let's use them to solve the next level.

To complete this level, move HEAD, main, and bugFix to their goal destinations shown.

## Solution
```
$ git branch -f main C6
$ git switch --detach HEAD~1
$ git branch -f bugFix HEAD~1
```

