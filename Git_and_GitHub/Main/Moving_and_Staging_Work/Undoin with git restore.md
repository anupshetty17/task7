# SYNERGY TASK PHASE - Undoing with git restore
git restore is the undo button for our working directory and staging area because we may mess sometimes while staging a file or while starting an experiment
There are two different methods
1. git restore --staged <file> : Unstage a file
2. git restore <file> : discard our edits to a file entirely

## Challenge objective
Here's the mess on your desk right now:

Changes to be committed:
modified: app.js
modified: secret.env
Changes not staged for commit: modified: experiment.js
You want to commit app.js, but secret.env got staged early by accident (it should be a commit on top), so lets save that for later. Also the experiment.js changes did not work so lets throw that out entirely.
Tidy up, then commit:

Unstage the secret: git restore --staged secret.env
Discard the experiment: git restore experiment.js
Commit what's left: git commit
That lands one clean commit, with only the work you meant to keep.
## Solution
```
$ git restore --stage secret.env
$ git restore experiment.js
$ git commit
```
