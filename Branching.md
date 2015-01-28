# Sprint workflow

```
For each sprint
    Create sprint branch off of development branch
    For each story
        Create a story branch off of sprint branch
        Work on story
        Squash story branch
        Rebase story onto sprint branch
        Squash story branch
        Merge story into sprint (fast-forward only)
    Update development branch from upstream
    Create integration branch off of development branch
    For each story
        Rebase story on integration branch
        Merge story into integration branch (fast-forward only)
    Rebase sprint branch on development branch
    For each story
        Rebase story branch off of sprint branch
        Squash story branch
        Merge story into integration branch
    For each commit on integration branch
        Post patch to bugzilla
```