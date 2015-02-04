# Issue tracker

___The issue tracker in this project is solely for project management. All bugs and feature requests should be made to https://bugzilla.gnome.org/ .___

# Overview

- We use scrum.
- The GitHub issue tracker is our backlog and sprint board; we use waffle.io to visualize it; tickets in our system represent stories and tasks
- Story issues must link to a bugzilla ticket
- When work begins on a story, we add a link from the bugzilla ticket to the story ticket
- Multiple teams use the same sprint board; team labels are used to distinguish between teams.
- Number labels are used to size issues (1, 2, 3, 5, 8, 13, 20, 40, 100).
- Large stories become themes or epics, and are broken into smaller stories; epics become milestones, and themes become a label; see [Stories vs Themes vs Epics](https://www.scrumalliance.org/community/articles/2014/march/stories-versus-themes-versus-epics)

# Sprint overview

- Before each sprint
  - Product owner (PO) prioritizes stories in `Backlog`
  - Teams size stories
  - Teams select stories for sprint, moving them to `Sprint Backlog`
  - Teams create task tickets for sprint, adding them to `Task Backlog`
- During sprint, for each story
  - Team members (TMs) create a story branch and pull request (PR)
  - TMs create a link from bugzilla ticket to PR
  - TMs add more task tickets to `Task Backlog` as needed
  - TMs add more story tickets to `Backlog` as needed
  - TMs assign themselves tasks and move task tickets to `Tasks in Progress` before working on task
  - TMs move task ticket to `Needs Review by Team` when they are ready for someone to review work
  - TMs review tasks in `Needs Review by Team` and move them to `Tasks in Progress` or to `Needs Squashing`
  - TMs create a squash branch and squash the story into one commit, create patch, post patch to bugzilla ticket, and move ticket to `Team Done`
  - TMs celebrate!
- At the end of the sprint
  - PO declares what's done by moving stories to `PO Approved`
  - PO moves unfinished stories to backlog and re-prioritizes
  - TMs close and/or delete task tickets, or convert into stories tickets and move them to backlog
  - TMs create bugzilla tickets for each new story in backlog and link stories to bugzilla tickets

# Other resources
* http://blog.kevinbrown.in/
* http://stoney-jackson.blogspot.com/