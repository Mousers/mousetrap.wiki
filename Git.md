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
git pull --rebase       # ensure that we're up to date; resolve conflicts
# do some work
git add .               # stage work
git commit -v           # commit work
git pull --rebase       # ensure that we're up to date; resolve conflicts
git push                # publish work
```

Note: always use `--rebase` with `git pull`.

## Preparing a squashed branch

```
git checkout issue#2                     # ensure we're on the right branch
git pull --rebase                        # ensure we're up to date; resolve conflicts
git checkout -b issue#2-squashed         # create and checkout branch
git rebase -i gnome3-wip                 # rebase against upstream development branch
git push -u origin issue#2-squashed      # publish squashed branch
```

## Preparing a patch

The easy way is to navigate to the commit on GitHub, and append .patch to the URL. Save the patch. Rename it to something with the bugzilla ticket number. Post it to bugzilla. Done!


## Coping with mid-sprint, upstream changes

If the upstream development branch changes, we need to update our work based on those changes. First, we synchronize our upstream development branch to match the upstream repository.

```
git checkout gnome3-wip                                                # check out development branch to update
git pull --ff-only https://github.com/GNOME/mousetrap.git gnome3-wip   # update our branch
git push origin gnome3-wip                                             # push changes to our shared repo
```
The second line, with --ff-only, should work as long as no one has been committing to `gnome3-wip`. This should be the case. We do not change `gnome3-wip` directly. This is always a mirror of upstream. If this doesn't work, we have bigger problems. Call a professional!

Now all branches that were created off of `gnome3-wip` (i.e., all story branches) need to be rebased off of the new version of gnome3-wip.

```
git checkout gnome3-wip
git pull --ff-only               # --ff-only isn't necessary; but if it fails, you know you've done something wrong
git checkout issue#2
git pull --rebase                # make sure our local copy of issue#2 is up-to-date with remote version
git rebase gnome3-wip            # rebase issue#2 on the new version of gnome3-wip
git push --force origin issue#2  # the force is necessary because we are rewriting history
```

But now, all other local repositories need to be updated. The steps below that all local changes have already been committed.

```
git checkout issue#2
git fetch origin
git pull --rebase
```
