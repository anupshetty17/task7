# SYNERGY TASK PHASE - GIT BRANCHING
I learnt that branching are pointer to a specific commit and also came to know that it takes no storage while making many branches
Next, i learnt the syntax of  branching
```
git branch <branchname>
```
Also came to know that if i git commit after git branch the main* branch moves to new commit not the branchname which we have created
* refers the we are 'on' that branch
Learned about how to change the branch we are working and then commit so that we commit to new branch.The syntax is as follow
```
git switch <branchname>;git commit
```
## Challenge objective
Make a new branch named bugFix and switch to that branch
HINT: we can create a new branch and check it out at same time using git switch -c <branchname>

## Solution
```
$ git branch bugFix
$ git switch bugFix
```
## Proof of solvedS