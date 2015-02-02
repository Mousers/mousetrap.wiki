As a team works on a story, they are constantly testing their work. However, other teams are working on other stories in parallel. How does one team know if their work is compatible with another teams work?

Each team needs to regularly integrate their work with the other team's work to see if they are compatible, and fix their work if not. To make this possible, we keep a shared `integration` branch that has all stories that are considered done thus far for the current sprint. This integration branch is based on the current development branch and was created like this:

```
git checkout gnome3-wip
git checkout -b integration
git push -u origin integration
```
(2/2/2015 Our current integration branch contains changes to integrate with Travis-CI; once these are committed upstream then the above will be accurate. Right now, the above is only "conceptually" true.)

Now that we have an integration branch, we use it in two ways:

1. We make pull requests into it from story branches. Now, each time we push up a new commit, Travis-CI will test our story branch against the integration branch. However, the results of this test are only as good as the automated tests we implement in MouseTrap. And this kind of test is never a substitute for a local test (see next).
2. We can perform a local test against this same integration branch. Unlike the automated Travis-CI test, we can also merge in other story branches that have not yet been merged into the integration branch; we can inspect merge conflicts, and we can perform manual tests that have not yet been automated.

The first case is covered on the [[Git page|Git]]. The second case is shown below.

```
git checkout integration            # get the remote integration branch
git merge issue#2 issue#3 issue#4   # merge your story with any number of other stories
# inspect and test
git branch -D integration           # throw away local integration branch; don't worry the remote is safe and secure
```

Be sure not to fix code on the integration branch. You should always fix it in your story branch. That's why we throw away the local copy of the integration branch.

Also, never merge the integration branch into a story branch. If you do, that story branch will have changes from other stories in it. Ick.