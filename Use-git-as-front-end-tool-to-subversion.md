Cited from [Effectively Using Git With Subversion](http://viget.com/extend/effectively-using-git-with-subversion):

1. Clone SVN into Git: `git svn clone -s http://example.com/my_subversion_repo local_dir`. Note: if the remote subversion are not standard layout, do not use `-s` flag. 

2. Add Git Ignore: `git svn show-ignore >> .git/info/exclude`

3. Rebase before push to SVN: `git svn rebase`

4. Push to SVN: `git svn dcommit`

You can also use SourceTree to check out Subversion repo and treat it as a Git repo locally. Follow the same process of checking out a Git repo, you can check out a Subversion repo and treat it locally as Git repo. Follow the Git process to make change and commit locally and use Push menu to push it to Subversion as exactly the same as if the remote repo is Git-based. 

Note: for Maverick, there is some bug about Subversion/Ruby according to this [article](http://blog.victorquinn.com/fix-git-svn-in-mountain-lion). Follow the steps to fix it and source tree would work fine. 