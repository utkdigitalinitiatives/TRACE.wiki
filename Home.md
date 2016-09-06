![Merge ](https://enterprise.github.com/assets/home/integrations-graphic-751d7041ec159aad4acdf01d30a0685a6be2cf2b76eb2390d69f90e4ff5c67a7.svg)

## Start Fresh (remove all local changes)
```terminal
$ git stash --all
$ git pull
```
_**Note**: This will remove any files/changes you haven't committed and **Push**ed to the repo._

## Start fresh (but put my stuff back!)
```terminal
$ git stash save "Working on Something" --all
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

  # Switch to the Sprint branch "origin/Sprint-#1" for the first time
$ git checkout -b origin/Sprint-#1
$ git pull
```
_**Note**: If you have an issue switching try adding 'origin/...' <br/>_
_` git checkout -t origin/Sprint-#1 `_
_-*t* is short for --*tracking* for tracking upstream branches_ <br/>
_Alternately, you may try the following syntax: <br/>_
` git checkout -b local-name remote-name/branch-name ` <br/>
` git checkout -b Sprint-#1 origin/Sprint-#1 `

Switch back to a **Sprint** branch you've already been to
```terminal
$ git branch Sprint-#1
$ git pull
```

## What branch are you currently on
```terminal
$ git pull
$ git branch
```

## Commit changes & push updates
```terminal
  # Adds any new files
$ git add .
$ git commit -am 'added a new footer [issue 53]'
$ git push
```

## git merge Sprint into master (Easy Way)
```terminal
$ git checkout Sprint-#1
$ git merge-into master
    Switched to branch 'master'
    Your branch is up-to-date with 'origin/master'.
    Updating 9fde751..e62edfa
    Fast-forward
    234 | 0
    1 file changed, 0 insertions(+), 0 deletions(-)
    create mode 100644 234
    Switched to branch 'Sprint-#1'
```
