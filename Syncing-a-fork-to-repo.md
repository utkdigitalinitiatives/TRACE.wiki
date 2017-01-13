# Syncing a fork to repo

## The Setup
### Fork a repo on the [website](https://github.com/utkdigitalinitiatives/TRACE/)
![Forking](https://cloud.githubusercontent.com/assets/2738244/21939110/4c77615a-d98c-11e6-941e-7202f43f1f88.png)<br/>
<br/>
### Click your user profile thumbnail
![Personal Icon](https://cloud.githubusercontent.com/assets/2738244/21939111/4c78d328-d98c-11e6-8b05-6be3d5d05f98.png)<br/>
<br/>
### During the fork process you'll see Github copy the repo to your account
![Copying](https://cloud.githubusercontent.com/assets/2738244/21939113/4c7f857e-d98c-11e6-834b-d5ffe512b192.png)<br/>
<br/>
### Now you'll see your copy of the repo. You'll need the URL to you repo. It'll be something like `https://github.com/YOUR_USER_NAME/REPO_NAME`<br/>
![004](https://cloud.githubusercontent.com/assets/2738244/21939112/4c7d0704-d98c-11e6-82c8-294b6041e691.png)<br/>
<br/>

### Open Terminal
```terminal
$ git remote -v
# List the current remotes
origin	https://github.com/DonRichards/TRACE (fetch)
origin	https://github.com/DonRichards/TRACE (push)

$ git remote add upstream https://github.com/utkdigitalinitiatives/TRACE.git
# Set a new remote

$ git remote -v
# Verify new remote
origin	https://github.com/DonRichards/TRACE (fetch)
origin	https://github.com/DonRichards/TRACE (push)
upstream	https://github.com/utkdigitalinitiatives/TRACE.git (fetch)
upstream	https://github.com/utkdigitalinitiatives/TRACE.git (push)
```
## Switch to the Current Branch (for example Sprint-#8)

```terminal
git checkout -b Sprint-#8 origin/Sprint-#8
```

## Syncing

There are two steps required to sync your repository with the upstream: first you must fetch from the remote, then you must merge the desired branch into your local branch.

## Fetching

Fetching from the remote repository will bring in its branches and their respective commits. These are stored in your local repository under special branches.

```
$ git fetch upstream
From https://github.com/utkdigitalinitiatives/TRACE
 * [new branch]      Sprint-#1  -> upstream/Sprint-#1
 * [new branch]      Sprint-#2  -> upstream/Sprint-#2
 * [new branch]      Sprint-#3  -> upstream/Sprint-#3
 * [new branch]      Sprint-#4  -> upstream/Sprint-#4
 * [new branch]      Sprint-#5  -> upstream/Sprint-#5
 * [new branch]      Sprint-#6  -> upstream/Sprint-#6
 * [new branch]      Sprint-#7  -> upstream/Sprint-#7
 * [new branch]      Sprint-#8  -> upstream/Sprint-#8
 * [new branch]      master     -> upstream/master
```
We now have the upstream's branches stored in a local branch, (Example: upstream/Sprint-#8)

## Merging

Now that we have fetched the upstream repository from https://github.com/utkdigitalinitiatives/TRACE into our local branch without losing our local changes.

```
$ git merge upstream/Sprint-#8
Updating HASH VALUES
```

Side Note: NOT IMPORTANT, just a little FYI! If your local branch didn't have any unique commits, git will instead perform a "fast-forward".

```
$ git merge upstream/master
Updating 34e91da..16c56ad
Fast-forward
```

## Edit & Test
Edit your files as you wish. When you're ready to commit make sure you first do the follow to check that your work hasn't created a new issue.

```terminal
$ vagrant destroy -f
$ vagrant up
```

If no errors commit, commit when you're ready. 

## Commit your changes (in a typical fashion) 
```terminal
$ git add .
$ git commit -am "shellcheck issue"
$ git push
...
To https://github.com/DonRichards/TRACE
   9c2d717..afdc7f8  Sprint-#8 -> Sprint-#8
```

## Pull Request
Go to your github repo page (example: `https://github.com/DonRichards/TRACE/`)<br/>
Make sure look for the correct branch and expected time for your push.<br/>
![Start a PR](https://cloud.githubusercontent.com/assets/2738244/21939916/f8ab1022-d98f-11e6-807a-33efc64eee6a.png)<br/>

Click "Compare & Pull Request" <br/>
![Compare and PR](https://cloud.githubusercontent.com/assets/2738244/21940023/5bebb1f0-d990-11e6-982d-bb0a9734dcb6.png)<br/>

NOTE: This list the "TO and FROM" in that order.<br/>
In the orange color box (LEFT BOX) is where the data is being merged into. In this case utkdigitalinitiatives/TRACE <br/>
In the blue box (RIGHT BOX) is where your data you've edited and would like to merge into the parent repo. In this case DonRichards/TRACE<br/>
![007](https://cloud.githubusercontent.com/assets/2738244/21940146/eb38f7e6-d990-11e6-97d5-0178ac5e471f.png)<br/>

Fill out the Pull Request (PR for short) and click "create pull request" <br/>

Now the PR is sent and waiting for review. 
![Waiting on Approval](https://cloud.githubusercontent.com/assets/2738244/21940279/9a316fda-d991-11e6-9cca-819d0dd58048.png)


