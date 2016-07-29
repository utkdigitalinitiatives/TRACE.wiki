# Switch to Sprint

Get a list of branches for this repo (also known as **remote branches**)
```terminal
git git branch -r
>  origin/HEAD -> origin/master
>  origin/Sprint-#1
>  origin/Sprint-#2
>  origin/master
```

Now switch to the **Sprint** branch "*origin/Sprint-#1*" and discards all changes to files not found in this branch or files not already associated with this branch.
```terminal
git checkout -b origin/Sprint-#1
git fetch
git clean -dfx
git checkout .
```
> Make your changes to the repo and commit as normal
```terminal
git commit -a -m 'added a new footer [issue 53]'
git push
```