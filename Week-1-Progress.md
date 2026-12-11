# Week 1: Planning and Setup

## What I did
- Created the GitHub repository with README, C++ .gitignore and MIT license
- Created branches `main` and `develop`, and protected both with a ruleset (changes only through Pull Requests)
- Created a GitHub Project board (Todo / In Progress / Done), 3 milestones and the first issues
- Set up the development environment in Ubuntu: Docker, g++, CMake, libpqxx, shellcheck
- Created the folder structure (src, include, tests, scripts), `.env.example` and a Pull Request template with a self-review checklist
- Wrote skeleton `start.sh` and `stop.sh` with `set -euo pipefail` and `trap`

## Problems and solutions
- **Wrong terminal.** I first pasted Bash commands into Windows PowerShell and they failed. Solution: do all project work in the Ubuntu terminal, so scripts keep Linux line endings and the tools (shellcheck, docker, cmake) are available.
- **Git identity.** Ubuntu had its own Git config, so the first commit failed with "Author identity unknown". Solution: set `user.name` and `user.email` (school email) again in Ubuntu.
- **Commit on the wrong branch.** My first commit landed on local `develop` and the push was rejected by the branch ruleset. Solution: `git cherry-pick` the commit onto a feature branch, reset local `develop` to `origin/develop`, then opened a Pull Request. This showed me the protection rule works.

## Lessons
Always check which branch and which terminal I am in before running commands.