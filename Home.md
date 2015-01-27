# Issue tracker

___The issue tracker in this project is solely for project management. All bugs and feature requests should be made to https://bugzilla.gnome.org/ .___

# Overview of process

* We use scrum.
* The GitHub issue tracker is our backlog and sprint board; we use waffle.io to visualize it; issues are sometimes also called cards, stories, themes, or epics.
* Multiple teams use the same sprint board; team labels are used to distinguish between teams.
* Number labels are used to size issues (1, 2, 3, 5, 8, 13, 20, 40, 100).
* Large stories become themes or epics, and are broken into smaller stories.
* We use milestones to track epics (a collection of related stories whose value to the client is only realized when all are done; highly dependent; e.g., port to python 3; may span multiple sprints)
* We use theme labels to track themes (a collection of related stories whose value to the client may be delivered incrementally; the related stories are loosely connected; e.g., improve performance; may span multiple sprints)

# Starting a sprint branch

Each sprint takes place in a separate branch. We start sprints like this (assuming new sprint is `sprint2`):

```bash
git clone git@github.com:Mousers/mousetrap.git mousetrap_temp    # clone a fresh repository
cd mousetrap_temp             # Get into the fresh repository
git checkout gnome3-wip       # Start on gnome3-wip, the upstream development branch
git pull origin gnome3-wip    # Make sure it's up to date
git checkout -b sprint2       # Create a new branch, sprint2, and check it out
git push -u origin sprint2    # Publish sprint2
cd ..                         # Return to parent directory
rm -rf mousetrap_temp         # Delete the repository
```
You don't have to use a clean repository. But I like to. It ensures that I'm in a known state.

# Ending a sprint branch

When we are done with a sprint, its branch will have one commit per story. It might be counter intuitive, but we don't ever merge sprint branches back into the development branch: currently `gnome3-wip`. The reason is that `gnome3-wip` is controlled by upstream (git://git.gnome.org/mousetrap). What gets into it and what doesn't is up to the MosueTrap maintainers. To upstream our code, we post patches from our sprint branches to bugzilla.gnome.org.

# Updating from upstream

This should happen at 2 times:

1. Near the end of a sprint, when story branches have stabilized
2. Between sprints

In both cases, there should be no uncommitted/unpublished changes in local repositories. In fact, for simplicity, you'll clone a clean repository (and can delete the old if you are confident you have no uncommitted/unpublished changes).

First, we update this shared repository as follows:

```bash
git clone git@github.com:Mousers/mousetrap.git mousetrap_temp
cd mousetrap_temp
git checkout gnome3-wip
git pull --ff-only https://github.com/GNOME/mousetrap.git gnome3-wip
git push origin gnome3-wip
cd ..
rm -rf mousetrap_temp
```
If this is a mid-sprint update, the sprint and story

Notice we are pulling from github.com/GNOME/mousetrap.git. This is a mirror of git.gnome.org/mousetrap.

# Working on issues

* Don't do any work unless there is an issue in the tracker for that work.
* If something needs to be done, and there isn't an issue in the issue tracker for it, create one before you begin.
* Before working on an issue, you must be assigned to the issue (assign yourself if need be).
* Multiple team members may be assigned to the same issue if they are collaborating on the same issue.

# Setting up your local repository

1. Clone the repository
2. Checkout the development branch (currently gnome3-wip)

# Working on code

1. Each sprint we'll use a sprint branch (e.g., `sp2`)
2. Create and publish a branch for each story (e.g., `sp2_12` where 12 is the issue number on waffle.io)
3. Work on story branch until your team is satisfied, pushing code as you go.
4. Squash branch to a single commit
5. Within your team, for each story in sprint
    1. Create a branch for a story (e.g., `sp2g1_12` where 12 is the issue number on waffle.io).
    2. Work on that story until your team is done with it. Keep pushing your code to the remote repository.
    3. Integrate changes from sprint branch (other group may have updated it); more coding; more testing
    4. Repeat 2-3 until "done"
    5. Squash branch to 1 commit (spend time to make a good commit message; include all authors in commit message)
    6. Possibly 3, 4, and 5 again
    7. Merge story branch into sprint branch
    8. Grab patch for story commit and post it to bugzilla ticket

# Other resources
* http://blog.kevinbrown.in/
* http://stoney-jackson.blogspot.com/
