
## Fork the project

Fork from the hyperledger/cello project, as your own project.

And clone it to local:

```bash
$ git clone git@github.com:<GITHUB_USER>/cello.git
```

Now you will be on the master branch of your repo.

## Config the repo

Enter the repo and setup the official repo as the upstream

```bash
$ cd cello
$ git remote add upstream https://github.com/hyperledger/cello.git
```

## Contribute code

Checkout a new feature branch, commit the code change and push to your repo.

```bash
$ git fetch upstream master && git rebase FETCH_HEAD && git push -f origin
$ git checkout -b fix_bug
$ # do the code change at fix_bug branch
$ git commit -a -s
$ git push --set-upstream origin fix_bug
```

## Create a pull request

Open your project repo at github, and create a pull request from the new `fix_bug` branch back to the official Cello project.

If you want to create the pull request via CLI, you can use the [hub](https://hub.github.com/) tool at the `fix_bug` branch.

```bash
$ brew install hub
$ hub pull-request
```

Optionally.

This document uses a tool and seems to me made the process extremely simple and all in command line.

https://julien.danjou.info/git-pull-request-command-line-tool/