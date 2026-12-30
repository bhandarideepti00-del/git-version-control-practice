# Undoing and Modifying Commits in Git

## 1. Git Restore

### Objective
To understand how to discard unwanted modifications and restore files to their previous committed state.

### Commands
```bash
git restore filename
git restore --staged filename
```

### Explanation
The `git restore` command is used to restore files in the working directory or remove files from the staging area.

- `git restore filename` discards unstaged modifications and restores the file to its last committed version.
- `git restore --staged filename` removes a file from the staging area without deleting its modifications.

### Practical Implementation
Modified a previously committed file and used `git restore` to discard the unwanted changes.

### Observation
The file returned to its last committed state.

## 2. Git Reset

### Objective
To understand how to undo staging operations and move the current branch to an earlier commit.

### Commands
```bash
git reset filename
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

### Explanation
Git reset moves the current branch pointer to a specified commit.

- `--soft`: Moves the branch pointer while keeping changes staged.
- `--mixed`: Moves the branch pointer while keeping changes unstaged. This is the default mode.
- `--hard`: Moves the branch pointer and discards changes in the working directory and staging area.

**Warning:** `git reset --hard` can permanently discard uncommitted work. It should be used carefully.

### Observation
Git reset provides different ways to undo commits and staging operations depending on the required outcome.

## 3. Git Revert

### Objective
To understand how to undo an existing commit without deleting it from repository history.

### Command
```bash
git revert commit-id
```

### Explanation
Git revert creates a new commit that reverses the changes introduced by an earlier commit. Unlike reset, it preserves the existing commit history.

### Practical Implementation and Resulta
Identified a previous commit and used Git revert to create a new commit that reversed its changes.

The following Git operations were performed using separate practice files.

### Git Restore
Modified a committed file and used `git restore` to discard the unstaged changes.

### Git Reset
Practised all three reset modes:

- **Soft reset:** Undid the latest commit while keeping the file staged.
- **Mixed reset:** Undid the commit and moved the file out of the staging area.
- **Hard reset:** Removed the practice commit and discarded the associated file.

### Git Revert
Created a practice commit and reversed it using `git revert`.

The original commit remained in the repository history, while Git generated a new commit to reverse its changes.

### Git Commit Amend
Created a practice commit and modified its commit message using `git commit --amend -m`.

Verified that the latest commit was replaced with an updated commit.

### Observation
Successfully practised different methods of undoing and modifying changes in Git. Understood the difference between resetting repository history and reverting changes through a new commit.

## Conclusion
These practical exercises demonstrated how Git helps developers manage mistakes, recover previous file states, undo commits, and correct commit messages while maintaining a reliable project history.

### Observation
The original commit remained in the history, and a new commit recorded the reversal.

## 4. Modifying the Latest Commit

### Objective
To understand how to correct or update the most recent commit.

### Commands
```bash
git commit --amend
git commit --amend -m "Updated commit message"
```

### Explanation
The `git commit --amend` command modifies the latest commit. It can update the commit message or include additional staged changes.

### Observation
The latest commit was replaced with an updated commit containing the corrected information.

**Note:** Amending a commit changes its commit ID. Avoid amending commits that have already been shared with others unless rewriting history is coordinated.

## Conclusion

Git provides several commands for managing mistakes and modifying repository history. `restore` helps recover files, `reset` moves the branch pointer, `revert` safely reverses earlier commits, and `commit --amend` corrects the latest commit. Understanding these operations helps developers maintain a clean and reliable Git history.