## Install [hub](https://hub.github.com/) tool in your environment, once you have hub tool installed, you can use hub command anywhere you use git command since hub is a wrapper to git. hub requires git to be present in your system, so do not remove git.
 
## Clone and Fork the project

And clone it to local:

```bash
$ hub clone https://github.com/litong01/cello.git
$ cd cello
$ hub fork
```
When you do hub fork, it will ask for your github user id and password, you will need to
provide your access token as password, your real password will not work.

After this is done, you should see a new repo named cello in your own github account.

Now you will be on the master branch of your repo.

## Contribute code

Checkout a new feature branch, commit the code change and push to your repo.

```bash
$ hub checkout -b fix_bug
$ # do the code change at fix_bug branch
$ hub commit -a -s
$ hub push --set-upstream origin fix_bug
```

## Create a pull request
```bash
$ hub pull-request
```

If you want to create the pull request via CLI, you can use the tool at the `fix_bug` branch.

Optionally.

This document uses a tool and seems to me made the process extremely simple and all in command line.

https://julien.danjou.info/git-pull-request-command-line-tool/