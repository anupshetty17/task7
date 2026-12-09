# SYNERGY TASK PHASE - Juggling Commits
I learnt that if we have to modify the previous commited file we must must first ue interactive rebase approach and reorder the commit so that one we want to change is on top and use git commit --amend for slight modification then again reorder as how they initally were.

## Challenge objective

We will overcome this difficulty by doing the following:

We will re-order the commits so the one we want to change is on top with git rebase -i
We will git commit --amend to make the slight modification
Then we will re-order the commits back to how they were previously with git rebase -i
Finally, we will move main to this updated part of the tree to finish the level (via the method of your choosing)
There are many ways to accomplish this overall goal (I see you eye-ing cherry-pick), and we will see more of them later, but for now let's focus on this technique. Lastly, pay attention to the goal state here -- since we move the commits twice, they both get an apostrophe appended. One more apostrophe is added for the commit we amend, which gives us the final form of the tree

That being said, I can compare levels now based on structure and relative apostrophe differences. As long as your tree's main branch has the same structure and relative apostrophe differences, I'll give full credit.

## Challenge solution
```
$ git rebase -i HEAD~2
reorder C3 and C2
$ git commit --amend
$ git rebase -i HEAD~2
again reorder as they were iitally.
$ git rebase caption main
```
