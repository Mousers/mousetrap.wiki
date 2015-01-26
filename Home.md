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
