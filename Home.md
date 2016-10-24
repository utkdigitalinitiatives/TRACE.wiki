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
$ git fetch
$ git branch -r
   origin/HEAD -> origin/master
   origin/Sprint-#1
   origin/Sprint-#2
   origin/master

  # Switch to the Sprint branch "origin/Sprint-#1" for the first time
$ git checkout -b Sprint-#1 origin/Sprint-#1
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

## Merge Sprint into master (Normal Way) NOT TESTED
```terminal
$ git checkout Sprint-#1
$ git fetch --all
$ git pull --rebase --ff origin master
$ git push origin Sprint-#3:master
```

## Merge Sprint into master (Advanced Way) NOT TESTED
```terminal
$ git checkout Sprint-#1
$ git fetch
$ git !sh -c 'git checkout master && git merge "$1" && git push' -
```
## Testing LDAP in the vagrant on your desktop
## (note: do not do this on staging as it does not have ssl to protect your login, the desktop version does not leave your desktop)

* login as admin
* enable the ldap users module
* logout of admin
* login as your netid ( this will put your netid user in the users list but not a role)
* logout
* login as admin and put your user in the role you want to test
* logout
* login as your netid
* ( to return to using the test users, you need to disable the ldap user module)
