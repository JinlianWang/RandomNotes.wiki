This code snip covers how to merge a pull request from development branch to master branch. 

#####Step 1: From your project repository, bring in the changes and test.

```
git fetch origin
git checkout -b development origin/development
git merge master
```

#####Step 2: Merge the changes and update on GitHub.

```
git checkout master
git merge --no-ff development
git push origin master
```