# What Is the Course IDE?

An **integrated development environment (IDE)** is software used to design, write, run, test, debug, and manage programs and related files. In IT 140, the term **course IDE** is used broadly for the supported collection of development tools and course-specific configuration used throughout the course.

You do not need to understand every tool before completing Module One setup. The setup automation installs or configures the supported tools for you.

## Course IDE Components

| Software Category | Software | Student Use in IT 140 |
| ---- | ---- | ---- |
| Version control | [Git](https://git-scm.com/) and [GitHub CLI](https://cli.github.com/) | Create, clone, synchronize, and manage personal assignment/project repositories and their change history |
| Programming language | [Python 3.12](https://www.python.org/downloads/) | Write, run, and debug Python programs |
| Test runner | [pytest and pytest-cov](https://docs.pytest.org/en/stable/) | Run provided tests and review results |
| Code editor / IDE | [Visual Studio Code](https://code.visualstudio.com/) | Design, write, test, debug, and manage course files |
| Python support | `ms-python.python` | Provide core Python support in VS Code |
| Python language service | `ms-python.vscode-pylance` | Provide completion suggestions, parameter information, navigation, and Python language analysis |
| Python debugger | `ms-python.debugpy` | Run and debug Python programs from VS Code |
| Python environments | `ms-python.vscode-python-envs` | Help VS Code identify and work with Python environments |
| Linter / formatter | `charliermarsh.ruff` | Identify style issues and format code consistently |
| Diagram support | `hediet.vscode-drawio` | View, create, and edit flowcharts and game-world maps |
| Pseudocode support | `i2p-hub.i2p-pseudo` | View, create, and edit pseudocode with syntax highlighting |
| Code spell checker | `streetsidesoftware.code-spell-checker` | Check spelling in source code and documentation |
| File viewers | `cweijan.vscode-office` | View supported course-provided files within VS Code |
| Markdown support | `davidanson.vscode-markdownlint`, `bierner.markdown-preview-github-styles`, and `yzhang.markdown-all-in-one` | Help edit, preview, navigate, and check Markdown documentation |

Current assignment and project repositories may include `.vscode/extensions.json` recommendations. VS Code can show those recommendations when the repository folder is trusted.

## Why Use a Consistent Toolset?

A consistent environment helps course instructions, screenshots, automated tests, starter files, and support procedures behave similarly across supported systems. Python 3.12 also matches the course reference environment and zyBooks.

If you choose a different software stack, it must still produce the file formats and functionality expected by each activity. Your instructor or the IT Service Desk may be unable to troubleshoot software outside the supported course environment.

## Workspace Trust

VS Code can open an unfamiliar folder in **Restricted Mode**. Restricted Mode can limit extensions and workspace features.

Module One setup is designed to trust your course `Repos` folder so that assignment and project repositories below it can use the expected course extensions and settings.

If an activity opens in Restricted Mode, follow that activity's README rather than changing unrelated VS Code security settings.

## CVD and Local Environments

The **Codio Virtual Desktop (CVD)** is the course reference environment. It is a cloud-based Linux desktop accessed in a browser.

A **local course IDE** installs and configures the course tools directly on a supported Windows, macOS, or Linux computer. See [[Setup Options]] for help comparing environments.

## Authoritative Software Inventory

This Wiki page is an explanatory overview, not the controlled software manifest. The exact automation requirements, package identifiers, versions or version rules, supported deployment profiles, and managed software inventory are maintained in the main course repository:

* Main course repository: https://github.com/GC-STEM/it140
* Controlled manifest: https://github.com/GC-STEM/it140/blob/main/scripts/.manifest/it140_manifest.json

That separation keeps the Wiki readable while allowing the automation manifest to remain the authoritative technical source.
