# SYNERGY TASK PHASE - PUSH & PULL -- GIT REMOTES!

## Remote rejected
We might get an message "! [remote rejected] main -> main (TF402455: Pushes to this branch are not permitted; you must use a pull request to update this branch.)"  while commiting directly to main locally , when it loced and try psuhing
we get this message because of the policy in main requiring pull requests to instead be used.
The solution to this situations is creating another branch and push that to the remote and also reset main back to be in sync with remote otherwise we might get issues necxt time when you pull and someoone else is commitng which conflicts

## Challenge  objective
Create another branch called feature and push that to the remote. Also reset your main back to be in sync with the remote otherwise you may have issues next time you do a pull and someone else's commit conflicts with yours.

## Solution
```
$ git branch -f main o/main
$ git switch -c feature C2
$ git push origin feature
```
I failed to solve this challenge then i looked it inot the solution and understood that how ti works and process flow of it so that i get the desired output.