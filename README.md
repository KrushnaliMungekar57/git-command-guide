# 🐙 Git and GitHub Command Guide

This repository serves as a quick reference guide for the essential Git commands used for version control, covering local repository management, collaboration (remote), and feature development (branching/merging).

## 🚀 Part 1: Initial Setup and Configuration

| Command | Description |
| :--- | :--- |
| `git --version` | Checks the currently installed Git version. |
| `git config --global user.name "Your Name"` | Sets your name to be attached to your commits globally. |
| `git config --global user.email "your.email@example.com"` | Sets your email to be attached to your commits globally. |

---

## 🏗️ Part 2: Starting a Project (New Repository)

Use these commands when starting a project from scratch on your local machine.

| Command | Description |
| :--- | :--- |
| `mkdir project-name` | Creates a new local folder for the project. |
| `cd project-name` | Navigates into the new project folder. |
| **`git init`** | **Initializes a new local Git repository in the current directory.** |
| **`git remote add origin <repo_url>`** | Connects the local repository to a remote repository (like GitHub). |
| `git push -u origin main` | Performs the first push, sending the local `main` branch to the remote and setting it as the upstream tracking branch. |

---

## 📂 Part 3: Working on an Existing Project

Use these commands when working with a repository that already exists on GitHub.

| Command | Description |
| :--- | :--- |
| **`git clone <repo_url>`** | Downloads a complete copy of the remote repository to your local machine. |
| **`git status`** | Shows the state of the working directory, indicating modified, staged, or untracked files. |
| **`git add <file_name>`** | Stages specific file changes, preparing them for the next commit. |
| **`git add .`** | Stages all changes (modified and new files) in the current directory. |
| **`git commit -m "Message"`** | Records the staged changes as a new snapshot in the local history. |
| **`git push`** | Uploads local commits to the remote repository. |
| **`git pull`** | Fetches and merges changes from the remote repository into the current local branch. |
| **`git log`** | Displays the commit history for the current branch. |
| `git log --oneline` | Displays a condensed, single-line version of the commit history. |

---

## 🌳 Part 4: Branching and Merging (Feature Development)

Branching is essential for isolating new features or fixes from the stable code.

| Command | Description |
| :--- | :--- |
| **`git branch <name>`** | Creates a new local branch. |
| **`git checkout <name>`** | Switches your working copy to the specified branch. |
| `git checkout -b <name>` | A shortcut to create a new branch AND switch to it. |
| `git branch -d <name>` | Deletes the specified branch locally (only works if fully merged). |
| **`git merge <branch_to_merge>`** | Integrates changes from the specified branch into the **current** branch. |
| `git branch -a` | Lists all local and remote branches. |

---

## ⏪ Part 5: Undoing Changes

| Command | Description |
| :--- | :--- |
| `git restore <file_name>` | Discards changes in the working directory (unstaged changes). |
| `git reset HEAD <file_name>` | Unstages a file, moving it back to the modified state. |
| `git reset --hard <commit_hash>` | **DANGEROUS!** Discards all changes and reverts the branch pointer to the specified commit. **USE WITH CAUTION.** |
