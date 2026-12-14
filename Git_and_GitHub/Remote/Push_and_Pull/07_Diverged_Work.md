# SYNERGY TASK PHASE - PUSH & PULL -- GIT REMOTES!

## Diverged work

git doesn't allow us to push our changes if there is difference in the commit of the local repo and remotre repo because of your friends to created the commits in the remote repogit push forces us to incorporate the latest state of the remote before being able to share our work
For eg: if main is in the C2 in remote repo and C3 in local repo and abesence of C2 in lcoal repo if we prompt git push it does nothing, git push fails because your most recent commit C3 is based off of the remote at C1. The remote has since been updated to C2 though, so git rejects your push.
To solve this situation, we must base our work off of the most recent version of the remote branch using rebasing
```
git fetch; git rebase o/main; git push
```
also insted rebase we may use merge
```
git fetch; git merge o/main; git push
```
git pull --rebase is shorthand for a fetch and a rebase!

## Challenge objective
This workflow of fetching, rebase/merging, and pushing is quite common. In future lessons we will examine more complicated versions of these workflows, but for now let's try this out.

In order to solve this level, take the following steps:

Clone your repo
Fake some teamwork (1 commit)
Commit some work yourself (1 commit)
Publish your work via rebasing

## Solution
```
$ git clone
$ git fakeTeamwork
$ git commit
$ git pull --rebase; git push
```
