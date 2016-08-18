[https://gist.github.com/piscisaureus/3342247](https://gist.github.com/piscisaureus/3342247)
### Test a Pull Request
* List all branches
  * Results: `574ff...b79d refs/pull/19/head`
* Fetch a **P**ull **R**equest
* Checkout Files
```terminal
$ git pull
$ git ls-remote
   7c77cac00be703161ac74c5195575c3c2586c789	HEAD
   6e2ae423632242cebde7ace64766d6497286a43e	refs/heads/Sprint-#1
   fb7dde6bfc14efa6c8bcc5d26cd7426c45c40ed9	refs/heads/Sprint-#2
   7c77cac00be703161ac74c5195575c3c2586c789	refs/heads/master
   c9cc0fc8280950d707d3059427257679d34b3307	refs/pull/1/head

$ git fetch origin pull/1/head:pr-1
$ git checkout pr-1
```

### Done Testing
* Switch back to master
* Delete PR branch
```terminal
$ git checkout master
$ git branch -d pr/19
```

## Interesting Commands (git global config needed for these)
```terminal
$ git pr
$ git pr list closed # not shown by default
$ git pr show 7      # also includes comments
$ git pr patch 7     # can be piped to colordiff if you like colors
$ git pr checkout 7  # create upstream tracking branch pr/7
$ git pr help

$ git pr login       # Get access token for commands below
$ git pr close 7
$ git pr open 7
$ git pr comment 7
```