# SYNERGY TASK PHASE - Git tags
Git tags are used to  permanently mark certain commits as 'milestones" that we can refer it like the branch
```
git tag <tag> <commit>
```
<commit> is optional . If not mentioned the git will add tag where HEAD points out

## Challenge objective

For this level just create the tags in the goal visualization and then check v1 out. Notice how you go into detached HEAD state -- this is because you can't commit directly onto the v1 tag.

In the next level we'll examine a more interesting use case for tags.

## Solution
```
$ git switch --detach C2
$ git tag v0 C1
$ git tag v1
```
The first statement chabges the HEAD fromC5 to C2 so that i can directly add the tag without specifying the commit name and the second and third commands add the tag to respective positions.