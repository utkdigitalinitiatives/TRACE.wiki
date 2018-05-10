[https://gist.github.com/piscisaureus/3342247](https://gist.github.com/piscisaureus/3342247)
### Test a Pull Request
* List all branches
  * Results: `574ff...b79d refs/pull/19/head`
* Fetch a **P**ull **R**equest
* Checkout Files
```bash
$ git pull
$ git ls-remote
   7c77cac00be703161ac74c5195575c3c2586c789	HEAD
   6e2ae423632242cebde7ace64766d6497286a43e	refs/heads/Sprint-#1
   fb7dde6bfc14efa6c8bcc5d26cd7426c45c40ed9	refs/heads/Sprint-#2
   7c77cac00be703161ac74c5195575c3c2586c789	refs/heads/master
   c9cc0fc8280950d707d3059427257679d34b3307	refs/pull/1/head

$ git fetch origin pull/1/head:pr-1
$ git checkout pr-1

# One liner version of the 2 lines above. Replace 999 with your pull request #
$ pr=999 && git fetch origin pull/$pr/head:pr-$pr && git checkout pr-$pr
```

#### Troubleshooting
```bash
# If this error
 - error: Your local changes to the following files would be overwritten by checkout
# WARNING this will cause you to lose all changes - gone:
$ git reset --hard HEAD~
```

### Done Testing
* Switch back to master
* Delete PR branch
```terminal
$ git checkout master
$ git branch -d pr/19
```

### Write a Pull Request
* Include the JIRA ticket so the work of testing can be logged.
* Include which Repository(branch) contains your changes.
* Reread the instructions above about **Test a Pull Request**
 
   - &gt;&gt; git ls-remote
   - &gt;&gt; git pull
   - &gt;&gt; git ls-remote

   - 7c77cac00be703161ac74c5195575c3c2586c789	HEAD
   - 6e2ae423632242cebde7ace64766d6497286a43e	refs/heads/Sprint-#1
   - fb7dde6bfc14efa6c8bcc5d26cd7426c45c40ed9	refs/heads/Sprint-#2
   - 7c77cac00be703161ac74c5195575c3c2586c789	refs/heads/master
   - c9cc0fc8280950d707d3059427257679d34b3307	refs/pull/1/head

   - &gt;&gt; git fetch origin pull/1/head:pr-1
   - &gt;&gt; git checkout pr-1
 
* Reread the instructions about **Done Testing**

* Follow all the directions in the Pull Request Form.