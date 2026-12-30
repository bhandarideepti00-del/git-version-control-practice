# Viewing Modified Files, File Changes and Specific Commits

## 1. Viewing Modified Files

### Objective
To identify files that have been modified, added, or deleted in a Git repository.

### Command
```bash
git status
```

### Explanation
The `git status` command displays the current state of the working directory and staging area. It identifies modified files, untracked files, and changes ready to be committed.

### Practical Implementation
Modified the existing README.md file by adding additional information and executed `git status`.

### Observation
Git identified README.md as a modified file because its current contents differed from the last committed version.

## 2. Viewing File Changes

### Objective
To examine the exact differences between the current working directory and the last committed version of a file.

### Command
```bash
git diff
```

### Explanation
The `git diff` command displays the line-by-line differences between the working directory and the staging area. It helps identify what has been added or removed from a file.

### Practical Implementation
Modified README.md and executed `git diff` to inspect the changes.

### Observation
Git displayed the modified lines, using a plus (+) sign for additions and a minus (-) sign for deletions.

### Additional Command
```bash
git diff --staged
```

This command displays changes that have already been added to the staging area but have not yet been committed.

## 3. Viewing a Specific Commit

### Objective
To inspect the details and changes associated with a particular commit.

### Command
```bash
git show <commit-hash>
```

### Explanation
The `git show` command displays information about a specific commit, including its commit hash, author, date, commit message, and the changes introduced by that commit.

### Practical Implementation
Executed `git log --oneline` to identify a commit hash and then used `git show` to inspect that particular commit.

### Observation
Git displayed the metadata and file changes associated with the selected commit, allowing the contents of previous snapshots to be examined.

## Conclusion
These Git commands help developers monitor file modifications, understand differences between file versions, and inspect the history of individual commits.