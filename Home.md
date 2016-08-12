![Merge ](https://enterprise.github.com/assets/home/integrations-graphic-751d7041ec159aad4acdf01d30a0685a6be2cf2b76eb2390d69f90e4ff5c67a7.svg)

## Switch to Sprint

Get a list of branches for this repo (also known as **remote branches**)
```terminal
$ git branch -r
   origin/HEAD -> origin/master
   origin/Sprint-#1
   origin/Sprint-#2
   origin/master
```

Now switch to the **Sprint** branch "*origin/Sprint-#1*" and discards all changes to files not found in this branch or files not already associated with this branch.
```terminal
$ git checkout -t origin/Sprint-#1
$ git pull
```

---
## Commit changes & push updates to Github
```terminal
$ git commit -a -m 'added a new footer [issue 53]'
$ git push
```

---
## Master merging changes from Sprint
(Adding **[--no-ff](https://git-scm.com/docs/git-merge#_fast_forward_merge) [--no-commit](https://git-scm.com/docs/git-merge#_options)** for testing, omit when ready to merge)
```terminal
$ git checkout Sprint-#1
$ git pull
$ git checkout master
$ git pull
$ git merge --no-ff --no-commit origin/Sprint-#1
$ git status
$ git commit -a -m 'merge Sprint-#1 branch'
$ git push
```

## Start Fresh
```terminal
$ git reset --hard
$ git pull
```
_Note: This will remove any files/changes you haven't committed and **Push**ed to the repo._

## Start fresh (Put my stuff back!)
```terminal
$ git stash
$ git pull
$ git stash pop
```