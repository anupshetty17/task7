# SYNERGY TASK PHASE - Specifying Parents
I learnt that ^ also accepts an optional number after it but it refers to which parent reference to follow from a merge commit. Remember that merge commits have multiple parents so the path to choose will be ambiguous If we doesnt specify any number it will follow the first parent
Also, came to know that they can be chained together
For eg: git switch --detach HEAD~^2~2

## challenge objective
Put it to practice
To complete this level, create a new branch at the specified destination.

Obviously it would be easy to specify the commit directly (with something like C6), but I challenge you to use the modifiers we talked about instead!

## Solution
```
$ git switch --detach HEAD~^2~1
$ git branch bugWork
$ git switch main
```
the first coomand moves the head to the desired commit as per the goal to be achieved and then second command creates a branch named bugWork and third switch the head back to main.