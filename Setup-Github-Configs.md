### Excludes/ignore & Attribute Files 
[Sample gitignore File](https://gist.github.com/DonRichards/b931d39d3ac1be6e2646251afba3f4dc)
[Sample gitattributes File](https://gist.github.com/DonRichards/ee23aec747bbcc9e2faeb1aa1135e984)
```text
WINDOWS: %USERPROFILE%/.gitignore
         %USERPROFILE%/.gitattributes

Linux: ~/.gitignore
       ~/.gitattributes
```

### Sample .gitconfig files
[Linux Version](https://gist.github.com/DonRichards/fa7f0c08fb07560e81a795b2ba0331d4) & [WINDOWS Version](https://gist.github.com/DonRichards/44f09900374435f132c0708d707022cf/)

### Shows where all of your config files are (global & by repo)
```terminal
git config --list --show-origin
```
### Edit Config file
```terminal
git config --global -e
```

### Difftools Example Apps([diffmerge](https://sourcegear.com/diffmerge), [kdiff3](http://kdiff3.sourceforge.net/), [vimdiff](https://gist.github.com/mattratleph/4026987) )
* Linux
```js
[difftool "kdiff3"]
    path = /usr/bin/kdiff3
    trustExitCode = false
[difftool]
    prompt = false
[diff]
    tool = kdiff3
[mergetool "kdiff3"]
    path = /usr/bin/kdiff3
    trustExitCode = false
[mergetool]
    keepBackup = false
[merge]
    tool = kdiff3
```
* WINDOWS
```
[difftool "kdiff3"]
    path = C:/Progra~1/KDiff3/kdiff3.exe
    trustExitCode = false  
[difftool]
    prompt = false 
[diff]
    tool = kdiff3 
[mergetool "kdiff3"]
    path = C:/Progra~1/KDiff3/kdiff3.exe
    trustExitCode = false 
[mergetool]
    keepBackup = false 
[merge]
    tool = kdiff3
```