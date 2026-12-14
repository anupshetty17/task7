# SYNERGY TASK PHASE - PUSH & PULL -- GIT REMOTES!

## Git remote branches
o/main is created when we git clone, this refers to the remote branch
Remote branches heps us to understand the difference between our local work and what work is public -- a critcial step to take before sharing our work with others
Note that Remote branches are on the local repo not the remote repo
Remote branches have the special property that when you check them out, you are put into detached HEAD mode. Git does this on purpose because you can't work on these branches directly; you have to work elsewhere and then share your work with the remote (after which your remote branches will be updated).
Remote branches naming format
```
<remotename>/<branchname>
```
For eg: <o/main> here o refers to name of the remote and main is name of the branch
Origin is the remote name in real git.
o/main only updates when the remote repo updates not when local repo updates

## Challenge objective
To finish this level, commit once off of main and once after checking out o/main. This will help drive home how remote branches behave differently, and they only update to reflect the state of the remote.

## Solution
```
$ git commit
$ git switch --detach o/main;git commit;
```
Here the first statement creates a new commit and the second witch HEAD to remote branch and commit but doesnt update remote branch since it is in local repo
