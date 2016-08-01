## Switch to Sprint

Get a list of branches for this repo (also known as **remote branches**)
```terminal
git branch -r
>  origin/HEAD -> origin/master
>  origin/Sprint-#1
>  origin/Sprint-#2
>  origin/master
```

Now switch to the **Sprint** branch "*origin/Sprint-#1*" and discards all changes to files not found in this branch or files not already associated with this branch.
```terminal
git checkout -t origin/Sprint-#1
git pull
```
---
> Make your changes to the repo and commit as normal
```terminal
git commit -a -m 'added a new footer [issue 53]'
git push
```

---
## Merging Sprint to master
(Adding **--no-ff --no-commit** for testing, omit when ready to merge)
```terminal
git checkout Sprint-#1
git pull
git checkout master
git pull
git merge --no-ff --no-commit origin/Sprint-#1
git status
git commit -m 'merge Sprint-#1 branch'
git push
```

