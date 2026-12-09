# SYNERGY TASK PHASE - MOVING AROUND IN GIT
Learnt about the term "HEAD" , symbolic name for the currently checkout commit
Then, I learnt how to detach the head from the branch 
```
git switch --detach <commitname>
```
## Challenge objective

To complete this level, let's detach HEAD from bugFix and attach it to the commit instead.

Specify this commit by its hash. The hash for each commit is displayed on the circle that represents the commit.

## Solution
```
$ git switch --detach C4
```