# End of Line Errors
Ideally take care of this on your global settings. Don't rely on this repo

## Global settings 
for line endings (Windows, Linux, Unix)
```terminal
git config core.autocrlf
```

### For OS X specific
```terminal
git config --global core.autocrlf input
```

## EOL Reset
This is for normalizing all the line endings
```terminal
git rm --cached -r .
git reset --hard
git pull
```

[More Info](https://help.github.com/articles/dealing-with-line-endings/)

## Switching Branches error / 'Detached HEAD' state
Request to specify Git pull <remote> <branch>
```terminal
git fetch
git checkout Sprint-#1
git pull
```
