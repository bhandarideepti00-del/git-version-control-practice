# Git Tagging, Branching and Merging

## 1. Git Tagging

### Objective
To understand how Git tags are used to mark important points in repository history.

### Command
```bash
git tag
git tag -a v1.0 -m "First version"
git show v1.0
```

### Explanation
Git tags are used to mark specific commits, commonly for software releases or important milestones. An annotated tag stores additional information such as the tagger, date, and message.

### Practical Implementation
Created an annotated tag named v1.0 to mark an important milestone in the project.

### Observation
The tag provides a convenient way to identify and return to a particular version of the project.

## 2. Git Branching

### Objective
To understand how branches allow developers to work on different features independently.

### Commands
```bash
git branch
git branch feature-branch
git switch feature-branch
```

### Explanation
A branch is an independent line of development. Developers can create branches to implement features or fix bugs without directly modifying the main branch.

### Practical Implementation
Created and switched to a new branch named feature-branch.

### Observation
The new branch allowed changes to be developed separately from the main branch.

## 3. Branching Effectively

### Objective
To understand how to organise branches for efficient software development.

### Explanation
Effective branching involves creating separate branches for individual features, improvements, and bug fixes. Meaningful branch names make project management easier.

### Example Branch Names
- feature/login-system
- feature/user-interface
- bugfix/navigation-error
- documentation/git-guide

### Practical Implementation
Created a feature branch to work on an independent project improvement.

### Observation
Organised branching makes development easier to manage and reduces unnecessary changes to the main branch.

## 4. Git Merging

### Objective
To understand how changes from one branch can be integrated into another branch.

### Commands
```bash
git switch main
git merge feature-branch
```

### Explanation
Git merging combines changes from different branches. It allows developers to integrate completed features into the main development branch.

### Practical Implementation
Merged the feature-branch into the main branch after completing the feature.

### Observation
The changes developed in the feature branch became part of the main branch.

## 5. Merge Conflicts

### Objective
To understand why merge conflicts occur and how to resolve them.

### Explanation
A merge conflict occurs when Git cannot automatically combine changes from different branches, commonly because the same part of a file has been modified differently.

### Commands
```bash
git merge feature-branch
git status
```

### Conflict Resolution
Git identifies conflicting sections using markers:

```text
<<<<<<< HEAD
Changes from the current branch
=======
Changes from the incoming branch
>>>>>>> feature-branch
```

The developer must manually decide which changes to keep, edit the file, and remove the conflict markers.

### Practical Implementation
Created conflicting changes in two branches, attempted to merge them, and resolved the conflict manually.

### Actual Practical Exercise

**File used:** `02-branching-and-merging/conflict-demo.txt`

Created two branches with different modifications to the same line:

- **Main branch:** `Current status: Updates from main branch`
- **Feature branch:** `Current status: Updated from feature branch`

Attempted to merge the feature branch into main. Git detected a conflict because both branches modified the same line differently.

Resolved the conflict manually with the following final content:

```text
Git Merge Conflict Demonstration

Current status: Conflict resolved after reviewing both branch changes.
```

**Commands executed:**

```bash
git switch main
git merge feature/conflict-resolution
git status
git add 02-branching-and-merging/conflict-demo.txt
git commit -m "Resolve merge conflict between main and feature branch"
git push
```

**Result:** Successfully resolved the merge conflict and pushed the merge commit to GitHub.

**Commit evidence:** `8a8932f` – Resolve merge conflict between main and feature branch.

### Observation
Successfully resolved the conflict and completed the merge.

## Conclusion
Git tagging, branching, and merging help developers organise project versions, develop features independently, and integrate changes. Understanding merge conflict resolution is essential when collaborating on shared projects.