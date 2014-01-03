# Update from upstream
    git clone https://github.com/stepping-stone/rsync.git
    cd rsync
    git remote add upstream git://git.samba.org/rsync.git
    git fetch upstream
    git rebase upstream/master
    git push