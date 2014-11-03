How to update your fork:
```
// Sets the server that we want to synchronize. 
// You only have to do this one time.
git remote add upstream https://github.com/GameEngineKoblenz/GeKo.git

// fetches the changes
git fetch upstream

// integrates the changes in your local repository
git rebase upstream/master

// optional: upload the changes to your forked repository.
// Your forked repository is now in snyc.
git push origin master
```