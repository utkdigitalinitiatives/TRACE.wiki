### Procedure
**Normal**
* Submit a Pull Request and fill out the Pull Request Submission Questions
* 2 people not involved in creating new code found in the pull request
* Comment on the Pull Request that either the test passed or failed
* The 2nd person to comment the test passed is responsible for Merging the request at the same time.

**During a Sprint**
* Switch to Branch
* Save directly to branch (Not a Pull Request)
* Merging to Head requires a Pull Request

___
[https://gist.github.com/piscisaureus/3342247](https://gist.github.com/piscisaureus/3342247)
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