```
git clone git@github.com:pigoz/mplayer-svn.git
git svn init svn://svn.mplayerhq.hu/mplayer/trunk
```

now replace `.git/config` with the following:

```
[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
    logallrefupdates = true
[svn-remote "svn"]
    url = svn://svn.mplayerhq.hu/mplayer/trunk
    fetch = :refs/heads/master
[remote "origin"]
    url = git@github.com:pigoz/mplayer-svn.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```

Then

```
git svn rebase
git checkout -f // for some reason git-svn leaves stuff in the staging area
git push origin master
```        