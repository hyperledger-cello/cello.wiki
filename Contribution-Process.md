## [Install and configure Git](https://confluence.atlassian.com/get-started-with-bitbucket/install-and-set-up-git-860009658.html)

On Linux, you can use

```bash
sudo apt-get update
sudo apt-get install git -y
# Configure the username, replace First Last:
git config --global user.name "First Last"
#Configure the email, replace example@example.com:
git config --global user.email "example@example.com"
```

## [Install hub](https://github.com/github/hub#installation)

On macOS, you can use 

```bash
$ brew install hub
```

On Linux, you can use

```
sudo snap install hub --classic
```

`hub` requires `git`, and can replace its commands for most cases.
 
## Clone and Fork the project

```bash
$ hub clone https://github.com/hyperledger-cello/cello.git
$ cd cello
$ hub fork --remote-name=origin
$ git branch main --set-upstream-to origin/main
```

If ask for the github password, provide the access token as password. Now there will be a `cello` repo under your own github account.

Check the .git/config file, there will be two remotes:

* `origin`: Your own repo, and the `main` branch will track it;
* `upstream`: The official `hyperledger-cello/cello` repo.

You only need to do this forking once.

## Contribute code

Sync your repo with the official one. 

Checkout a new feature branch, commit the code change and push to your repo. Suppose your issue number is `xxx`.

```bash
$ git fetch upstream main && git rebase FETCH_HEAD && git push -f origin
$ hub checkout -b issue-xxx
$ # do the code change at fix_bug branch
$ hub commit -a -s
$ make check # checking code format
$ hub push --set-upstream origin issue-xxx
```

Commit message policy

```
[#issue-no] Short Title

Detailed Commit Message

Close #issue-no
```

And if you want to auto close related issue, can see the [closing-issues-using-keywords](https://help.github.com/en/github/managing-your-work-on-github/closing-issues-using-keywords).

## Create a pull request

```bash
$ hub pull-request [-b upstream:main] [-r <REVIEWERS> ]
```

After review an approved, you can delete the issue branch.

```bash
$ git fetch upstream main && git rebase FETCH_HEAD && git push -f origin
$ git push -d origin issue-xxx
$ git branch -d issue-xxx
```