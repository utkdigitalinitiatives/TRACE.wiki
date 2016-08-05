### Test a submitted Pull Request
* List all branches including **P**ull **R**equest
  * Results will look like `574ff...b79d refs/pull/19/head`
* Fetch the files for the **P**ull **R**equest
* Checkout Files
```terminal
git ls-remote
git fetch origin pull/19/head:pr-19
git checkout pr/19
```

### Done Testing
* Switch back to master
* Delete PR banch
```terminal
git checkout master
git branch -d pr/19
```