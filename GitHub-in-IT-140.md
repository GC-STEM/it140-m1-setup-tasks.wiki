# GitHub in IT 140

IT 140 uses Git and GitHub as part of the programming workflow beginning with the Module Two Assignment.

You do not need previous GitHub experience. The course introduces the concepts gradually and provides the exact commands in the current activity README.

## Git and GitHub Are Different

**Git** is version-control software installed in the course IDE. Git can record changes to files in a local repository and keep a history of those changes.

**GitHub** is a web service that can store a remote copy of a Git repository and provide tools such as Actions, Issues, and Discussions.

A useful beginner model is:

> **Git manages repository history. GitHub stores and supports a remote copy of that repository.**

## How IT 140 Uses GitHub

IT 140 uses GitHub to provide:

- Public course repositories with assignment/project starter files and documentation
- Private personal repositories where students can store their own work
- GitHub Actions checks that provide formative technical feedback
- Issues for technical repository problems
- Discussions for repository-related questions

GitHub does **not** replace D2L Brightspace. Brightspace remains the system for assignment submission, grading, deadlines, and instructor feedback.

## The Three Related Copies for an Assignment or Project

Beginning in Module Two, an assignment or project normally involves three related copies.

### Public course repository

Example:

`GC-STEM/it140-m2-assignment`

This is the course-provided starting point. Students do not complete graded work directly in this public repository.

### Your personal private GitHub repository

The activity README tells you how to create a private repository in your own GitHub account from the current course repository.

This repository stores the commits you push to GitHub.

### Your local clone

The activity workflow also creates a local clone, normally below your course `Repos` folder.

This is the copy you open in VS Code and edit.

A useful model is:

> **Public course repository → personal private GitHub repository → local clone**

## Do Not Fork or Use This Template

GitHub may show **Fork** and **Use this template** buttons on public assignment and project repositories.

For IT 140 student work:

> **Do not select Fork or Use this template unless a current course instruction explicitly tells you to do so.**

The activity README provides the supported repository-creation workflow. Using a different GitHub path can interfere with later commands, troubleshooting, or automated checks.

## Create a Personal Repository Only Once

For Modules Two, Three, and Four, you create one personal repository for that assignment.

When you return later:

- Open the existing local clone if it is on your current device.
- If the personal GitHub repository exists but the local clone does not, clone the **existing personal repository**.
- Do not create another repository from the public course template simply because you changed computers.

The Projects repository is different in one important way: you create one personal `it140-projects` repository in Module Five and continue using that same repository in Modules Six and Seven.

## Save, Commit, and Push

These actions are related but different.

### Save

Saving writes your edits to the file on the device where you are working.

### Commit

A **commit** records selected changes in the local Git repository and creates a point in the repository history.

### Push

A **push** sends local commits to your personal GitHub repository.

A useful model is:

> **Edit → Save → Commit → Push**

The activity README contains the current tested commands and identifies which student-editable files should be included.

## Working on More Than One Device

Using one device for an assignment is simplest and helps avoid synchronization problems.

If you must switch devices:

1. Commit and push current work before leaving the first device.
2. Use the same personal repository on the second device.
3. Synchronize from GitHub before editing.
4. If Git reports a merge, history, or fast-forward problem, stop and use the current support guidance rather than trying random reset or merge commands.

## GitHub Actions Checks

Some IT 140 assignment and project repositories run **IT 140 Checks** after you push changes.

The checks differ by activity. They may look at Python syntax, provided tests, expected assignment files, or repository structure.

These checks are formative development feedback.

> **A green GitHub check is not a grade and does not submit your assignment.**

Use the current activity README for the check name and what it means.

## Keep Graded Work Private

The supported setup workflow creates personal assignment/project repositories as **private** repositories.

Keep graded work private unless current course policy or your instructor explicitly tells you to share it.

Do not post completed graded solutions in public GitHub Issues or Discussions.

## Issues and Discussions

Use **Issues** to report a specific technical problem with provided repository files, documentation, commands, or automated checks.

Use **Discussions** for repository-related questions that may help other students and do not require posting a completed graded solution.

Questions about grading, rubric interpretation, deadlines, or your individual submission belong with your instructor in D2L Brightspace.

## GitHub Education and Learning Resources

GitHub provides free documentation and beginner learning resources:

- GitHub Docs: https://docs.github.com/
- GitHub Skills: https://skills.github.com/
- GitHub CLI manual: https://cli.github.com/manual/

You do not need to complete outside GitHub training before beginning IT 140. Use these resources when you want additional background or practice.

## Where to Go Next

Return to the Module One GitHub account setup guide when you are ready to continue setup:

https://github.com/GC-STEM/it140-m1-setup-tasks/blob/main/github/README.md

For assignment and project repository concepts later in the course, also see:

https://github.com/GC-STEM/it140/wiki/Course-Repositories
