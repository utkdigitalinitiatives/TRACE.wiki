![Merge ](https://enterprise.github.com/assets/home/integrations-graphic-751d7041ec159aad4acdf01d30a0685a6be2cf2b76eb2390d69f90e4ff5c67a7.svg)

## Start Fresh
```terminal
$ git reset --hard
$ git pull
```
_**Note**: This will remove any files/changes you haven't committed and **Push**ed to the repo._

## Start fresh (but put my stuff back!)
```terminal
$ git stash
$ git pull
$ git stash pop
```

## Switch to Sprint
Get a list of **remote** branches
```terminal
$ git pull
$ git branch -r
   origin/HEAD -> origin/master
   origin/Sprint-#1
   origin/Sprint-#2
   origin/master
```

Switch to the **Sprint** branch "*origin/Sprint-#1*"
```terminal
$ git checkout -t Sprint-#1
$ git pull
```
_**Note**: If you have an issue switching try adding 'origin/...' <br/>_
_` git checkout -t origin/Sprint-#1 `_

## What branch are you currently on
```terminal
$ git branch
```

## Commit changes & push updates
```terminal
# Adds any new files
$ git add .

$ git commit -am 'added a new footer [issue 53]'
$ git push
```

## Merging Sprint into master
```terminal
$ git checkout Sprint-#1
$ git pull                           # Get the latest from the Sprint-#1 branch
$ git checkout master
$ git pull                           # Get the latest from master
$ git merge origin/Sprint-#1         # Changes are merged FROM Sprint-#1
$ git status
$ git commit -a -m 'merge Sprint-#1 branch'
$ git push
```
_**Note**: git merge **[--no-ff](https://git-scm.com/docs/git-merge#_fast_forward_merge) [--no-commit](https://git-scm.com/docs/git-merge#_options)**  origin/Sprint-#1<br/>This will only show you what **should** change and doesn't actually make any changes_
