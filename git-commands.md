# Git Commands Reference

A personal reference guide for Git commands learned during the 90DaysOfDevOps challenge.

## 1. Setup & Configuration

### 1.1 Check Git Version
- **Command:** `git --version`
- **Purpose:** Checks the installed Git version.
- **Example:** `git --version`

### 1.2 Configure Git Username
- **Command:** `git config --global user.name`
- **Purpose:** Sets the username used to identify commits.
- **Example:** `git config --global user.name "Sudiksha Sutar"`

### 1.3 Configure Git Email
- **Command:** `git config --global user.email`
- **Purpose:** Sets the email address associated with Git commits.
- **Example:** `git config --global user.email "sudikshasutar@gmail.com"`

### 1.4 View Git Configuration
- **Command:** `git config --global --list`
- **Purpose:** Displays all global Git configuration settings.
- **Example:** `git config --global --list`

## 2. Basic Workflow

### 2.1 Initialize a Repository
- **Command:** `git init`
- **Purpose:** Initializes a new Git repository in the current directory.
- **Example:** `git init`

### 2.2 Check Repository Status
- **Command:** `git status`
- **Purpose:** Displays the current state of the working directory and staging area.
- **Example:** `git status`

### 2.3 Stage a Specific File
- **Command:** `git add`
- **Purpose:** Adds changes from a specified file to the staging area.
- **Example:** `git add git-commands.md`

### 2.4 Stage All Changes
- **Command:** `git add .`
- **Purpose:** Stages all changes in the current directory and its subdirectories.
- **Example:** `git add .`

### 2.5 Commit Changes
- **Command:** `git commit`
- **Purpose:** Saves staged changes as a new commit in the repository.
- **Example:** `git commit -m "Add Git commands reference"`

## 3. Viewing Changes

### 3.1 View Unstaged Changes
- **Command:** `git diff`
- **Purpose:** Displays changes in tracked files that have not yet been staged.
- **Example:** `git diff`

### 3.2 View Staged Changes
- **Command:** `git diff --staged`
- **Purpose:** Displays changes added to the staging area and ready to commit.
- **Example:** `git diff --staged`

### 3.3 View Commit History
- **Command:** `git log`
- **Purpose:** Displays detailed information about previous commits.
- **Example:** `git log`

### 3.4 View Compact Commit History
- **Command:** `git log --oneline`
- **Purpose:** Displays commit history in a compact, single-line format.
- **Example:** `git log --oneline`

## 4. Additional Useful Git Commands

### 4.1 Rename a Branch
- **Command:** `git branch -M`
- **Purpose:** Renames the current branch.
- **Example:** `git branch -M main`

### 4.2 List Branches
- **Command:** `git branch`
- **Purpose:** Displays all local branches.
- **Example:** `git branch`

### 4.3 Show the Latest Commit
- **Command:** `git show`
- **Purpose:** Displays details and changes introduced by a commit.
- **Example:** `git show`

### 4.4 Compare Two Commits
- **Command:** `git diff HEAD~1 HEAD`
- **Purpose:** Displays differences between the latest commit and its previous commit.
- **Example:** `git diff HEAD~1 HEAD`

---

## Learning Progress

- Verified Git installation and version.
- Configured Git username and email.
- Initialized a local Git repository.
- Explored the hidden `.git` directory.
- Learned Git setup, configuration and basic workflow commands.
- Practised staging and committing changes.
- Learned how to view changes and commit history.
- Explored additional Git branch and comparison commands.

**Note:** This reference will be updated regularly as I learn new Git commands throughout the 90DaysOfDevOps challenge.