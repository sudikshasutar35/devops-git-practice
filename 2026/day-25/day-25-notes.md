

# Day 25 – Git Reset vs Revert & Branching Strategies

## Objective

Learn how to undo Git changes safely using `git reset` and `git revert`. Understand different Git branching strategies used in real-world software development.

## Task 1: Git Reset – Hands-On

Git reset moves the current branch pointer to an earlier commit. It has three main modes: soft, mixed and hard.

### 1. Git Reset --soft

**Command:**

```bash
git reset --soft HEAD~1
```

**Observation:**

- HEAD moved back by one commit.
- Commit C was removed from the current branch history.
- Changes remained in the staging area.
- The file was not deleted.
- The changes could be committed again.

### 2. Git Reset --mixed

**Command:**

```bash
git reset --mixed HEAD~1
```

**Observation:**

- HEAD moved back by one commit.
- Changes were removed from the staging area.
- The file remained in the working directory.
- The file became untracked because it was not present in the target commit.

### 3. Git Reset --hard

**Command:**

```bash
git reset --hard HEAD~1
```

**Observation:**

- HEAD moved back by one commit.
- Changes were removed from the staging area and working directory.
- The tracked file introduced by the removed commit was deleted from the working directory.
- The changes were discarded from the current working tree.

### Difference Between Reset Types

| Reset Type | HEAD | Staging Area | Working Directory |
|---|---|---|---|
| --soft | Moves back | Changes remain staged | Changes remain |
| --mixed | Moves back | Changes become unstaged | Changes remain |
| --hard | Moves back | Updated to target commit | Updated to target commit |

### Answers

**1. What is the difference between --soft, --mixed and --hard?**

Soft keeps changes staged, mixed keeps changes unstaged, and hard discards changes from the staging area and working directory by updating them to match the target commit.

**2. Which one is destructive and why?**

`git reset --hard` is destructive because it discards tracked changes from the staging area and working directory. Uncommitted changes may be permanently lost.

**3. When would you use each one?**

- Soft: When I want to undo a commit but keep its changes staged.
- Mixed: When I want to undo a commit and review its changes before staging them again.
- Hard: When I want to completely discard tracked changes and return to an earlier commit.

**4. Should git reset be used on shared branches?**

Generally, no. Reset rewrites branch history and can cause problems for other collaborators. For shared or pushed commits, git revert is safer.

### Important Notes About Git Reset

- Git reset moves the current branch pointer to an earlier commit.
- Reset does not immediately delete the old commit object from Git's database.
- Git reflog can help locate previous HEAD positions after a reset.
- `git reset --hard` discards tracked changes in the staging area and working directory.
- Untracked files are not normally removed by `git reset --hard`.
- Reset should be used carefully, especially on shared branches.

---

## Task 2: Git Revert – Hands-On

Git revert creates a new commit that reverses the changes introduced by an earlier commit. It does not remove the original commit from history.

### Practical Steps

Created three commits:

- Commit X: `e301cd2`
- Commit Y: `a39e54d`
- Commit Z: `0962544`

Reverted Commit Y using:

```bash
git revert --no-edit a39e54d
```

New revert commit:

`cd5a1d5`

### Observation

- A new revert commit was created.
- The file `file-y.txt` was deleted.
- Commit Y remained in Git history.
- Commits X and Z remained in history.
- The revert operation did not rewrite the existing commit history.

### Answers

**1. What does git revert do?**

Git revert creates a new commit that reverses the changes introduced by a specified earlier commit.

**2. Does git revert delete the original commit?**

No. The original commit remains in the Git history.

**3. Why is git revert safer for shared branches?**

It preserves existing commit history and adds a new commit to undo unwanted changes. Other collaborators do not need to rewrite their local history.

---

## Task 3: Git Reset vs Git Revert

| Comparison | Git Reset | Git Revert |
|---|---|---|
| What it does | Moves branch pointer | Creates a new commit to reverse changes |
| Removes commit from current branch history? | Yes, when resetting past it | No |
| Safe for shared/pushed branches? | Generally no | Yes |
| Rewrites branch history? | Yes | No |
| When to use | Local commit corrections | Undoing shared commits |

### Key Difference

Git reset changes the branch history, whereas git revert preserves existing history and creates a new commit to reverse unwanted changes.

---

## Task 4: Branching Strategies

### 1. GitFlow

GitFlow uses separate branches for development, production releases, features and urgent bug fixes.

**Main branches:**

- `main`: Production-ready code.
- `develop`: Integration of new features.
- `feature`: Development of new functionality.
- `release`: Preparation for a new release.
- `hotfix`: Fixes for urgent production issues.

**Flow:**

```text
             develop
                |
          feature branches
                |
             develop
                |
          release branch
                |
              main
                |
          hotfix branch
             /     \
           main   develop
```

**When used:**

Projects with scheduled releases and structured release management.

**Advantages:**

- Organized development workflow.
- Separate release and development activities.
- Supports production hotfixes.
- Useful for projects with planned release cycles.

**Disadvantages:**

- More branches to manage.
- Complex merging process.
- Can slow down frequent deployments.

### 2. GitHub Flow

GitHub Flow is a simple branch-based workflow where developers create feature branches and open pull requests for code review.

**How it works:**

1. Create a feature branch from main.
2. Make code changes.
3. Commit and push changes.
4. Open a pull request.
5. Complete code review and testing.
6. Merge into main.
7. Deploy the changes.

**Flow:**

```text
main
  |
feature branch
  |
code changes
  |
pull request
  |
code review and testing
  |
merge into main
  |
deployment
```

**When used:**

Startups, web applications and teams that deploy frequently.

**Advantages:**

- Simple workflow.
- Faster code reviews.
- Supports continuous delivery.
- Easy to understand and manage.

**Disadvantages:**

- Requires reliable automated testing.
- Main branch should remain deployable.
- Requires proper code review practices.

### 3. Trunk-Based Development

Developers frequently integrate small changes into a shared main or trunk branch. Feature branches, when used, are short-lived and merged quickly.

Developers may use feature flags to keep unfinished functionality hidden until it is ready.

**Flow:**

```text
       short-lived branches
           /       \
main ---●---●-----●---●---●---●
          \       /
           merge quickly
```

**When used:**

Teams following continuous integration and continuous delivery practices.

**Advantages:**

- Frequent code integration.
- Reduces long-lived branch conflicts.
- Faster feedback.
- Simplifies branch management.
- Supports continuous integration.

**Disadvantages:**

- Requires strong automated testing.
- Requires reliable CI/CD pipelines.
- Feature flags may be needed to control unfinished features.
- Developers must integrate changes frequently.

### Comparison of Branching Strategies

| Feature | GitFlow | GitHub Flow | Trunk-Based |
|---|---|---|---|
| Main approach | Multiple branches | Main + feature branches | Shared trunk |
| Branch lifetime | Often longer | Short-lived | Very short-lived |
| Release style | Scheduled releases | Frequent deployments | Continuous integration |
| Complexity | High | Low | Low to moderate |
| Best suited for | Planned releases | Web apps and startups | CI/CD-focused teams |

### Branching Strategy Questions

**1. Which strategy is suitable for a startup with a small team?**

GitHub Flow, because it is simple and supports frequent development and deployment.

**2. Which strategy is suitable for a large team with scheduled releases?**

GitFlow, because it provides structured development and release management.

**3. Which strategy does React use?**

React follows a pull-request-based contribution workflow around its main development branch. It also uses additional branches and release processes. Its workflow has similarities to GitHub Flow, but it should not be described as a strict implementation of only one branching strategy.

Reference: https://github.com/facebook/react

---

## Task 5: Git Commands Reference

The following Git commands were practised and documented.

### Reset Commands

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

### Revert Commands

```bash
git revert <commit-id>
git revert --no-edit <commit-id>
```

### History and Reflog Commands

```bash
git log --oneline
git log --oneline --graph
git reflog
git status
```

### Restore Commands

```bash
git restore <file-name>
git restore --staged <file-name>
```

### Branch Commands

```bash
git branch
git switch <branch-name>
git switch -c <new-branch-name>
git merge <branch-name>
```

### Understanding Git Reflog

`git reflog` records updates to HEAD and helps identify previous commit positions.

**Example:**

```bash
git reflog
```

If a commit was accidentally removed from the current branch using reset, reflog can help locate its previous commit hash.

To recover a previous commit:

```bash
git reset --hard <previous-commit-id>
```

**Important:** Before using the recovery command, verify the commit hash and make sure there are no important uncommitted changes. The hard reset can discard tracked working-directory changes.

---

## Key Learnings

1. Understood the difference between soft, mixed and hard reset.
2. Learned how reset affects HEAD, staging area and working directory.
3. Practised reverting a middle commit without removing it from history.
4. Understood why revert is safer for shared branches.
5. Learned the differences between GitFlow, GitHub Flow and Trunk-Based Development.
6. Understood when different branching strategies are useful.
7. Learned how git reflog helps locate previous HEAD positions.
8. Practised Git history inspection and recovery commands.
9. Understood the importance of choosing the correct undo operation in team projects.

## Conclusion

Day 25 helped me understand how to undo Git changes safely and manage branches effectively. I learned that git reset is useful for local history corrections, while git revert is preferred for shared history. I also explored GitFlow, GitHub Flow and Trunk-Based Development and understood their practical use cases in software development teams.
