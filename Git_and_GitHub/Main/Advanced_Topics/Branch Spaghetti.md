# SYNERGY TASK PHASE - branch Spaghetti
## Challenge objective
WOAHHHhhh Nelly! We have quite the goal to reach in this level.

Here we have main that is a few commits ahead of branches one two and three. For whatever reason, we need to update these three other branches with modified versions of the last few commits on main.

Branch one needs a re-ordering of those commits and an exclusion/drop of C5. Branch two just needs a pure reordering of the commits, and three only needs one commit transferred!

We will let you figure out how to solve this one -- make sure to check out our solution afterwards with show solution.

## Solution
```
$ git switch three
$ git branch -f three C2
$ git switch main
$ git rebase -i HEAD~4
$ git rebase main one;git switch main
$ git branch -f main C5
$ git rebase -i HEAD~4
$ git rebase main two;git switch main
$ git branch -f main C5
```
