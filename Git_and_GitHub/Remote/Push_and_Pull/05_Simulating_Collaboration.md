# SYNERGY TASK PHASE - PUSH & PULL -- GIT REMOTES!

## Simulating Collabration

git fakeTeamwork used to know the changes that were intoduced in the remote by coworker/friends/collaborators
The default behaviour of git fakeTeamwork is to plop down the new commit in remote repo and we need to use git fetch to push it into local repo
We can specify the nuber of commits or the branch by appending them to the command
For eg: git fakeTeamwork main 3

## Challenge objective
The upcoming levels are going to be pretty difficult, so we're asking more of you for this level.

Go ahead and clone the remote repository, fake some changes on that remote, add a local commit, and then pull down the remote changes and merge them. It's like a few lessons in one!

## Solution
```
$ git clone
$ git fakeTeamwork main 2
$ git fetch
$ git commit
$ git pull
```
The first command clones the remote rep to local repo, the next command creates two new commits on remote repo, the next commands loads that commit to local repo, next command creates a new commits which points main then git pull creats new commit aqnd merges the o/main with main