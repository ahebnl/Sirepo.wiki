# git-Usage-for-Sirepo-Dev
## Build the Environment 
Add my own remote (after clone from radiasoft/sirepo):

    $ git remote add ahebnl https://github.com/ahebnl/sirepo.git

Update the remote branch info (no local files are changed/touched):

    $ git fetch ahebnl


    remote: Enumerating objects: 600, done.
    remote: Counting objects: 100% (600/600), done.
    remote: Total 683 (delta 600), reused 600 (delta 600), pack-reused 83
    Receiving objects: 100% (683/683), 412.00 KiB | 0 bytes/s, done.
    Resolving deltas: 100% (603/603), completed with 128 local objects.
    From https://github.com/ahebnl/sirepo
    * [new branch]      ahe-master -> ahebnl/ahe-master
    * [new branch]      degcoh     -> ahebnl/degcoh
    * [new branch]      master     -> ahebnl/master

If not done before, checkout my remote master as local branch `ab-master`, I can not use 'master', because it means 'origin/master', this 'ab-master' has upstream ahebnl/master (make the push command later easy) 

    git checkout -b ab-master ahebnl/master
    git branch --set-upstream-to ahebnl/master
    git config push.default upstream

## Daily Development (01)

For a new feature, I want a new branch: start a new branch 'newdev'

    $ git checkout -b newdev ahebnl/master

    > Branch newdev set up to track remote branch master from ahebnl.
    > Switched to a new branch 'newdev'

After the development is done, let's merge with master and update master. 

If I want this 'local branch' on github, I will push the 'newdev' to remove as 'newdev', as `git push <REMOTENAME> <LOCALBRANCHNAME>:<REMOTEBRANCHNAME>`

	$ git push ahebnl newdev:newdev
	$ git push ahebnl ab-master:master

Otherwise checkout ab-master and merge with newdev

    $ git checkout ab-master
    $ git merge newdev

Since we have ab-master's upstream set as ahebnl/master, and the `push.default=upstream`, this simple push will push local `ab-master` to `ahebnl/master`.

    $ git push   
    $ git branch -d newdev
    
## Daily Development (02) 
    $ pyenv virtualenvs
    $ pyenv shell py3
    $ pip install flask_mail


## Reference

git push
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

push.default
           Defines the action git push should take if no refspec is given on the command line, no refspec is configured in the remote, and no refspec is implied
           by any of the options given on the command line. Possible values are:

           ·   nothing - do not push anything.

           ·   matching - push all branches having the same name in both ends. This is for those who prepare all the branches into a publishable shape and then
               push them out with a single command. It is not appropriate for pushing into a repository shared by multiple users, since locally stalled branches
               will attempt a non-fast forward push if other users updated the branch.

               This is currently the default, but Git 2.0 will change the default to simple.

           ·   upstream - push the current branch to its upstream branch (tracking is a deprecated synonym for this). With this, git push will update the same
               remote ref as the one which is merged by git pull, making push and pull symmetrical. See "branch.<name>.merge" for how to configure the upstream
               branch.

           ·   simple - like upstream, but refuses to push if the upstream branch’s name is different from the local one. This is the safest option and is
               well-suited for beginners. It will become the default in Git 2.0.

           ·   current - push the current branch to a branch of the same name.

           The simple, current and upstream modes are for those who want to push out a single branch after finishing work, even when the other branches are not
           yet ready to be pushed out. If you are working with other people to push into the same shared repository, you would want to use one of these.

