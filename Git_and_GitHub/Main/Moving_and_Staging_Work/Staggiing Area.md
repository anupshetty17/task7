# SYNERGY TASK PHASE - The Stagging Area
I learnt that before a change to a file becomes part of a commit, it has to be specifically selected.
Git has three zones:
1. Our working directory
2. Staging area
3. Repository
Next i came to know that git status commands tells us about where things stand and to stage a single file we can use git add filename or to grab all at once, we may use git add . 
Once a file is staged , git commit seals it into a snapshot.
If we need to ignore some files like secrets,logs , we must list them in .gitignore and the git will ignore it.

## Challenge objective
Your turn! Stage and commit your work one file at a time, so each commit stays focused:

git add app.js, then git commit
git add styles.css, then git commit
The filenames beside each goal commit show exactly where each change belongs. Two clean commits and the level is yours.

## Solution
```
$ git add app.js
$ git commit
$ git add styles.css
$ git commit
```
