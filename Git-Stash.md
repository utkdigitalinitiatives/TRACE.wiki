## Start Fresh
```terminal
$ git stash --all
$ git pull
```

## Quick 
```terminal
$ git stash
$ git pull
```

## Save your stuff
```terminal
$ git stash save "Prep work for test not yet ready" --all
$ git reset --hard
```
* Note: --all is the same as running --include-untracked && git clean

## Show Stashes
```terminal
$ git stash list
$ git stash show -p stash@{0}
```

## Restore Stashes
```terminal
$ git stash pop stash@{0}
```

## Remove Stashes
```terminal
$ git stash drop stash@{0} --quiet  # Drops one stash
$ git stash clear                   # Removes all stashes
```
* Note: Treat this as a cannot undo!! More info [Git-stash](https://git-scm.com/docs/git-stash)
