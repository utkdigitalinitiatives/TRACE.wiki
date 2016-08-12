# End of Line Errors
Ideally take care of this on your global settings. Don't rely on this repo

## Global settings 
Run this to set global (Windows, Linux, Unix)
```terminal
$ git config --global core.autocrlf
```

### For OS X specific
```terminal
$ git config --global core.autocrlf input
```

## EOL Reset for the repo
This is for normalizing all the line endings if the error occurred before the global was set.
```terminal
$ git rm --cached -r .
$ git reset --hard
$ git pull
```

[More Info](https://help.github.com/articles/dealing-with-line-endings/)

## Switching Branches error / 'Detached HEAD' state
Request to specify Git pull <remote> <branch>
```terminal
$ git fetch
$ git checkout Sprint-#1
$ git pull
```
