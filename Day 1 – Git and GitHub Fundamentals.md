# Day 1 – Git and GitHub Fundamentals:

# \-----------------------------------

# **1. What is Git?**

# Git is a distributed version control system.

# 

# It helps developers and DevOps engineers:

# \- Track changes in source code.

# \- Maintain different versions of files.

# \- Go back to previous versions.

# \- Work with multiple developers.

# \- Identify who changed a file and when.

# \- Compare changes between versions.

# Example: Imagine you are editing a shell script. 

# You make changes today, more changes tomorrow, and accidentally break something.

# &#x20;Git helps you track those changes and recover an earlier version.

# &#x20;

# **2. What is GitHub?**

# GitHub is a cloud-based platform for hosting Git repositories.

# 

# It helps developers:

# \- Store and share code.

# \- Collaborate with other developers.

# \- Review code changes.

# \- Manage project issues.

# \- Maintain project documentation.

# \- Automate workflows using GitHub Actions.

# 

# **Git vs GitHub:**

# \-------------

# **Git**					**GitHub**

# Version control tool			Online code hosting platform

# Installed on your computer		Accessed through a website or app

# Tracks file changes			Hosts Git repositories

# Works locally				Supports collaboration

# Uses Git commands			Provides Pull Requests, Issues, Actions

# 

# **Remember**: Git and GitHub are related, but they are not the same thing.

# 

# **3. Important Git terminology**

# 

# **Term**						**Meaning**

# Repository (Repo)			A project folder tracked by Git

# Commit					A saved snapshot of changes

# Branch					An independent line of development

# Main					The primary branch in a repository

# Clone					Download a remote repository to your computer

# Push					Upload local commits to GitHub

# Pull					Fetch and integrate remote changes

# Merge					Combine changes from different branches

# Remote					A reference to a remote repository, commonly GitHub

# Staging Area				The area where you prepare changes before committing

# Pull Request (PR)			A request to review and merge proposed changes

# Fork					Your own GitHub copy of another user's repository

# .gitignore				Specifies files Git should ignore

# 

# **4. Understand the Git workflow**

# 

* # git add
* # git commit
* # git push

# 

# Working Directory (Create or modify files)->   git add  Staging Area(Prepare changes for commit)  -> git commit -> Local repository (Save a snapshot in GitHistory) -> git push -> GitHub Remote Repository(share your commits ONLINE)

# 

# The most important commands in this workflow are:

# 

# git status

# git add .

# git commit -m "Add my changes"

# git push

# 

# **5. Essential Git commands**

# 

# A. Configure Git identity

# git config --global user.name "Your Name"

# git config --global user.email "your-noreply-email"

# 

# Check configuration:

# git config --global --list

# 

# **B. Initialize a repository**

# git init

# Creates a new Git repository in the current folder.

# 

# **C. Check repository status**

# git status

# Shows modified, untracked and staged files.

# 

# **D. Add files to staging**

# git add filename.txt

# 

# Add all changes:

# git add .

# git add filename.txt

# 

# **E. Commit changes**

# git commit -m "my first commit"

# Saves staged changes in your local Git history.

# 

# **F. View commit history**

# git log

# A shorter version:

# git log --oneline

# 

# **G. Connect to GitHub**

# git remote add origin YOUR\_REPOSITORY\_URL

# Check the remote:

# git remote -v

# 

# **H. Push changes to GitHub**

# git push -u origin main

# The -u option sets the upstream branch so future pushes can usually use git push.

# 

# **I. Pull changes from GitHub**

# git pull origin main

# Downloads and integrates changes from the remote branch.

# 

# **J. Clone an existing repository**

# git clone YOUR\_REPOSITORY\_URL

# Creates a local copy of a remote repository.

# 

# **6. Understanding branches**

# Branches allow us to work on new features without directly changing the main branch.

# 

# **For example:**

# Example branch structure

# main-> Stable project code

# feature\_login -> New login feature

# bugfix\_script -> Bug fixes

# feature\_enhancement -> New Enhancement

# 

# 

# **Useful commands:**

# \# List branches

# git branch

# 

# \# Create a new branch

# git branch feature-login

# 

# \# Switch to a branch

# git switch feature-login

# 

# \# Create and switch in one command

# git switch -c feature-login

# 

# \# Merge a branch into main

# git switch main

# git merge feature-login

# 

# 

# **7. What is a Pull Request?**

# A Pull Request (PR) is a request to merge changes from one branch into another.

# 

# Typical workflow:

# 1\. Create a feature branch.

# 2\. Make code changes.

# 3\. Commit your changes.

# 4\. Push the feature branch to GitHub.

# 5\. Create a Pull Request.

# 6\. Review and discuss the changes.

# 7\. Merge the PR after approval.

# Pull Requests are widely used in enterprise DevOps teams for code reviews and collaboration.

# 

# **8. What is .gitignore?**

# A .gitignore file tells Git which untracked files and directories to ignore.

# 

# Example:

# \# Terraform

# .terraform/

# \*.tfstate

# \*.tfstate.\*

# 

# \# Python

# \_\_pycache\_\_/

# \*.pyc

# 

# \# Log files

# \*.log

# 

# \# Environment variables

# .env

# 

# \# Credentials

# \*.pem

# 

# **9. What is a Git merge conflict?**

# A merge conflict happens when Git cannot automatically combine changes, commonly because two branches modify the same part of a file.

# 

# Typical resolution process:

# 1\. Run git status to identify conflicted files.

# 2\. Open the conflicted file.

# 3\. Review the competing changes.

# 4\. Edit the file to keep the correct content.

# 5\. Remove the conflict markers.

# 6\. Stage the resolved file.

# 7\. Commit the resolution if Git requires it.

# 

# **10. Important GitHub concepts**

# Feature				Purpose

# Repository			Stores your project

# README.md			Explains your project

# Issues				Tracks bugs and tasks

# Pull Requests		Reviews proposed changes

# Actions				Automates workflows and CI/CD

# Projects			Organizes work and tasks

# Releases			Publishes versions of a project

# Fork				Creates your own copy of a repository



