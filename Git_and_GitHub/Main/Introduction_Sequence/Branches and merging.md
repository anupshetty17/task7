# SYNERGY TASK PHASE - BRANCHES AND MESHING
I came to know that merging in git creates a special commit that has two unique parents.git merge merges the two branches having unique commits together with one commit and also learned about how we can merge the the branch with another branch using git commands
```
git merge <branchname>
git switch <branchname1>; git merge <branchname2>
```
## Challenge objective
To complete this level, do the following steps:

Make a new branch called bugFix
Checkout the bugFix branch with git switch bugFix
Commit once
Go back to main with git switch main
Commit another time
Merge the branch bugFix into main with git merge
Remember, you can always re-display this dialog with "objective"!

## Solution
```
$ git branch bugFix
$ git switch bugFix
$ git commit
$ git switch main
$ git commit
$ git merge bugFix
```

## Proof
