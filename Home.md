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

# Working on issues

* Don't do any work unless there is an issue in the tracker for that work.
* If something needs to be done, and there isn't an issue in the issue tracker for it, create one before you begin.
* Before working on an issue, you must be assigned to the issue (assign yourself if need be).
* Multiple team members may be assigned to the same issue if they are collaborating on the same issue.

# Setting up your local repository

1. Clone the repository
2. Checkout the development branch (currently gnome3-wip)

# Working on code

1. For each issue start on the development branch
2. Follow steps on [waffle.io FAQ](https://github.com/waffleio/waffle.io/wiki/Pull-Requests-&-Automatic-Work-Tracking) ... except that we will not merge our PRs (pull requests). Instead:
    1. After the review, squash your changes into a single commit, and push again.
    2. Create a patch from your PR
    3. Attach patch to bugzilla ticket
* Mark issue done in waffle.io

# Other resources
* http://blog.kevinbrown.in/
* http://stoney-jackson.blogspot.com/
