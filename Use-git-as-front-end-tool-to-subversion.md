Cited from [Effectively Using Git With Subversion](http://viget.com/extend/effectively-using-git-with-subversion):

1. Clone SVN into Git: `git svn clone -s http://example.com/my_subversion_repo local_dir`

2. Add Git Ignore: `git svn show-ignore >> .git/info/exclude'

3. Rebase before push to SVN: `git svn rebase`

4. Push to SVN: `git svn dcommit`