You can checkout a single pull request reference by doing :

```
# replace $PR with the pull request number
git fetch origin +refs/pull/$PR/merge
git checkout FETCH_HEAD
```
Copied from [here](https://github.com/genome/docs/wiki/How-do-I-%60git-checkout%60-a-pull-request%3F)

Just as a note for remind me