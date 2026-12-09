# SYNERGY TASK PHASE - rebasing mutilple branches
## challenge objective
Rebasing Multiple Branches
Man, we have a lot of branches going on here! Let's rebase all the work from these branches onto main.

Upper management is making this a bit trickier though -- they want the commits to all be in sequential order. So this means that our final tree should have C7' at the bottom, C6' above that, and so on, all in order.

One handy tip: git rebase can take a second argument. git rebase main bugFix checks out bugFix and rebases it onto main in one step -- a shorthand for git switch bugFix; git rebase main.

If you mess up along the way, feel free to use reset to start over again. Be sure to check out our solution and see if you can do it in fewer commands!

## Solution
```
$ git switch bugFix; git rebase main
$ git switch side; git rebase bugFix
$ git switch another; git rebase side
$ git rebase another main
```
The first command adds the commits corresponding to bugFix in sequence with mains and next command switch head to side commit and rebase corresponding to side , abpve all the commits in sequence then next commands forms the sequence with all the other commits and make the sequential order and last command points the main towards another branch
