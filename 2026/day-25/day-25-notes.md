
# Day 25 – Git Reset vs Revert & Branching Strategies

## Objective

Learn how to undo Git changes safely using reset and revert commands and understand different branching strategies used in software development teams.

---

## Task 1: Git Reset – Hands-On

Created three commits:

- Commit A: `67262d7`
- Commit B: `b8aca9f`
- Commit C: `1240b9c`

### 1. Git Reset --soft

Command:

```bash
git reset --soft HEAD~1
```

Observation:
- HEAD moved back by one commit.
- Commit C was removed from the current branch history.
- Changes remained in the staging area.
- The file was not deleted.

### 2. Git Reset --mixed

Command:

```bash
git reset --mixed HEAD~1
```

Observation:
- HEAD moved back by one commit.
- Changes were removed from the staging area.
- The file remained in the working directory as an untracked file.
- The file was not deleted.

### 3. Git Reset --hard

Command:

```bash
git reset --hard HEAD~1
```

Observation:
- HEAD moved back by one commit.
- Changes were removed from the staging area and working directory.
- The tracked file was deleted because it was introduced by the removed commit.
- The changes were discarded.

### Difference between Reset Types

| Reset Type | HEAD | Staging Area | Working Directory |
|---|---|---|---|
| --soft | Moves back | Changes remain staged | Changes remain |
| --mixed | Moves back | Changes unstaged | Changes remain |
| --hard | Moves back | Changes discarded | Tracked changes discarded |

### Answers

**1. What is the difference between --soft, --mixed and --hard?**

Soft keeps changes staged, mixed keeps changes unstaged, and hard discards tracked changes from the staging area and working directory.

**2. Which one is destructive and why?**

`git reset --hard` is destructive because it discards tracked uncommitted changes from the staging area and working directory.

**3. When would you use each one?**

- Soft: When I want to undo a commit but keep its changes staged.
- Mixed: When I want to undo a commit and review or modify its changes before staging again.
- Hard: When I want to discard unwanted tracked changes completely.

**4. Should we use git reset on already pushed commits?**

Generally, no. Reset rewrites branch history and can cause problems for other collaborators. For shared or pushed commits, git revert is safer.

---

## Task 2: Git Revert – Hands-On

Created three commits:

- Commit X: `e301cd2`
- Commit Y: `a39e54d`
- Commit Z: `0962544`

### Revert Commit Y

Command:

```bash
git revert --no-edit a39e54d
```

New revert commit:

`cd5a1d5`

### Observation

- Git created a new revert commit.
- The changes introduced by Commit Y were reversed.
- The file `file-y.txt` was deleted.
- Commit Y remained in Git history.
- Commits X and Z remained in history.

### Answers

**1. How is git revert different from git reset?**

Git reset moves the current branch pointer backwards, while git revert creates a new commit that reverses the changes introduced by an earlier commit.

**2. Why is revert safer for shared branches?**

It preserves existing commit history and adds a new commit to undo unwanted changes. Other collaborators do not need to deal with rewritten history.

**3. When would you use revert vs reset?**

- Use reset for undoing local commits that have not been shared.
- Use revert for undoing commits that have already been pushed or shared.

---

## Task 3: Reset vs Revert – Comparison

| Comparison | Git Reset | Git Revert |
|---|---|---|
| What it does | Moves branch pointer backwards | Creates a new commit to reverse changes |
| Removes commit from current branch history? | Yes, when resetting past it | No |
| Safe for shared/pushed branches? | Generally no | Yes |
| When to use | Local commit corrections | Undoing shared commits |

---

## Task 4: Branching Strategies

### 1. GitFlow

**How it works:**

GitFlow uses separate branches for development, production releases, features and urgent bug fixes.

Main branches:
- main: Production-ready code.
- develop: Integration of new features.
- feature: Development of new functionality.
- release: Release preparation and testing.
- hotfix: Fixing urgent production issues.

**Flow:**

```text
main
  |
develop
  |
feature branches
  |
release
  |
main
  |
hotfix (when required)
```

**When used:**

Projects with scheduled releases and structured release management.

**Advantages:**
- Organized development workflow.
- Separate release and development activities.
- Supports production hotfixes.

**Disadvantages:**
- More branches to manage.
- Complex merging process.
- Can slow down frequent deployments.

### 2. GitHub Flow

**How it works:**

GitHub Flow uses one main branch and short-lived feature branches. Developers create pull requests, review code and merge approved changes into main.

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
code review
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

**Disadvantages:**
- Requires reliable automated testing.
- Main branch should remain deployable.
- Requires proper code review practices.

### 3. Trunk-Based Development

**How it works:**

Developers frequently integrate small changes into a shared main or trunk branch. Feature branches, when used, are short-lived.

**Flow:**

```text
       short-lived branch
          /       \
main ---●---●-----●---●---●---●
```

**When used:**

Teams following continuous integration and continuous delivery practices.

**Advantages:**
- Frequent code integration.
- Reduces long-lived branch conflicts.
- Faster feedback.
- Simplifies branch management.

**Disadvantages:**
- Requires strong automated testing.
- Requires reliable CI/CD pipelines.
- Feature flags may be needed to control unfinished features.

### Branching Strategy Questions

**1. Which strategy would you use for a startup shipping fast?**

GitHub Flow, because it is simple and supports faster development, reviews and deployments.

**2. Which strategy would you use for a large team with scheduled releases?**

GitFlow, because it provides structured development and release management.

**3. Which strategy does React use?**

React follows a pull-request-based contribution workflow around its main development branch. This resembles GitHub Flow, although it also uses additional release and experimental branches.

Reference: https://github.com/facebook/react

---

## Task 5: Git Commands Reference

The following Git commands were practised and documented:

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

### History and Recovery

```bash
git log --oneline
git reflog
git status
```

---

## Key Learnings

1. Understood the difference between soft, mixed and hard reset.
2. Learned how reset affects HEAD, staging area and working directory.
3. Practised reverting a middle commit without deleting it from history.
4. Understood why revert is safer for shared branches.
5. Learned GitFlow, GitHub Flow and Trunk-Based Development.
6. Understood when different branching strategies are useful.
7. Practised Git history inspection and recovery commands.

## Conclusion

Day 25 helped me understand how to undo Git changes safely and manage branches effectively. I learned that git reset is useful for local history corrections, while git revert is preferred for shared history. I also explored branching strategies used in real-world software development.
