# SYNERGY TASK PHASE - Git Describe
git describe is helpful to get our bearings after we have  moved many commits backwards or forwards in history.
it takes the form of:
```
git describe <ref>
```
where <ref> is anything git can resolve into a commit. if we dont specify a ref, git points towards HEAD 

Output will be:
```
<tag>-<numCommits>-g<hash>

```
Where tag is the closest ancestor tag in history, numCommits is how many commits away that tag is, and <hash> is the hash of the commit being described.

## Challenge objective
That's pretty much all there is to git describe! Try describing a few of the locations in this level to get a feel for the command.

Once you're ready, just go ahead and commit once to finish the level. We're giving you a freebie :P
## Solution
```
$ git describe 
$ git describe C1
$ git commit
```
The challenge was to work and understand how the describe command worjs