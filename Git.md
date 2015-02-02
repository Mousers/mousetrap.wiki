## Create new story branch and PR

Assumptions
- `gnome3-wip` is the upstream development branch
- `issue#2` is the story branch we want to create
- There is a story ticket in the issue tracker whose number is 2 (note this matches the branch number)

```
git checkout gnome3-wip
git checkout -b issue#2
git commit --allow-empty -m'empty commit'
git push -u origin issue#2
```
Now go to github and create pull request (see [Using pull requests](https://help.github.com/articles/using-pull-requests/)).

When you create a new story branch whose name contains the issue number in it (e.g., #2), waffle.io automatically moves the corresponding ticket to the in-progress column. When you create a PR against that same branch, waffle.io automatically moves the corresponding tickets (there are two: the original and the PR) to needs review. How cool is that!

## Cloning repository for the first time

This only needs to be done once.

```
git clone git@github.com:Mousers/mousetrap.git
```

## Standard work day

```
git checkout issue#2
git pull --rebase
# do some work
git add .
git commit -v
git pull --rebase
git push
```

## Preparing a squashed branch

```
git checkout issue#2
git pull --rebase
git checkout -b issue#2-squashed
git rebase -i gnome3-wip
git push -u issue#2-squashed
```