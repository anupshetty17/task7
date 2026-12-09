# SYNERGY TASK PHASE - INTERACTIVE REBASE
We use git cherry-pick when we know the which commits we want but when we dont know the commits we can use interactive rebasing
I came to know that interactive rebase is sommething git rebase command with an -i option
When we use this command it shows us UI containing information about the commits
We can do two things
1. We can reorder commits by changing their order in the UI
2. We can choose to keep all the commits or drop specific ones.When UI opens , each commits has a pick button next to it being active.To drop a commit, toggle off its pick button

## Challenge objective
To finish this level, do an interactive rebase and achieve the order shown in the goal visualization. Remember you can always undo or reset to fix mistakes :D

## Solution
```
$ git rebase -i HEAD~4
```
Then I toggled off the commit C@ and reoreder the commits C4 and C5 with each other 
Thus, tyhe challenge solved