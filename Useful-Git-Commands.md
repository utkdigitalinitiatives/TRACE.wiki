## You can check your Git configuration using commands like these:
```terminal
# show all git configurations
$ git config --list

# show a specific key
$ git config user.name

# clone a repository with recursive links (for example: TRACE/build @ 6bce086)
$ git clone --recursive https://github.com/utkdigitalinitiatives/TRACE

# show all settings influencing this repo
$ git info
```

## git summary
```terminal
$ git summary
    project  : TRACE
    repo age : 6 weeks
    active   : 6 days
    commits  : 37
    files    : 9
    authors  :
      17	pc37utn              45.9%
       7	Don Richards         18.9%
       7	bridger              18.9%
       4	Bridger Dyson-Smith  10.8%
       2	cdeaneGit            5.4%
```

## git line-summary
```terminal
$ git line-summary
    project  : TRACE
    lines    :      335
    authors  :
     202 bridger               60.3%
      69 Don Richards          20.6%
      34 pc37utn               10.1%
      15 cdeaneGit             4.5%
       8 Not Committed Yet     2.4%
       7 Bridger Dyson-Smith   2.1%
```

## git effort
```terminal
$ git effort
   path                                          commits    active days
   .gitattributes............................... 1           1
   Vagrantfile.................................. 6           2
   README.md.................................... 6           3
   .gitignore................................... 3           2
   configs/islandora-module-list-sans-tuque.txt. 3           1
   configs/variables............................ 1           1
   scripts/modules.sh........................... 14          5
   scripts/libraries.sh......................... 1           1
   scripts/post.sh.............................. 1           1

   path                                          commits    active days
   scripts/modules.sh........................... 14          5
   Vagrantfile.................................. 6           2
   README.md.................................... 6           3
   configs/islandora-module-list-sans-tuque.txt. 3           1
   .gitignore................................... 3           2
   scripts/post.sh.............................. 1           1
   scripts/libraries.sh......................... 1           1
   configs/variables............................ 1           1
   .gitattributes............................... 1           1
```

## git commits-since yesterday
```terminal
$ git commits-since yesterday
    ... changes since yesterday
    Don Richards - Fixed readme
```

## git count
```terminal
$ git count
    total 855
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

## Merging Sprint into master (Hard Way)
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



## git alias
```terminal
$ git alias
    a = add --all
    ac = apply --check
    ai = add -i
    ama = am --abort
    ....
```

##archive-file
```terminal
$ git archive-file
   Building archive on branch "master"
   Saved to "gulp.v3.9.0-36-g47cb6b0.zip" ( 60K)
```

## reset-file
```terminal
$ git reset-file README.md HEAD^
    Reset 'README.md' to HEAD^
```

## Show Branches (ALL OF THEM!)
```terminal
$ git show-branch
    ! [Sprint-#1] merge master into Sprint-#1 branch
     ! [Sprint-#2] remove islandora_entities and islandora_entities_csv from modules.sh [TRAC-68]
      * [Sprint-#3] add advisor-role script to custom_scripts [TRAC-76]
       ! [master] Merge remote-tracking branch 'origin/Sprint-#2'
----
  *  [Sprint-#3] add advisor-role script to custom_scripts [TRAC-76]
  *  [Sprint-#3^] add provision changes
  -- [master] Merge remote-tracking branch 'origin/Sprint-#2'
 +*+ [Sprint-#2] remove islandora_entities and islandora_entities_csv from modules.sh [TRAC-68]
...
```

## Apply a Patch 
```terminal
$ git apply -v path/file.patch
$ git apply -v --index path/file.patch          # --index setting to track modified files
$ patch -p1 < path/file.patch                   # Same but without using git

/site/all/modules/myModule $ patch < file.patch # Patches locally to this module 
```

## Reverse a Patch
```terminal
$ git apply -R path/file.patch
$ patch -p1 -R < path/file.patch                 # Same but without using git
```