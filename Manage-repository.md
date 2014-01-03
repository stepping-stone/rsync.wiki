# Checkout

    git clone https://github.com/stepping-stone/rsync.git

# Update from upstream

## Add upstream if necessary

First check with

    git remote -v

whether _upstream_ is not already present.

If it is not:

    git remote add upstream git://git.samba.org/rsync.git

## Update

To update you have to fetch changes from upstream and rebase the master onto upstream.

    git fetch upstream
    git rebase upstream/master
    git push

Note: this may lead to diversion between your local master and the master on Github. This is intentional (at least for the master branch) since if there are patches on the master we always want to forward-port them when pulling from upstream such that upstream can easily pull them from us as soon as they are ready.