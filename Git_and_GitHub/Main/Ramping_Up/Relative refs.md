# SYNERGY TASK PHASE - Relative Refs
Since we may not have every time the working tree besides the terminal we must use git log to see the hashes.Since hashes are too long , but git is smart about hashes that it only requires us to specify enough characters so that it uniquely identifies the commit
I learnt how relative refs will be useful 
- Moving upwards one commit at a time with ^
- Moving upwards a number of times with ~<num>
I learnt that main^ refers to the first parent of main

## Challenge objective

To complete this level, check out the parent commit of bugFix. This will detach HEAD.

You can specify the hash if you want, but try using relative refs instead!

## Solution
```
$ git switch --detach bugFix
```