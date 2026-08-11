# Setup Options

IT 140 supports a course development environment that can be used through the **Codio Virtual Desktop (CVD)** and, on supported computers, through a **local installation**.

You do not need to become an operating-system expert to choose. Start with the option that gives you the most reliable way to complete your course work.

## Recommended Starting Point

For most students, the simplest approach is:

1. Set up your GitHub account.
2. Configure the CVD.
3. Verify that the CVD works.
4. If you want to work on your own computer, complete the local setup for your operating system.

This gives you a working course environment before you spend additional time on an optional local installation.

## Choose an Environment

| Situation | Good starting choice |
| --- | --- |
| You are new to programming or command-line tools | CVD |
| You want the environment used in course screenshots and demonstrations | CVD |
| You are using a school-, employer-, or family-managed computer | CVD unless you know you have permission to install software |
| You want to work directly on your own supported computer | Local setup plus CVD as a backup |
| You do not have administrator access on your computer | CVD |
| Your local setup is taking too much time or is blocking course work | CVD while you troubleshoot the local setup |
| You regularly use more than one computer | CVD and/or a local setup on each supported computer you want to use |

## Codio Virtual Desktop (CVD)

The CVD is a cloud-based Linux desktop that opens through your web browser. It is the IT 140 reference environment.

Choose the CVD when you want:

- The environment that most closely matches course screenshots and demonstrations
- A course environment without installing the full IDE on your own computer
- A backup environment if your local computer has a problem
- The easiest environment for instructors or technical support to reproduce a problem

**Setup instructions:**  
https://github.com/GC-STEM/it140-m1-setup-tasks/blob/main/codio/README.md

## Windows

The Windows setup installs and configures the IT 140 course IDE on a supported Windows computer.

Before starting, use the compatibility check in the Windows README. Local installation requires permission to install software and make approved system changes.

**Setup instructions:**  
https://github.com/GC-STEM/it140-m1-setup-tasks/blob/main/local/windows/README.md

## macOS

The macOS setup installs and configures the IT 140 course IDE on a supported Mac.

Before starting, use the compatibility check in the macOS README. The current instructions identify the supported Mac hardware, macOS versions, and account requirements.

**Setup instructions:**  
https://github.com/GC-STEM/it140-m1-setup-tasks/blob/main/local/macOS/README.md

## Linux

Linux distributions can differ in package managers, desktop environments, permissions, and software versions.

Before starting, use the current Linux README to confirm that your Linux distribution is covered by the course instructions.

**Setup instructions:**  
https://github.com/GC-STEM/it140-m1-setup-tasks/blob/main/local/linux/README.md

## What Do the Setup Scripts Do?

The course uses automation scripts to make the development environment more consistent across supported platforms.

You may see script names such as:

- `prepare_it140`
- `install_it140`
- `configure_it140`
- `verify_it140`
- `update_it140`

You do **not** need to memorize these names. Follow the README for your environment in order. The instructions tell you which script to run and what successful completion looks like.

If you want to learn more about how the automation works, see the main course repository:

https://github.com/GC-STEM/it140/blob/main/scripts/README.md

## If Local Setup Does Not Work

Do not let an optional local installation prevent you from making progress in the course.

Use the CVD while you troubleshoot the local environment:

https://github.com/GC-STEM/it140-m1-setup-tasks/blob/main/codio/README.md

Then see [[Setup Problems and Support]] for help collecting useful troubleshooting information and choosing the right support channel.
