The examples below assume:

- `gnome3-wip` is the current, upstream, development branch
- `issue#2` is the story branch
- There is a story ticket in the issue tracker whose number is 2 that corresponds to the `issue#2` branch
- Before you begin any example, that your local repository does not have any uncommitted, unpublished changes

By naming your story branches `issue#n` where `n` is the ticket number of the corresponding story ticket in our issue tracker, waffle.io will automatically manage the ticket on the board. For example, when you first publish a story branch, waffle.io moves the corresponding ticket to the in-progress column. When you make a PR from the story branch, waffle.io moves the corresponding ticket to the needs-review column. How cool is that! See (https://github.com/waffleio/waffle.io/wiki/FAQs#autoworktracking)[https://github.com/waffleio/waffle.io/wiki/FAQs#autoworktracking] for details.

## Cloning repository for the first time

This only needs to be done once.

```
git clone git@github.com:Mousers/mousetrap.git
```


## Create new story branch and PR

```
git checkout gnome3-wip                    # always branch off of upstream, development branch
git checkout -b issue#2                    # create story branch
git commit --allow-empty -m'empty commit'  # make an empty commit so GitHub will let us make a PR immediately
git push -u origin issue#2                 # publish new story branch
```
Now go to github and create pull request into the current integration branch (see [Using pull requests](https://help.github.com/articles/using-pull-requests/)).

## Standard work day

Repeat the following for each small change.

```
git checkout issue#2    # ensure we're on the right branch
git pull --rebase       # ensure that we're up to date
# do some work
git add .               # stage work
git commit -v           # commit work
git pull --rebase       # ensure that we're up to date
git push                # publish work
```


## Preparing a squashed branch

```
git checkout issue#2              # ensure we're on the right branch
git pull --rebase                 # ensure we're up to date
git checkout -b issue#2-squashed  # create and checkout branch
git rebase -i gnome3-wip          # rebase against upstream development branch
git push -u issue#2-squashed      # publish squashed branch
```