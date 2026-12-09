# SYNERGY TASK PHASE - Juggling Commits
The issue of using rebase -i is that there is a lot of reordering going on, which can introduce the rebase conflicts. So we have another method using git cherry-pick
We must know that git cherry-pick will plop down the commit from anywhere in the tree onto HEAD

## Challenge objective
So in this level, let's accomplish the same objective of amending C2 once but avoid using rebase -i. I'll leave it up to you to figure it out! :D

Remember, the exact number of apostrophe's (') on the commit are not important, only the relative differences. For example, I will give credit to a tree that matches the goal tree but has one extra apostrophe everywhere.

## Solution
```
$ git rebase capture main
$ git rabase -i HEAD~2
$ git commit --amend
$ git cherry-pick C3
```
NOTE that i was thing worng and failed few times but atlast i solved the challenge
