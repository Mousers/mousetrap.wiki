## Create new story branch and PR

Preconditions:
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