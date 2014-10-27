Cited from [Effectively Using Git With Subversion](http://viget.com/extend/effectively-using-git-with-subversion) with some additions of my own experience: 

1. Clone SVN into Git: `git svn clone -s http://example.com/my_subversion_repo local_dir`. Note: if the remote subversion are not standard layout, do not use `-s` flag. 

2. Add Git Ignore: `git svn show-ignore >> .git/info/exclude`

3. Make all the changes necessary for your feature or bugs;

4. Clean up the commits and comments by "rebase children of ... interactively" in SourceTree or any other tool;

5. Rebase before push to SVN: `git svn rebase`. Usually by issuing git svn rebase, you will run into some conflict, at that time, you can use external merge tool to resolve the conflict. DiffMerge is a great merge tool which you can go and make change within the tool manually one by one and then save the changes. After all conflicts are resolved, you can use `git svn rebase --continue` to finish the merge (or if you run into another conflict, solve and save it and issue the same command to continue the rebase). Once the rebase is done, go to next step. 

6. Push to SVN: `git svn dcommit`

You can also use SourceTree to check out Subversion repo and treat it as a Git repo locally. Follow the same process of checking out a Git repo, you can check out a Subversion repo and treat it locally as Git repo. Follow the Git process to make change and commit locally and use Push menu to push it to Subversion as exactly the same as if the remote repo is Git-based. 

Note: For Maverick, there is some bug about Subversion/Ruby according to this [article](http://blog.victorquinn.com/fix-git-svn-in-mountain-lion). Follow the steps to fix it and source tree would work fine. 

Note: For Yosemite, I also run into some other problems (with error message like "Can't locate SVN/Core.pm in .....") that prevents me from committing or rebasing through SourceTree (though the command line works), I fixed it by following [this tip](https://confluence.atlassian.com/display/SOURCETREEKB/git-svn+problems+on+Mavericks), by changing the version from 5.16 to 5.18 though as the following commands:

```
sudo ln -s  /Applications/Xcode.app/Contents/Developer/Library/Perl/5.18/darwin-thread-multi-2level/SVN /System/Library/Perl/Extras/5.18/SVN
sudo ln -s /Applications/Xcode.app/Contents/Developer/Library/Perl/5.18/darwin-thread-multi-2level/auto/SVN/ /System/Library/Perl/Extras/5.18/auto/SVN
```