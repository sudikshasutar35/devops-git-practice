# Git Commands Reference

A personal reference guide for Git commands learned during the 90DaysOfDevOps challenge.

## 1. Setup & Configuration

### 1.1 Check Git Version
- **Command:** `git --version`
- **Purpose:** Checks the installed Git version.
- **Example:** `git --version`

### 1.2 Configure Git Username
- **Command:** `git config --global user.name "Your Name"`
- **Purpose:** Sets the username used to identify commits.
- **Example:** `git config --global user.name "Your Name"`

### 1.3 Configure Git Email
- **Command:** `git config --global user.email "your-email@example.com"`
- **Purpose:** Sets the email address associated with Git commits.
- **Example:** `git config --global user.email "your-email@example.com"`

### 1.4 View Git Configuration
- **Command:** `git config --global --list`
- **Purpose:** Displays all global Git configuration settings.
- **Example:** `git config --global --list`

## 2. Basic Git Workflow

### 2.1 Initialize a Repository
- **Command:** `git init`
- **Purpose:** Initializes a new Git repository in the current directory.
- **Example:** `git init`

### 2.2 Check Repository Status
- **Command:** `git status`
- **Purpose:** Displays the current state of the working directory and staging area.
- **Example:** `git status`

### 2.3 Stage a Specific File
- **Command:** `git add <file-name>`
- **Purpose:** Adds changes from a specified file to the staging area.
- **Example:** `git add git-commands.md`

### 2.4 Stage All Changes
- **Command:** `git add .`
- **Purpose:** Stages changes in the current directory and its subdirectories.
- **Example:** `git add .`

### 2.5 Commit Changes
- **Command:** `git commit -m "<commit-message>"`
- **Purpose:** Saves staged changes as a new commit in the repository.
- **Example:** `git commit -m "Add Git commands reference"`

## 3. Viewing Changes & Commit History

### 3.1 View Unstaged Changes
- **Command:** `git diff`
- **Purpose:** Displays changes in tracked files that have not been staged.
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

### 3.5 Show the Latest Commit
- **Command:** `git show`
- **Purpose:** Displays details and changes introduced by the latest commit.
- **Example:** `git show`

### 3.6 Compare Two Commits
- **Command:** `git diff <commit-1> <commit-2>`
- **Purpose:** Displays differences between two commits.
- **Example:** `git diff HEAD~1 HEAD`

## 4. Git Branching Commands

### 4.1 List Local Branches
- **Command:** `git branch`
- **Purpose:** Displays all local branches. The current branch is marked with an asterisk (*).
- **Example:** `git branch`

### 4.2 Create a New Branch
- **Command:** `git branch <branch-name>`
- **Purpose:** Creates a new branch without switching to it.
- **Example:** `git branch feature-1`

### 4.3 Switch Between Branches
- **Command:** `git switch <branch-name>`
- **Purpose:** Switches to an existing branch.
- **Example:** `git switch main`

### 4.4 Create and Switch to a New Branch
- **Command:** `git switch -c <branch-name>`
- **Purpose:** Creates a new branch and switches to it in one command.
- **Example:** `git switch -c feature-2`

### 4.5 Switch Branch Using Checkout
- **Command:** `git checkout <branch-name>`
- **Purpose:** Switches to an existing branch. It is an older, multi-purpose Git command.
- **Example:** `git checkout main`

### 4.6 Create and Switch Using Checkout
- **Command:** `git checkout -b <branch-name>`
- **Purpose:** Creates a new branch and switches to it.
- **Example:** `git checkout -b feature-3`

### 4.7 Delete a Merged Branch
- **Command:** `git branch -d <branch-name>`
- **Purpose:** Safely deletes a local branch when Git considers its changes integrated.
- **Example:** `git branch -d feature-2`

### 4.8 Force Delete a Branch
- **Command:** `git branch -D <branch-name>`
- **Purpose:** Force-deletes a local branch even if it contains unmerged changes. Use carefully.
- **Example:** `git branch -D feature-2`

### 4.9 Rename the Current Branch
- **Command:** `git branch -M <new-branch-name>`
- **Purpose:** Renames the current branch. The `-M` option forces the rename if the destination branch already exists.
- **Example:** `git branch -M main`

### 4.10 View Remote Branches
- **Command:** `git branch -r`
- **Purpose:** Displays remote-tracking branches.
- **Example:** `git branch -r`

### 4.11 View All Branches
- **Command:** `git branch -a`
- **Purpose:** Displays all local and remote-tracking branches.
- **Example:** `git branch -a`

## 5. Git Remote & GitHub Commands

### 5.1 View Remote Repositories
- **Command:** `git remote -v`
- **Purpose:** Displays the URLs of configured remote repositories.
- **Example:** `git remote -v`

### 5.2 Add a Remote Repository
- **Command:** `git remote add <remote-name> <repository-url>`
- **Purpose:** Connects a local repository to a remote repository.
- **Example:** `git remote add origin https://github.com/username/repository.git`

### 5.3 Rename a Remote
- **Command:** `git remote rename <old-name> <new-name>`
- **Purpose:** Changes the name of an existing remote.
- **Example:** `git remote rename origin github`

### 5.4 Remove a Remote
- **Command:** `git remote remove <remote-name>`
- **Purpose:** Removes a configured remote connection without deleting local commits.
- **Example:** `git remote remove origin`

### 5.5 Push Main Branch to GitHub
- **Command:** `git push -u origin main`
- **Purpose:** Pushes the local main branch to GitHub and sets its upstream tracking branch.
- **Example:** `git push -u origin main`

### 5.6 Push a New Branch to GitHub
- **Command:** `git push -u origin <branch-name>`
- **Purpose:** Uploads a local branch to GitHub and sets upstream tracking.
- **Example:** `git push -u origin feature-1`

### 5.7 Push Local Commits
- **Command:** `git push <remote-name> <branch-name>`
- **Purpose:** Uploads local commits to a remote branch.
- **Example:** `git push origin main`

### 5.8 Fetch Remote Changes
- **Command:** `git fetch <remote-name>`
- **Purpose:** Downloads updates from a remote repository without integrating them into the current branch.
- **Example:** `git fetch origin`

### 5.9 Pull Remote Changes
- **Command:** `git pull <remote-name> <branch-name>`
- **Purpose:** Fetches and integrates changes from a remote branch into the current branch.
- **Example:** `git pull origin main`
- **Note:** This command integrates `origin/main` into whichever local branch is currently checked out. Make sure you are on the intended branch before running it.

### 5.10 Clone a Repository
- **Command:** `git clone <repository-url>`
- **Purpose:** Creates a local copy of a remote repository.
- **Example:** `git clone https://github.com/username/repository.git`

## 6. Fork & Upstream Commands

### 6.1 Add the Original Repository as Upstream
- **Command:** `git remote add upstream <original-repository-url>`
- **Purpose:** Connects a forked local repository to the original repository.
- **Example:** `git remote add upstream https://github.com/original-owner/repository.git`

### 6.2 Fetch Updates from Upstream
- **Command:** `git fetch upstream`
- **Purpose:** Downloads updates from the original repository without merging them into the current branch.
- **Example:** `git fetch upstream`

### 6.3 Merge Upstream Main into Local Main
- **Command:** `git merge upstream/main`
- **Purpose:** Integrates the latest fetched changes from the upstream main branch into the current local main branch.
- **Example:**

```bash
git fetch upstream
git switch main
git merge upstream/main
```

### 6.4 Push Updated Main to Fork
- **Command:** `git push origin main`
- **Purpose:** Pushes the updated local main branch to your fork on GitHub.
- **Example:** `git push origin main`

**Note:**
- `origin` usually refers to your own remote repository or fork.
- `upstream` usually refers to the original repository from which you created a fork.
- A fork is a GitHub feature, whereas clone is a Git command.
- Fetch upstream changes before merging them into your local branch.
- Make sure the correct local branch is checked out before merging or pushing.

## 7. Git Merge & Rebase Commands

### 7.1 Merge a Branch
- **Command:** `git merge <branch-name>`
- **Purpose:** Integrates changes from another branch into the current branch.
- **Example:** `git merge feature-login`

### 7.2 Rebase a Branch
- **Command:** `git rebase <branch-name>`
- **Purpose:** Reapplies the current branch commits on top of another branch.
- **Example:** `git rebase main`

### 7.3 Continue Rebase
- **Command:** `git rebase --continue`
- **Purpose:** Continues the rebase after resolving conflicts and staging the resolved files.
- **Example:** `git rebase --continue`

### 7.4 Abort Rebase
- **Command:** `git rebase --abort`
- **Purpose:** Cancels an ongoing rebase and returns to the previous state.
- **Example:** `git rebase --abort`

### 7.5 Abort Merge
- **Command:** `git merge --abort`
- **Purpose:** Cancels an ongoing merge operation and attempts to restore the pre-merge state.
- **Example:** `git merge --abort`

## 8. Git Stash & Cherry-Pick Commands

### 8.1 Temporarily Save Changes
- **Command:** `git stash`
- **Purpose:** Temporarily saves tracked changes and restores a clean working directory.
- **Example:** `git stash`

### 8.2 Include Untracked Files in a Stash
- **Command:** `git stash -u`
- **Purpose:** Temporarily saves tracked and untracked files.
- **Example:** `git stash -u`
- **Note:** Use `git stash -a` to include ignored files as well.

### 8.3 View Stashed Changes
- **Command:** `git stash list`
- **Purpose:** Displays all saved stashes.
- **Example:** `git stash list`

### 8.4 Restore Stashed Changes
- **Command:** `git stash pop`
- **Purpose:** Applies the latest stash and removes it from the stash list if successfully applied.
- **Example:** `git stash pop`

### 8.5 Apply a Stash Without Removing It
- **Command:** `git stash apply`
- **Purpose:** Applies the latest stash while keeping it in the stash list.
- **Example:** `git stash apply`

### 8.6 Drop a Stash
- **Command:** `git stash drop "stash@{0}"`
- **Purpose:** Deletes a selected stash entry.
- **Example:** `git stash drop "stash@{0}"`

### 8.7 Cherry-Pick a Commit
- **Command:** `git cherry-pick <commit-id>`
- **Purpose:** Applies the changes introduced by a specific commit to the current branch.
- **Example:** `git cherry-pick abc1234`

## 9. Undo Changes & Restore Commands

### 9.1 Discard Unstaged Changes
- **Command:** `git restore <file-name>`
- **Purpose:** Discards unstaged changes in a specified tracked file.
- **Example:** `git restore git-commands.md`
- **Note:** This discards unstaged changes in that file. Use carefully.

### 9.2 Unstage a File
- **Command:** `git restore --staged <file-name>`
- **Purpose:** Removes a file from the staging area without deleting its working directory changes.
- **Example:** `git restore --staged git-commands.md`

## 10. Git Reset & Revert Commands

### 10.1 Soft Reset
- **Command:** `git reset --soft HEAD~1`
- **Purpose:** Moves the current branch and HEAD back by one commit while keeping the changes staged.
- **Example:** `git reset --soft HEAD~1`

### 10.2 Mixed Reset
- **Command:** `git reset --mixed HEAD~1`
- **Purpose:** Moves the current branch and HEAD back by one commit and keeps the changes in the working directory as unstaged changes.
- **Example:** `git reset --mixed HEAD~1`

### 10.3 Hard Reset
- **Command:** `git reset --hard HEAD~1`
- **Purpose:** Moves the current branch and HEAD back by one commit and resets the index and tracked working-directory files to that commit.
- **Example:** `git reset --hard HEAD~1`
- **Warning:** This discards tracked changes in the index and working directory. Use carefully. Untracked files are not normally removed by this command.

### 10.4 Revert a Commit
- **Command:** `git revert <commit-id>`
- **Purpose:** Creates a new commit that reverses the changes introduced by the specified commit.
- **Example:** `git revert a39e54d`

### 10.5 Revert Without Opening the Editor
- **Command:** `git revert --no-edit <commit-id>`
- **Purpose:** Reverts a commit using the default commit message without opening the text editor.
- **Example:** `git revert --no-edit a39e54d`

### 10.6 View Reference Log
- **Command:** `git reflog`
- **Purpose:** Displays recent movements of HEAD and helps locate previous commit positions.
- **Example:** `git reflog`

**Note:** Reflog can help locate commits after a reset. The old commit may remain recoverable for a limited time, but reflog is not a permanent backup.
## 11. Git Branching Strategies

### 11.1 GitFlow

- **Description:** Uses separate branches for features, development, releases, and hotfixes.
- **Main Branches:** `main` and `develop`.
- **Supporting Branches:** `feature`, `release`, and `hotfix`.
- **Workflow:**
  1. Developers create feature branches from `develop`.
  2. Completed features are merged back into `develop`.
  3. A release branch is created when preparing a release.
  4. After testing, the release branch is merged into `main` and `develop`.
  5. Hotfix branches are created from `main` to fix production issues.
  6. Completed hotfixes are merged into both `main` and `develop`.
- **Advantages:**
  - Provides a structured development process.
  - Supports planned and scheduled releases.
  - Separates ongoing development from production releases.
- **Disadvantages:**
  - More complex than simpler branching strategies.
  - Requires additional branch management.
  - Can slow down integration if branches remain open for a long time.
- **Use Cases:** Suitable for projects with planned releases, multiple development stages, and version management.

### 11.2 GitHub Flow

- **Description:** Uses a simple branch-based workflow where developers create feature branches and open pull requests.
- **Main Branch:** `main`.
- **Workflow:**
  1. Developers create a branch from `main`.
  2. They make changes and commit them to the feature branch.
  3. They open a pull request for code review.
  4. After review and required checks, the branch is merged into `main`.
  5. The application can be deployed from `main`, depending on the project's deployment process.
- **Advantages:**
  - Simple and easy to understand.
  - Encourages code reviews through pull requests.
  - Supports frequent integration and deployment.
- **Disadvantages:**
  - Requires reliable automated testing.
  - Frequent releases need good deployment and monitoring practices.
  - May require additional controls for complex release management.
- **Use Cases:** Suitable for small and medium-sized teams, web applications, and projects that release changes frequently.

### 11.3 Trunk-Based Development

- **Description:** Developers integrate small changes frequently into a shared main branch, called the trunk.
- **Main Branch:** `main` or trunk.
- **Workflow:**
  1. Developers work on small changes.
  2. Changes are integrated into the shared trunk frequently.
  3. Automated tests and continuous integration checks validate changes.
  4. Short-lived branches may be used when needed.
  5. Feature flags can help keep incomplete features disabled.
- **Advantages:**
  - Reduces long-running branch conflicts.
  - Encourages continuous integration.
  - Supports frequent delivery.
  - Keeps changes small and easier to review.
- **Disadvantages:**
  - Requires strong automated testing.
  - Requires frequent communication and coordination.
  - Poorly tested changes can affect the shared main branch.
- **Use Cases:** Suitable for teams practising continuous integration and continuous delivery with reliable automation.

### 11.4 Choosing a Branching Strategy

- **Startups and small teams:** GitHub Flow is often a practical choice because it is simple and supports frequent releases.
- **Large projects with scheduled releases:** GitFlow can be useful when separate development, release, and hotfix stages are required.
- **Teams practising continuous delivery:** Trunk-Based Development is suitable when automated testing and integration processes are mature.

### 11.5 Example of an Open-Source Project

- **Project:** Git
- **Repository:** https://github.com/git/git
- **Purpose:** Git is an open-source version control system.
- **Learning Point:** Its public repository can be explored to understand real-world commits, branches, collaboration, code reviews, and contribution workflows.
## Learning Progress

- Verified Git installation and version.
- Configured Git username and email.
- Initialized a local Git repository.
- Explored the hidden `.git` directory.
- Practised staging and committing changes.
- Learned how to view changes and commit history.
- Explored Git branching, branch creation, switching, and deletion.
- Practised creating independent commits on feature branches.
- Learned the difference between `git switch` and `git checkout`.
- Learned how to connect local repositories to GitHub.
- Practised pushing, fetching, and pulling remote changes.
- Learned the difference between clone and fork.
- Understood origin and upstream remotes.
- Learned how to synchronize a fork with the original repository.
- Practised restoring changes and temporarily saving work using Git stash.
- Practised merging and rebasing branches.
- Learned how to resolve merge conflicts.
- Practised stashing and cherry-picking commits.
- Practised Git reset using soft, mixed, and hard modes.
- Practised Git revert to undo a commit while preserving the original commit history.
- Compared Git reset and Git revert.
- Learned GitFlow, GitHub Flow, and Trunk-Based Development.

**Note:** This reference will be updated regularly as I learn new Git commands throughout the 90DaysOfDevOps challenge.

- Day 23: Practised Git branching, remote repositories, pushing, fetching, and pulling.
- Day 24: Practised merging, rebasing, resolving conflicts, stashing, and cherry-picking.
- Day 25: Practised Git reset, revert, and branching strategies.
