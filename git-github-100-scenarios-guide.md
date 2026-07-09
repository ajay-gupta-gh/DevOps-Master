
# 📚 GIT & GITHUB: 100 REAL-WORLD SCENARIOS
## Complete Interview Guide with Solutions & Cross-Questions

---

## 📋 Table of Contents

1. [Git Basics & Configuration](#section-1-git-basics--configuration-1-15)
2. [Branching & Merging](#section-2-branching--merging-16-30)
3. [Rebasing & Interactive Rebase](#section-3-rebasing--interactive-rebase-31-40)
4. [Stashing Changes](#section-4-stashing-changes-41-48)
5. [Undoing & Reverting](#section-5-undoing--reverting-49-60)
6. [Remote Operations](#section-6-remote-operations-61-70)
7. [GitHub Workflows & PRs](#section-7-github-workflows--prs-71-82)
8. [Conflict Resolution](#section-8-conflict-resolution-83-90)
9. [Submodules & Advanced](#section-9-submodules--advanced-git-91-100)
10. [Bonus: Get Single File from Any Commit](#bonus-get-single-file-from-any-commit)

---

# SECTION 1: GIT BASICS & CONFIGURATION (1-15)

## Scenario 1: First Time Setup - User Identity

**Problem:** You committed code but it's showing as from "root" or wrong user. Need to configure Git identity properly.

**Visual Output:**
```bash
$ git config --list --show-origin
# Output showing config file locations:
file:.git/config            user.name=John Doe
file:.git/config            user.email=john@example.com
file:/etc/gitconfig         system-wide config
file:~/.gitconfig           global config
```

**Solutions:**

```bash
# 1. Global configuration (applies to all repos for this user)
git config --global user.name "John Doe"
git config --global user.email "john.doe@company.com"

# 2. Repository-specific (only for current repo)
git config --local user.name "John Doe"
git config --local user.email "john.doe@company.com"

# 3. Verify configuration
git config --list
git config user.name
git config user.email

# 4. For corporate environments, use organization email
git config --global user.email "john.doe@company.com"
```

**Cross-Question:**
> Q: Where does Git store this config?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT CONFIG LEVELS (Priority: Low to High)        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. System-wide    → /etc/gitconfig or C:\Program Files\Git\etc\    │
│                      (Requires admin access)                        │
│                                                                     │
│  2. Global         → ~/.gitconfig (home directory)                  │
│                      Windows: C:\Users\<user>\.gitconfig            │
│                      Mac/Linux: ~/.gitconfig                        │
│                                                                     │
│  3. Local          → .git/config (in repository)                    │
│                      (Current repo only)                            │
│                                                                     │
│  Priority: Local > Global > System                                  │
│  Git uses the highest priority config that exists                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 2: Understanding Git Status Output

**Problem:** `git status` shows confusing characters and you're not sure what they mean.

**Visual Output:**
```bash
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)

        modified:   app.js
        modified:   styles.css

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        NEW.md
        images/logo.png

Changes staged for commit:
  (use "git restore --staged <file>..." to unstage)

        deleted:   old-file.txt
        new file:  config.yaml

No commits yet (empty repository)
```

**Detailed Breakdown:**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT STATUS VISUALIZATION                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐        │
│  │   COMMIT     │◄───│    STAGE     │◄───│  WORKING     │        │
│  │   (HEAD)     │     │   (Index)    │     │  Directory   │        │
│  │              │     │              │     │              │        │
│  │  - app.js ✓  │     │  + config ✓  │     │  ~ app.js    │        │
│  │  - styles ✓  │     │  - old.txt ✓ │     │  ~ styles    │        │
│  │              │     │              │     │  ? NEW.md    │        │
│  │              │     │              │     │  ? logo.png  │        │
│  └──────────────┘     └──────────────┘     └──────────────┘        │
│       │                    │                    │                   │
│       │                    │                    │                   │
│       │   git reset HEAD   │   git add          │                   │
│       │◄───────────────────┼───────────────────┘                   │
│       │                    │                                        │
│       │    git restore     │                                        │
│       │◄───────────────────┘                                        │
│                                                                     │
│  LEGEND: ✓ = Will be committed, ~ = Modified, ? = Untracked        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    FILE STATES EXPLAINED                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  modified:       → File was changed, staged for commit              │
│  Untracked:      → New file, Git doesn't know about it              │
│  deleted:        → File was removed, staged for commit              │
│  new file:       → Newly added file in staging                      │
│                                                                     │
│  Shorthand:                                                     │
│  M = Modified    A = Added        D = Deleted                       │
│  R = Renamed     C = Copied       U = Unmerged (conflict)           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Cross-Question:**
> Q: What's the difference between `git status -s` and `git status`?

```bash
# Short format (more compact)
$ git status -s
 M app.js           # Modified in working directory
MM feature.js       # Modified in staging AND working directory
M  config.yaml      # Modified and staged (ready to commit)
?? new-file.txt     # Untracked file
D  old-file.txt     # Deleted file
A  new-addition.md  # Added to staging

# Two columns:
# Column 1: Staging area status
# Column 2: Working directory status
```

---

## Scenario 3: Setting Up Aliases for Faster Commands

**Problem:** Tired of typing long Git commands repeatedly.

**Solution:**
```bash
# Create useful aliases
git config --global alias.st "status -s"           # Short status
git config --global alias.co "checkout"            # Checkout
git config --global alias.br "branch"              # Branch
git config --global alias.ci "commit"              # Commit
git config --global alias.unstage "reset HEAD --"  # Unstage files
git config --global alias.last "log -1 HEAD"       # Show last commit
git config --global alias.lg "log --oneline --graph --decorate --all"  # Nice log

# Usage examples:
git st                    # Short status
git last                  # Show last commit details
git lg                    # Pretty graph log

# Shell alias (works outside Git)
alias gs='git status -s'
alias gl='git log --oneline'
alias gp='git push'
```

---

## Scenario 4: Ignoring Files But They're Already Tracked

**Problem:** Added files to `.gitignore` but they're still being tracked.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    WHY .GITIGNORE DOESN'T WORK                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  WORKFLOW:                                                          │
│                                                                     │
│  1. Create file → 2. Git sees it → 3. Add to .gitignore → 4. ??    │
│                                                                     │
│  Problem: Once Git tracks a file, .gitignore doesn't affect it!    │
│                                                                     │
│  SOLUTION:                                                          │
│                                                                     │
│  Step 1: Remove from Git tracking (but keep the file)              │
│  git rm --cached sensitive-file.txt                                 │
│                                                                     │
│  Step 2: Commit the removal                                         │
│  git commit -m "Stop tracking sensitive-file.txt"                   │
│                                                                     │
│  Step 3: Now .gitignore will work!                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Complete Solution:**
```bash
# Check current tracked files
git ls-files | grep -E "node_modules|\.env|secrets"

# Remove from tracking (keep file locally)
git rm --cached .env
git rm --cached -r node_modules/

# Commit the change
git commit -m "Remove node_modules and .env from tracking"

# Verify .gitignore is working
git status  # These files should now show as untracked, not tracked

# If you need to remove ALL cached files and refresh
git rm -r --cached .
git add .
git commit -m "Refresh tracked files based on .gitignore"
```

---

## Scenario 5: Committing with Message from Editor

**Problem:** Commit message editor opens and you're not sure how to use it properly.

**Visual Output - Editor Opens:**
```
# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.

# On branch main
# Changes to be committed:
#       modified:   app.js
#       modified:   styles.css
#
# --------------------- Write your message ABOVE this line ---------------
# --------------------- Don't touch BELOW this line ----------------------
```

**Solution:**
```bash
# Method 1: Single line commit (easiest)
git commit -m "Add user authentication feature"

# Method 2: Multi-line commit (better for complex changes)
git commit -m "Add user authentication feature

- Implemented JWT-based auth
- Added login/logout endpoints
- Created middleware for protected routes
- Added tests for auth flow

Fixes #123"

# Method 3: Use editor
git commit
# Opens editor, write message, save and close

# Editor tips:
# - Lines starting with # are comments (ignored)
# - First line = title (50 chars max recommended)
# - Empty line required before body text
# - Body text = detailed explanation
```

---

## Scenario 6: Amending the Last Commit Message

**Problem:** Just committed with wrong message. Need to fix it before pushing.

**Solution:**
```bash
# Fix the last commit message
git commit --amend -m "Correct commit message"

# Or open in editor
git commit --amend
# Changes the LAST commit only

# ⚠️ WARNING: Don't amend if already pushed to shared branch!
# Amending rewrites history!
```

**Cross-Question:**
> Q: What's the difference between `git commit --amend` and `git revert`?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AMEND vs REVERT                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  git commit --amend                                                 │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  BEFORE:          AFTER:                                       │  │
│  │  A → B → C        A → B → C' (rewritten!)                     │  │
│  │                   ^                                            │  │
│  │                   └── New commit replaces C                    │  │
│  │                                                               │  │
│  │  ✗ DON'T do if C was pushed to shared branch!                 │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  git revert C                                                       │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  BEFORE:          AFTER:                                       │  │
│  │  A → B → C        A → B → C → D (new commit that undoes C)    │  │
│  │                                                               │  │
│  │  ✓ SAFE: Original history preserved                           │  │
│  │  ✓ Use for shared/public branches                             │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 7: Viewing Commit History

**Problem:** Need to understand the history of changes in a repository.

**Visual Output:**
```bash
$ git log --oneline --graph --all -20
*   a1b2c3d (HEAD -> main, origin/main) Merge branch 'feature'
|\  
| * d4e5f6g (feature) Add authentication
| * e7f8g9h Fix login bug
* | f0g1h2i Add homepage
|/  
* i2j3k4l Initial commit
```

**Advanced Log Commands:**
```bash
# Pretty one-liner per commit
git log --oneline

# With graph visualization
git log --graph --oneline --all

# Show last N commits
git log -5

# Show commits by author
git log --author="John Doe"

# Show commits in date range
git log --since="2024-01-01" --until="2024-01-31"

# Show commits affecting specific file
git log --follow -- path/to/file

# Show commit stats (files changed, lines added/removed)
git log --stat

# Show diff for each commit
git log -p

# Pretty formats
git log --pretty=format:"%h - %an, %ar : %s"
git log --pretty=format:"%C(yellow)%h%Creset - %C(cyan)%an%Creset: %s"
```

**Cross-Question:**
> Q: What does `%h`, `%an`, etc. mean in `--pretty=format`?

```bash
# Common format specifiers:
# %H  - Commit hash (full)
# %h  - Commit hash (short)
# %an - Author name
# %ae - Author email
# %ad - Author date
# %ar - Author date (relative)
# %s  - Subject (commit message)
# %b  - Body (commit body)
# %d  - Ref names (branches, tags)
# %p  - Parent hashes (short)
# %Cred - Red color
# %Cgreen - Green color
# %Cblue - Blue color

# Example with colors
git log --pretty=format:"%C(yellow)%h%Creset %C(green)%an%Creset %C(blue)%ar%Creset - %s"
```

---

## Scenario 8: Finding Who Changed a Line

**Problem:** A line of code has a bug. Need to find who wrote it and when.

**Solution:**
```bash
# Basic blame
git blame path/to/file.txt

# Output:
# ^1a2b3c4 (John Doe  2024-01-15 10:30) 1: First line
# a1b2c3d5 (Jane Smith 2024-01-16 14:20) 2: Second line
# b2c3d4e6 (John Doe  2024-01-17 09:15) 3: Third line

# Blame specific line range
git blame -L 10,20 path/to/file.txt

# Ignore whitespace changes
git blame -w path/to/file.txt

# Show email instead of name
git blame --porcelain path/to/file.txt

# Blame with original commit (follows renames)
git blame -M path/to/file.txt
```

**Cross-Question:**
> Q: `git blame` shows wrong person because code was copied. What do you do?

```bash
# Use -M to find moved/copied lines within the file
git blame -M path/to/file.txt

# Use -C to find lines moved from other files
git blame -C -C path/to/file.txt

# Example output with -C:
# b2c3d4e (Jane Smith 2024-01-17) 10: function example() {
# b2c3d4e (Jane Smith 2024-01-17) 11:   // This line was actually copied from utils.js
```

---

## Scenario 9: Checking What Changed in a Commit

**Problem:** Need to see exactly what files were changed in a specific commit.

**Solution:**
```bash
# Show files changed in a commit
git show --stat HEAD
git show --stat abc1234

# Show detailed diff
git show abc1234

# Show only file names
git show --name-only abc1234

# Show only status (added, modified, deleted)
git show --name-status abc1234

# Output:
# commit abc1234 (HEAD -> main)
# Author: John Doe <john@example.com>
# Date:   Mon Jan 15 10:30:00 2024
#
#     Add user authentication feature
#
#  app/auth.js     | 150 +++++++++++++++++++++++++++++++++++++
#  app/auth.css    |  20 +++++++
#  tests/auth.test |  80 ++++++++++++++++
#  3 files changed, 250 insertions(+)
```

---

## Scenario 10: Understanding Git Diff Output

**Problem:** `git diff` output is confusing. Need to understand the format.

**Visual Output:**
```bash
$ git diff app.js
diff --git a/app.js b/app.js
index 1234567..89abcdef 100644
--- a/app.js              # Old version (before)
+++ b/app.js              # New version (after)
@@ -1,5 +1,7 @@           # Range: -old lines, +new lines
 function hello() {
-  console.log("Hello");  # - means line removed
+  console.log("Hello World");  # + means line added
+  console.log("Welcome");      # + new line added
   return true;
 }
\ No newline at end of file
```

**Detailed Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT DIFF FORMAT                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  diff --git a/app.js b/app.js                                       │
│  │         │    │    │                                              │
│  │         │    │    └── New filename (after change)                │
│  │         │    └── Old filename (before change)                    │
│  │         └── "a/" and "b/" are staging placeholders              │
│  └── Git's standard diff format indicator                           │
│                                                                     │
│  index 1234567..89abcdef 100644                                     │
│  │         │           │      │                                     │
│  │         │           │      └── File mode (100644 = regular file)│
│  │         │           └── SHA of new version                      │
│  │         └── SHA of old version                                   │
│  └── Blob SHA in the index                                          │
│                                                                     │
│  --- a/app.js  (minus = "before" or "old")                         │
│  +++ b/app.js  (plus = "after" or "new")                           │
│                                                                     │
│  @@ -1,5 +1,7 @@                                                    │
│  │    │    │                                                        │
│  │    │    └── End line number in NEW version                      │
│  │    └── Start line number in NEW version                         │
│  └── Start line number in OLD version                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution - Different Diff Types:**
```bash
# Compare working directory to staging
git diff

# Compare staging to last commit
git diff --cached
git diff --staged

# Compare working directory to last commit
git diff HEAD

# Compare two branches
git diff main..feature

# Compare specific commits
git diff abc1234..def5678

# Compare file between commits
git diff HEAD~3 -- path/to/file.txt

# Side-by-side diff
git diff --word-diff=porcelain

# Just show filenames that changed
git diff --name-only
git diff --name-status
```

---

## Scenario 11: Creating and Using Git Tags

**Problem:** Need to mark a specific commit as a release version.

**Solution:**
```bash
# Create lightweight tag (just a name)
git tag v1.0.0

# Create annotated tag (with message, recommended)
git tag -a v1.0.0 -m "Release version 1.0.0 with bug fixes"

# Tag a specific commit
git tag -a v0.9.0 abc1234 -m "Beta release"

# List all tags
git tag
git tag -l "v1.*"

# Show tag details
git show v1.0.0

# Push tags to remote (Git doesn't push tags by default!)
git push origin v1.0.0
git push origin --tags  # Push all tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

**Visual Output:**
```bash
$ git tag -a v1.0.0 -m "First stable release"
$ git log --oneline -5
abc1234 (HEAD -> main, tag: v1.0.0) Add final features
def5678 Fix critical bug
ghi9012 Add user profile
jkl3456 Add login form
mno7890 Initial commit
```

---

## Scenario 12: Cleaning Up Untracked Files

**Problem:** Working directory has many untracked files you want to remove or see.

**Solution:**
```bash
# Preview what would be deleted (dry run)
git clean -n

# Actually delete untracked files (be careful!)
git clean -f

# Delete untracked files in specific directory
git clean -f path/to/directory

# Delete untracked files AND directories
git clean -fd

# Delete ignored files too (like node_modules)
git clean -fx

# Interactive mode (asks before each deletion)
git clean -fi

# Common safety measures
git clean -f -n      # Preview first
git clean -f         # Then actually delete
```

**Cross-Question:**
> Q: How do you recover deleted files with `git clean`?

```bash
# ⚠️ You CAN'T recover files deleted with git clean!
# That's why you should:
# 1. Always preview with -n first
# 2. Use --dry-run
# 3. Stage important files before running git clean

# PREVENTION: Before cleaning, stash or commit your changes
git add .
git stash   # Save temporarily
git clean -fdx  # Now it's safe
git stash pop  # Restore your files
```

---

## Scenario 13: Viewing Staged vs Unstaged Changes

**Problem:** Made changes to several files, some staged, some not. Need to see the difference clearly.

**Solution:**
```bash
# See unstaged changes (working directory vs staging)
git diff

# See staged changes (staging vs last commit)
git diff --cached
git diff --staged

# See both staged AND unstaged
git diff HEAD

# Specific file
git diff path/to/file.txt

# Compare staging to a specific commit
git diff --cached abc1234

# Show changes with word-level diff (not just line)
git diff --word-diff=porcelain

# Compact output
git diff --stat
```

**Visual Example:**
```bash
$ git status
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   app.js
        new file:   config.yaml

Changes not staged for commit:
  (use "git add <file>..." to unstage)
        modified:   styles.css

$ git diff --cached  # Shows what's in staging (app.js and config.yaml changes)
$ git diff           # Shows unstaged changes (styles.css)
$ git diff HEAD      # Shows ALL changes (staged + unstaged)
```

---

## Scenario 14: Understanding .git Directory Structure

**Problem:** Need to understand what each directory and file in .git does.

**Visual Output:**
```bash
$ ls -la .git/
total 48
drwxr-xr-x  2 user  staff  1600 Jan 15 10:30 .
drwxr-xr-x  2 user  staff  1600 Jan 15 10:30 .
drwxr-xr-x  2 user  staff  1600 Jan 15 10:30 ..
-rw-r--r--  1 user  staff   220 Jan 15 10:30 config          # Repo config
-rw-r--r--  1 user  staff    83 Jan 15 10:30 description      # Repo description
-rw-r--r--  1 user  staff   107 Jan 15 10:30 HEAD             # Current branch ref
drwxr-xr-x  2 user  staff  1600 Jan 15 10:30 hooks/          # Git hooks
drwxr-xr-x  4 user  staff  1600 Jan 15 10:30 info/           # Info
drwxr-xr-x  6 user  staff  1600 Jan 15 10:30 objects/        # Object database
-rw-r--r--  1 user  staff   410 Jan 15 10:30 index            # Staging area
drwxr-xr-x  1 user  staff  1600 Jan 15 10:30 logs/           # Ref logs
drwxr-xr-x  6 user  staff  1600 Jan 15 10:30 refs/           # Branch/tag refs
```

**Detailed Breakdown:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    .GIT STRUCTURE EXPLAINED                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  .git/objects/     → Git's database (all commits, files, etc.)      │
│                     Each object identified by SHA-1 hash            │
│                     Objects: blob, tree, commit, tag                │
│                                                                     │
│  .git/refs/        → Branch and tag references                      │
│                     Heads: refs/heads/* (branches)                  │
│                     Tags: refs/tags/* (tags)                        │
│                     Remotes: refs/remotes/* (remote branches)       │
│                                                                     │
│  .git/HEAD         → Current position (which branch/commit)         │
│                     Contains: ref: refs/heads/main (or commit SHA)  │
│                                                                     │
│  .git/index        → Staging area (binary file)                     │
│                     Tracks which files are staged                   │
│                                                                     │
│  .git/config       → Repository-specific settings                   │
│                                                                     │
│  .git/hooks/       → Custom scripts that run on Git events          │
│                     Examples: pre-commit, post-merge, pre-push      │
│                                                                     │
│  .git/logs/        → Reference logs (who, when, what)               │
│                     Shows history of branch movements               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    GIT OBJECT TYPES                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  blob   → File content (just the data, no filename)                 │
│  tree   → Directory listing (names + permissions + blob/tree refs)  │
│  commit → Snapshot + author + message + parent commits + tree ref   │
│  tag    → Named reference to a commit (annotated tags)              │
│                                                                     │
│  RELATIONSHIP:                                                       │
│                                                                     │
│  commit ──► tree ──► blob (file content)                            │
│       │        │                                                   │
│       │        └─► tree (subdirectory)                              │
│       │               │                                             │
│       │               └─► blob (another file)                       │
│       │                                                           │
│       └─► parent commit (previous commit)                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 15: Setting Up Git Auto-Correct

**Problem:** Tired of typing `git status` and hitting enter just to realize you meant `git stash`.

**Solution:**
```bash
# Enable auto-correct (waits 1.5 seconds before executing)
git config --global help.autocorrect always

# Now if you type:
git stats
# Git suggests: "git stash?" and waits
# If you hit enter within 1.5s, executes git stash

# More examples:
git commti -m "fix"  # Suggests: "git commit?"
git pul              # Suggests: "git pull?"
git breanch          # Suggests: "git branch?"

# Turn off auto-correct
git config --global help.autocorrect never
```

---

# SECTION 2: BRANCHING & MERGING (16-30)

## Scenario 16: Creating and Switching Branches

**Problem:** Need to create a new feature branch for development.

**Solution:**
```bash
# Create and switch in one command (modern way)
git switch -c feature/user-auth
# OR
git checkout -b feature/user-auth

# Create without switching
git branch feature/user-auth

# Switch to existing branch
git switch main
# OR
git checkout main

# List all branches
git branch           # Local branches
git branch -a        # All (local + remote)
git branch -vv       # Show tracking relationship

# See current branch
git branch --show-current
# OR
git symbolic-ref --short HEAD
```

**Visual Output:**
```bash
$ git branch
* main                 # * = current branch
  feature/user-auth    # Feature branch exists
  feature/payments     # Another feature branch
  hotfix/login-bug     # Hotfix branch

$ git branch -vv
main                  abc1234 [origin/main] Add homepage
feature/user-auth     def5678 Add auth middleware
feature/payments      ghi9012 Add Stripe integration
#                │       │            │
#                │       │            └── Upstream branch + ahead/behind count
#                │       └── Last commit on branch
#                └── Current branch
```

---

## Scenario 17: Understanding Branch Tracking

**Problem:** Not sure what's the difference between local and remote branches.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    LOCAL vs REMOTE BRANCHES                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  LOCAL (your machine)          REMOTE (origin)                      │
│  ┌────────────────────┐        ┌────────────────────┐              │
│  │  main              │◄───────│  origin/main       │              │
│  │  (your local main) │  push  │  (GitHub/GitLab)   │              │
│  └────────────────────┘        └────────────────────┘              │
│           │                                                       │
│           └── git fetch updates origin/main but doesn't            │
│               update your local main                               │
│                                                                     │
│  TRACKING:                                                          │
│                                                                     │
│  Your local "main" tracks "origin/main"                            │
│  git status shows: "Your branch is up to date with 'origin/main'"  │
│                                                                     │
│  Commands:                                                          │
│  git branch -vv  → Show tracking relationship                       │
│  git push -u     → Set upstream tracking when pushing               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# Set upstream tracking when pushing (first time)
git push -u origin feature-branch
# OR
git push --set-upstream origin feature-branch

# After this, you can just use:
git push   # No need to specify remote/branch

# Check tracking status
git branch -vv
# Output shows if branch tracks a remote

# Change upstream
git branch --set-upstream-to=origin/feature-branch
# OR
git branch -u origin/feature-branch
```

---

## Scenario 18: Deleting Branches Safely

**Problem:** Finished with a feature branch. Need to delete it properly.

**Solution:**
```bash
# Delete local branch (only if merged!)
git branch -d feature/user-auth

# Force delete local branch (even if not merged - careful!)
git branch -D feature/user-auth

# Delete remote branch
git push origin --delete feature/user-auth

# Delete all merged branches except main
git branch --merged main | grep -v "main" | xargs git branch -d

# Delete all local branches except main and develop
git branch | grep -vE "(main|develop)" | xargs git branch -D

# Confirm before deleting (interactive)
git branch -d -i feature/old-feature
```

**Cross-Question:**
> Q: What happens if you try to delete a branch that isn't merged?

```bash
$ git branch -d feature/not-merged
error: The branch 'feature/not-merged' is not fully merged.
If you are sure you want to delete it, run 'git branch -D feature/not-merged'.

# Options:
# 1. Merge it first
git checkout main
git merge feature/not-merged
git branch -d feature/not-merged

# 2. Force delete (your changes will be lost!)
git branch -D feature/not-merged

# 3. Save changes first (if you need them)
git checkout -b backup-branch feature/not-merged
git branch -d feature/not-merged
```

---

## Scenario 19: Fast-Forward Merge

**Problem:** Understanding when Git does a fast-forward merge vs a regular merge.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    FAST-FORWARD MERGE                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BEFORE:                                                            │
│                                                                     │
│  main ─── A ─── B                                                    │
│               │                                                      │
│               └── feature (B is latest on feature)                  │
│                                                                     │
│  SITUATION: feature is AHEAD of main, no new commits on main        │
│                                                                     │
│  AFTER git merge feature (from main):                               │
│                                                                     │
│  main ─── A ─── B (feature branch becomes main)                     │
│                              │                                      │
│                              └── HEAD now points to B               │
│                              No new commit created!                  │
│                              This is "fast-forward"                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    REGULAR MERGE (not fast-forward)                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BEFORE:                                                            │
│                                                                     │
│  main ─── A ─── B                                                   │
│               │       │                                             │
│               │       └── new commits on main                       │
│               │                                                       │
│               └── C ── D (feature branch)                           │
│                                                                     │
│  SITUATION: Both branches have new commits!                         │
│                                                                     │
│  AFTER git merge feature (from main):                               │
│                                                                     │
│  main ─── A ─── B ──── M (merge commit)                             │
│               │       │      │                                      │
│               │       │      └── New merge commit                   │
│               │       │              (has 2 parents: B and D)       │
│               │       │                                               │
│               │       └── C ── D                                    │
│               │              │                                      │
│               └── new commits                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# Fast-forward only (no merge commit)
git merge feature-branch --ff-only

# Force merge commit even if fast-forward is possible
git merge feature-branch --no-ff

# Merge with strategy
git merge -s recursive -X theirs feature-branch  # Prefer their changes
git merge -s recursive -X ours feature-branch    # Prefer our changes
```

---

## Scenario 20: Merging with Conflicts

**Problem:** Merge creates conflicts and you're not sure how to resolve them.

**Visual Output:**
```bash
$ git merge feature/payments
Auto-merging app.js
CONFLICT (content): Merge conflict in app.js
Automatic merge failed; fix conflicts and then commit the result.
```

**Conflict in File:**
```javascript
<<<<<<< HEAD
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}
=======
function calculateTotal(items, tax = 0.1) {
  return items.reduce((sum, item) => sum + item.price, 0) * (1 + tax);
}
>>>>>>> feature/payments
```

**Resolution Steps:**
```bash
# Step 1: See conflicted files
git status

# Step 2: Edit conflicted file, choose one option:
# Option A: Keep our changes (HEAD)
git checkout --ours path/to/file

# Option B: Keep their changes (branch being merged)
git checkout --theirs path/to/file

# Option C: Manually resolve
# Open file, delete conflict markers, keep what you want

# Step 3: Add resolved file
git add path/to/file

# Step 4: Complete merge
git commit

# Or abort if you want to start over
git merge --abort
```

**Advanced Conflict Resolution:**
```bash
# Use merge tool
git mergetool

# Resolve using theirs (for specific file)
git checkout --theirs app.js
git add app.js

# Resolve using ours (for specific file)
git checkout --ours app.js
git add app.js

# Keep both changes (manual editing)
# Edit the file, remove <<< === >>> markers, keep both changes

# Mark as resolved (no need to edit)
git add -u
git commit -m "Merge branch 'feature/payments'"
```

---

## Scenario 21: Understanding Merge Strategies

**Problem:** Need to choose the right merge strategy for different situations.

**Solution:**
```bash
# Default (recursive) - good for most cases
git merge feature-branch

# Resolve - for binary files or simple conflicts
git merge -s resolve feature-branch

# Octopus - merge multiple branches at once
git merge feature1 feature2 feature3

# Ours - keep our version, ignore theirs
git merge -s ours feature-branch

# Subtree - merge one repo into subdirectory
git merge -s subtree other-repo/branch

# With option to prefer our/theirs changes
git merge -X ours feature-branch   # Prefer our changes
git merge -X theirs feature-branch # Prefer their changes

# Rebase instead of merge (linear history)
git rebase feature-branch
```

**When to Use What:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    MERGE STRATEGY GUIDE                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Strategy      │ When to Use                   │ Caution            │
│  ────────────  │ ────────────────────────────  │ ────────────────   │
│  recursive     │ Normal merges (default)       │ Complex merging    │
│  resolve       │ When recursive fails          │ Limited cases      │
│  octopus       │ Merging multiple branches     │ No conflicts       │
│  ours          │ When you know YOUR version    │ Loses their work   │
│  subtree       │ One repo inside another       │ Complex structure  │
│  rebase        │ Linear history, clean merges  │ Don't rebase pub!  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 22: Comparing Branches

**Problem:** Need to see the difference between two branches.

**Solution:**
```bash
# See commits in feature but not in main
git log main..feature

# See files that differ
git diff main..feature --name-only

# See full diff between branches
git diff main..feature

# See files changed in feature (what will be merged)
git diff main...feature --name-only

# Show branch relationships
git log --oneline --graph main...feature

# Compare with remote branch
git diff main origin/feature
```

**Visual Output:**
```bash
$ git log main..feature --oneline
abc1234 Add payment gateway
def5678 Fix payment validation
ghi9012 Update payment UI

$ git diff main..feature --stat
 app/payment.js    | 150 +++++++++++++++++++++++++++++
 app/payment.css   |  30 +++++++++++
 tests/payment.test.js |  80 +++++++++++++++++
 3 files changed, 260 insertions(+)
```

---

## Scenario 23: Renaming Branches

**Problem:** Need to rename a branch (maybe named incorrectly).

**Solution:**
```bash
# Rename current branch
git branch -m new-name
git branch -m old-name new-name

# Rename and update remote
git branch -m old-name new-name
git push origin --delete old-name
git push origin -u new-name

# Check if name exists before renaming
git branch -a | grep new-name
```

---

## Scenario 24: Finding Branches with Unmerged Commits

**Problem:** Not sure which branches have commits not yet merged to main.

**Solution:**
```bash
# Find branches that have not been merged to main
git branch --no-merged main

# Find branches that ARE merged to main
git branch --merged main

# Check ahead/behind status
git branch -vv

# See commits that would be merged
git log main..HEAD

# For remote branches
git branch -r --no-merged origin/main

# Clean up merged branches
git branch --merged main | grep -v "main" | xargs git branch -d
```

---

## Scenario 25: Creating Branch from Specific Commit

**Problem:** Need to start a branch from an older commit (maybe for a hotfix).

**Solution:**
```bash
# Create branch from current HEAD
git branch hotfix/v1.0.1

# Create branch from specific commit
git branch hotfix/v1.0.1 abc1234
git checkout -b hotfix/v1.0.1 abc1234

# Create branch from 3 commits ago
git branch fix-from-past HEAD~3

# Create branch from tag
git branch release-from-tag v1.0.0

# Create branch from remote branch
git branch bugfix origin/main
git checkout -b bugfix origin/main
```

---

## Scenario 26: Pruning Old Remote Branches

**Problem:** Remote branches were deleted but your local still shows them.

**Visual Output:**
```bash
$ git branch -a
  main
  feature/old-feature   # Still shows locally but deleted on remote!
  remotes/origin/main
  remotes/origin/feature/old-feature  # Stale reference!
```

**Solution:**
```bash
# See what would be pruned (dry run)
git remote prune origin --dry-run

# Actually prune stale remote references
git remote prune origin

# Or fetch with pruning (faster)
git fetch --prune

# Set up auto-prune for all fetches
git config --global fetch.prune true

# Prune all remotes
git remote prune --all
```

**Cross-Question:**
> Q: What's the difference between `git fetch` and `git pull`?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FETCH vs PULL                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  git fetch                                                          │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  Downloads commits from remote                                 │  │
│  │  Updates remote-tracking branches (origin/main, etc.)          │  │
│  │  Does NOT modify your working directory                        │  │
│  │  Does NOT merge anything                                       │  │
│  │  Safe operation - just downloads info                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  git pull = git fetch + git merge                                   │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  Downloads commits from remote                                 │  │
│  │  Updates remote-tracking branches                             │  │
│  │  IMMEDIATELY merges into your current branch                   │  │
│  │  May create merge conflicts!                                   │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  RECOMMENDATION: Use git fetch + git status to review before merge  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 27: Setting Default Push Branch

**Problem:** Push wants to create a new remote branch instead of updating existing.

**Solution:**
```bash
# Set push default to current branch name
git config --global push.default current

# Or set to upstream (tracking)
git config --global push.default upstream

# For specific repository, use remote ref
git config remote.origin.push refs/heads/*:refs/heads/*

# Verify config
git config --get push.default

# If you want to set for a single push
git push -u origin HEAD  # Push current branch with same name
```

---

## Scenario 28: Git Worktree - Multiple Working Directories

**Problem:** Need to work on two branches simultaneously without switching.

**Solution:**
```bash
# See current worktrees
git worktree list

# Create new worktree (directory) for a branch
git worktree add ../feature-auth -b feature/user-auth
# Creates ../feature-auth directory with feature/user-auth branch checked out

# Create worktree for existing branch
git worktree add ../hotfix-release v1.0.0

# Create worktree for remote branch
git worktree add ../quick-fix origin/feature-quick-fix

# Remove worktree when done
git worktree remove ../feature-auth

# Prune removed worktrees
git worktree prune
```

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT WORKTREE CONCEPT                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Single .git directory, multiple working trees:                     │
│                                                                     │
│  /project (main repo with .git)                                     │
│  ├── .git/                    # Repository data (shared!)           │
│  ├── main-worktree/           # Branch: main                        │
│  │   ├── app.js               # Has its own files                   │
│  │   └── config.js            # From main branch                    │
│  ├── feature-auth-worktree/   # Branch: feature/user-auth           │
│  │   ├── app.js               # Different version                   │
│  │   └── auth.js              # Only in feature branch              │
│  └── hotfix-worktree/         # Branch: hotfix                      │
│      ├── app.js               # Another version                     │
│      └── .                    # From hotfix branch                  │
│                                                                     │
│  Changes in one worktree don't affect others!                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 29: Recovering from Detached HEAD

**Problem:** Got "detached HEAD" message and don't know what it means or how to fix it.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    DETACHED HEAD EXPLAINED                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  NORMAL (HEAD points to branch):                                    │
│                                                                     │
│  HEAD ──► refs/heads/main ──► commit A ──► commit B                 │
│                          │                                           │
│                          └── Branch points to commit                │
│                                                                     │
│  DETACHED (HEAD points directly to commit):                         │
│                                                                     │
│  HEAD ──► commit C                                                  │
│                    │                                                │
│                    └── Not on any branch!                          │
│                    If you commit here, you'll lose changes          │
│                    when Git garbage collects!                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# You got here by checking out a commit (not a branch)
git checkout abc1234
# WARNING: You are in 'detached HEAD' state...

# OPTION 1: Create a branch from current position (SAFEST)
git checkout -b new-branch-name
# Now you're on new-branch-name, not detached anymore!

# OPTION 2: Attach to existing branch
git checkout main
git checkout feature-branch

# OPTION 3: If you made commits while detached
# First find the commit you made
git log --all --oneline --graph
# You'll see your commits with no branch

# Create branch from that commit
git branch recovery-branch abc1234  # Your commit SHA

# Then checkout it
git checkout recovery-branch
```

---

## Scenario 30: Understanding Reflog

**Problem:** Made a mistake (accidental reset, deleted branch) and need to recover.

**Solution:**
```bash
# See everything you've done (even "mistakes")
git reflog
# Output:
# abc1234 HEAD@{0}: commit: Add feature
# def5678 HEAD@{1}: checkout: moving from main to feature
# ghi9012 HEAD@{2}: reset: moving to HEAD~1
# jkl3456 HEAD@{3}: commit: WIP changes
# mno7890 HEAD@{4}: branch: Created branch: feature

# Recover deleted branch
git branch recovered-branch HEAD@{1}
# Creates branch pointing to commit from position 1

# Go back to previous state
git checkout HEAD@{5}

# Undo a reset
git reset --hard HEAD@{1}
```

**Visual Output:**
```bash
$ git reflog
a1b2c3d HEAD@{0}: reset: moving to HEAD~3 (accidental reset!)
d4e5f6g HEAD@{1}: commit: Add important feature
g7h8i9j HEAD@{2}: merge feature-branch: Merge made by strategy
k1l2m3n HEAD@{3}: commit: Fix bug
o4p5q6r HEAD@{4}: checkout: moving from main to feature

# To recover the accidental reset:
git reset --hard HEAD@{1}
# Takes you back to "Add important feature" commit
```

---

# SECTION 3: REBASING & INTERACTIVE REBASE (31-40)

## Scenario 31: Basic Rebase Operation

**Problem:** Branch is out of date with main. Need to update it.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    REBASE vs MERGE                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BEFORE:                                                            │
│                                                                     │
│  main:    A ── B ── C                                               │
│                │                                                     │
│                └── feature: D ── E                                  │
│                                                                     │
│  MERGE (git checkout main && git merge feature):                    │
│                                                                     │
│  main:    A ── B ── C ──── M                                        │
│                │            │                                        │
│                └── D ── E ───┘                                      │
│                           │                                          │
│                           └── Merge commit (has 2 parents)          │
│                                                                     │
│  REBASE (git checkout feature && git rebase main):                  │
│                                                                     │
│  main:    A ── B ── C                                               │
│                              │                                       │
│                              └── D' ── E' (replayed commits)        │
│                                                                     │
│  Result: Linear history, no merge commits on feature branch         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# Update feature branch with latest main
git checkout feature/user-auth
git rebase main

# If conflicts occur during rebase:
# 1. Resolve conflicts
# 2. git add <file>
# 3. git rebase --continue

# Abort rebase if needed
git rebase --abort

# Rebase your current branch onto main (shorthand)
git rebase main

# Continue after resolving conflicts
git rebase --continue

# Skip a commit causing problems
git rebase --skip
```

---

## Scenario 32: Resolving Conflicts During Rebase

**Problem:** Rebase creates conflicts. Need to resolve them properly.

**Visual Output:**
```bash
$ git rebase main
Auto-merging app.js
CONFLICT (content): Merge conflict in app.js
Resolve the conflict and run "git rebase --continue"
```

**Solution:**
```bash
# Step 1: See conflicted files
git status
# On branch feature/user-auth
# You are currently rebasing 3 of 4 commits on feature/user-auth

# Step 2: Edit and resolve each conflicted file
# Remove <<<, ===, >>> markers
# Keep the changes you want

# Step 3: Add resolved files
git add path/to/file

# Step 4: Continue rebase (not commit!)
git rebase --continue

# If more conflicts exist, repeat steps 2-4

# To abort entirely
git rebase --abort

# To skip problematic commit
git rebase --skip
```

**Important - What's Different from Merge:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    REBASE CONFLICT vs MERGE CONFLICT                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  MERGE:                                                             │
│  git commit  # After resolving, you COMMIT the merge                │
│                                                                     │
│  REBASE:                                                            │
│  git rebase --continue  # After resolving, you CONTINUE rebase       │
│                                                                     │
│  Same conflict resolution, different final step!                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 33: Interactive Rebase to Clean Up Commits

**Problem:** Have messy commit history with "WIP" and "fix" commits. Need to clean it up before merge.

**Solution:**
```bash
# Rebase last 5 commits interactively
git rebase -i HEAD~5

# This opens editor with:
# pick abc1234 Add user registration feature
# pick def5678 WIP
# pick ghi9012 fix typo
# pick jkl3456 WIP more work
# pick mno7890 Complete feature
#
# Change "pick" to:
# pick   - use commit as-is
# reword - change commit message
# squash - combine with previous (keep changes)
# fixup  - combine with previous (discard message)
# drop   - remove commit entirely
# reorder - move lines to change order

# After editing:
# pick abc1234 Add user registration feature
# f def5678 WIP
# f ghi9012 fix typo
# f jkl3456 WIP more work
# pick mno7890 Complete feature

# Result: All WIP commits combined into one "Complete feature" commit
```

**Commands in Interactive Mode:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    INTERACTIVE REBASE COMMANDS                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  pick     → Use commit as-is (default)                              │
│  reword   → Use commit but edit the message                         │
│  edit     → Use commit but stop for amending                        │
│  squash   → Combine with previous (keep both messages)              │
│  fixup    → Combine with previous (discard this message)            │
│  exec     → Run command on this line                                │
│  drop     → Remove commit entirely                                  │
│  label    → Mark this point with a label                            │
│  reset    → Reset the HEAD to this label                            │
│  merge    → Create a merge commit                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 34: Using Fixup and Autosquash

**Problem:** Made a commit, then found a typo. Want to combine without interactive editor.

**Solution:**
```bash
# Make fixup commit (changes you want to keep)
git commit -m "Fix typo in function name"

# Mark it to be squashed into previous commit with similar message
git commit --fixup=HEAD~1
# OR
git commit --fixup=abc1234  # The commit you want to fix

# When you rebase, these get automatically squashed
git rebase -i --autosquash main

# Or just rebase without -i (non-interactive)
git rebase -r main --autosquash
```

**Example Workflow:**
```bash
# Initial commit
git commit -m "Add payment processing"

# Found bug, make fixup commit
git commit --fixup=HEAD
# Message automatically: "fixup! Add payment processing"

# Later, when rebasing:
git rebase -i --autosquash main
# "Fix typo in function name" and "fixup! Add payment processing" 
# are automatically marked to squash together
```

---

## Scenario 35: Rebasing vs Merging - When to Use Which

**Problem:** Team has different opinions on using rebase vs merge. Need to decide.

**Decision Guide:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    REBASE vs MERGE DECISION                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  USE REBASE WHEN:                                                   │
│  ✓ Local cleanup before pushing                                     │
│  ✓ Keeping feature branch up to date with main                      │
│  ✓ Creating linear history for easier bisect                        │
│  ✓ Working on personal branch (not shared)                          │
│                                                                     │
│  USE MERGE WHEN:                                                    │
│  ✓ Merging shared/public branches                                   │
│  ✓ Preserving actual history and context                            │
│  ✓ Team prefers merge commits for visibility                        │
│  ✓ Pulling changes from shared branch                               │
│                                                                     │
│  ⚠️  NEVER REBASE COMMITS THAT HAVE BEEN PUSHED TO SHARED REPO     │
│                                                                     │
│  GOLDEN RULE:                                                       │
│  "If it's been pushed and others might have it, don't rebase it!"   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Practical Guidelines for Teams:**
```bash
# Local cleanup (safe to rebase)
git checkout feature/my-work
git rebase -i HEAD~3
# Clean up, fixup, squash, reorder
# Then push

# Updating feature with main (rebase is fine)
git checkout feature/my-work
git fetch origin
git rebase origin/main

# Final merge to main (use merge, not rebase)
git checkout main
git merge feature/my-work
# Creates clear merge point
```

---

## Scenario 36: Pull with Rebase Instead of Merge

**Problem:** `git pull` creates unnecessary merge commits. Want to rebase instead.

**Solution:**
```bash
# Configure to always rebase when pulling
git config --global pull.rebase true
git config --global pull.rebase preserve  # Preserve merges

# Now git pull uses rebase instead of merge

# One-time rebase pull
git pull --rebase

# Rebase local commits onto remote changes
git pull --rebase origin main

# If you have local commits and remote changes:
# Before: main ── A ── B (local commits)
#                └─ C ── D (remote commits)
# After:  main ── A ── B ── C' ── D' (rebased on remote)

# Handle conflicts during rebase pull
git pull --rebase
# Resolve conflicts, then:
git rebase --continue
```

**Cross-Question:**
> Q: What's the difference between `pull.rebase` and `pull.rebase preserve`?

```bash
# pull.rebase: Flattens local merge commits
git config pull.rebase true

# pull.rebase preserve: Keeps local merge commits
git config pull.rebase preserve
# Uses "git rebase --rebase-merges" instead
# Preserves merge structure of local history
```

---

## Scenario 37: Recovering from Bad Rebase

**Problem:** Rebase went wrong and you need to recover to previous state.

**Solution:**
```bash
# Method 1: Use reflog
git reflog
# Find the state BEFORE rebase
# abc1234 HEAD@{0}: rebase (abort)

git reset --hard HEAD@{1}
# Takes you back to original state

# Method 2: Use ORIG_REF
git reflog
# Find commit before rebase
git reset --hard refs/backup/my-branch-name

# Method 3: Abort in progress
git rebase --abort
# Only works during active rebase

# Method 4: If already completed, find original commits
git reflog | grep "commit:"
# Original commits are still there, just need to find them

# Create branch from original point
git branch recovery-branch HEAD@{10}
```

---

## Scenario 38: Selective Rebase - Keep Some Commits, Remove Others

**Problem:** Want to take only specific commits from branch, not all of them.

**Solution:**
```bash
# Method 1: Cherry-pick specific commits
git checkout main
git cherry-pick abc1234  # Take specific commit
git cherry-pick def5678 ghi9012  # Multiple commits

# Method 2: Rebase with drop
git rebase -i HEAD~10
# Mark unwanted commits with "drop" instead of "pick"

# Method 3: Take a range
git rebase --onto main old-commit~1 new-commit
# Takes commits from old-commit to new-commit, puts on main

# Example: feature has commits C, D, E, F
# Want only D and E, not C and F
git rebase --onto main C~1 F
# D and E become D' and E' on main
```

---

## Scenario 39: Rebasing GitHub PR Branch

**Problem:** Need to update a PR branch with latest main before review.

**Solution:**
```bash
# Method 1: Rebase PR branch on main
git fetch origin
git checkout feature/pr-branch
git rebase origin/main
git push --force-with-lease
# Use --force-with-lease, not --force!

# Method 2: Use GitHub UI
# Click "Update branch" button on PR page

# Method 3: Using GitHub CLI
gh pr checkout 123
git fetch origin
git rebase origin/main
gh pr review --request-changes  # Or approve

# Important: Always use --force-with-lease
# This fails if someone else pushed since your last fetch
git push --force-with-lease origin feature-branch
```

**Cross-Question:**
> Q: Why use `--force-with-lease` instead of `--force`?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FORCE vs FORCE-WITH-LEASE                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  git push --force                                                   │
│  ✗ Overwrites remote regardless of what others have pushed          │
│  ✗ Can overwrite other people's work!                               │
│                                                                     │
│  git push --force-with-lease                                        │
│  ✓ Only succeeds if your local is based on latest remote            │
│  ✓ Fails if someone else pushed since your last fetch               │
│  ✓ Safer - won't accidentally overwrite others' work                │
│                                                                     │
│  Think of it like:                                                  │
│  --force = "I know what I'm doing, do it!"                          │
│  --force-with-lease = "Only do it if no one else changed it"        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 40: Understanding Replay vs Revert in Rebase

**Problem:** Not clear on what happens to commits during rebase.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    HOW REBASE "REPLAYS" COMMITS                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BEFORE REBASE:                                                     │
│                                                                     │
│  main:    A ── B ── C                                               │
│                │                                                     │
│                └── feature: D (changed file.js)                     │
│                              │                                       │
│                              └── file.js has "Hello"               │
│                                                                     │
│  D was written when main was at commit B                            │
│  file.js in commit B had some content                               │
│  D's changes were based on that content                             │
│                                                                     │
│  AFTER REBASE onto C:                                               │
│                                                                     │
│  main:    A ── B ── C                                               │
│                      │                                              │
│                      └── D' (replayed D)                            │
│                              │                                       │
│                              └── file.js has "Hello" (same change)  │
│                                                                     │
│  D' is NOT the same commit as D!                                    │
│  D' has different SHA, different parent                             │
│  But D' produces the SAME changes to the SAME files                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

# SECTION 4: STASHING CHANGES (41-48)

## Scenario 41: Saving Work in Progress with Git Stash

**Problem:** Need to switch branches but have uncommitted changes.

**Solution:**
```bash
# Save current changes
git stash save "Work in progress - feature X"

# Stash without message
git stash

# Stash including untracked files
git stash -u

# Stash including ignored files
git stash -a

# Stash specific files
git stash push -m "partial work" -- src/index.js src/utils.js

# List all stashes
git stash list
# Output:
# stash@{0}: WIP on main: abc1234 Add homepage
# stash@{1}: On feature/user-auth: def5678 Add auth

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{2}
```

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT STASH WORKFLOW                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  WORKING DIRECTORY                          STASH                   │
│                                                                     │
│  ┌──────────────┐                          ┌──────────────┐        │
│  │ Uncommitted  │  git stash               │ Changes      │        │
│  │ changes      │ ──────────────►          │ saved here   │        │
│  │              │                          │              │        │
│  │  ~ app.js    │                          │  [0] app.js  │        │
│  │  ~ config.js │                          │              │        │
│  └──────────────┘                          └──────────────┘        │
│       │                                         │                   │
│       │                                         │                   │
│       ▼ git checkout main                      │ git stash pop     │
│                                                                     │
│  Working directory clean, can switch          Restore changes      │
│  branches freely                               back to work        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 42: Applying vs Popping Stash

**Problem:** Not sure when to use `git stash apply` vs `git stash pop`.

**Solution:**
```bash
# pop = apply AND delete from stash list
git stash pop
# Use when you're sure you want this stash only once

# apply = apply but KEEP in stash list
git stash apply
# Use when you might need to apply same stash again

# Apply specific stash, keep in list
git stash apply stash@{0}

# Apply and delete specific stash
git stash pop stash@{2}

# After applying, you might want to drop it
git stash drop stash@{0}
```

**Cross-Question:**
> Q: What happens to stashed changes if you delete the branch?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    STASH AND BRANCH DELETION                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  If you stashed changes on a branch, then delete the branch:        │
│                                                                     │
│  1. The stash remains! (it's not tied to the branch)                │
│  2. The stash is stored by reference (commit SHA)                   │
│  3. You can still apply the stash after branch deletion             │
│                                                                     │
│  Example:                                                           │
│  git stash save "WIP"         # On feature branch                   │
│  git branch -d feature-branch # Delete branch                       │
│  git stash list              # Stash still exists!                  │
│  git stash pop               # Can still restore!                   │
│                                                                     │
│  The stash references the commit, not the branch name               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 43: Inspecting Stashed Changes

**Problem:** Have multiple stashes and need to see what's in each one.

**Solution:**
```bash
# List all stashes
git stash list

# Show changes in most recent stash
git stash show

# Show full diff of stash
git stash show -p

# Show specific stash
git stash show stash@{2}
git stash show -p stash@{2}

# See which files changed
git stash list --format='%gd: %s' | xargs -I {} git stash show {}

# Show stat summary
git stash list --stat
```

**Visual Output:**
```bash
$ git stash show -p stash@{0}
diff --git a/app.js b/app.js
index 1234567..89abcdef 100644
--- a/app.js
+++ b/app.js
@@ -1,3 +1,5 @@
 function hello() {
+  console.log("Hello World");
   return true;
 }
```

---

## Scenario 44: Creating Branch from Stash

**Problem:** Stashed changes need to become a proper branch.

**Solution:**
```bash
# Create new branch from stash and apply stash
git stash branch new-branch-name

# Create from specific stash
git stash branch new-branch-name stash@{2}

# This:
# 1. Creates new branch
# 2. Checks out the commit where you stashed
# 3. Applies stash changes
# 4. Drops the stash if successful

# Example workflow:
git stash
git stash branch fix-from-stash
# Now you have a proper branch to work on
```

---

## Scenario 45: Cleaning Up Stashes

**Problem:** Too many old stashes accumulating.

**Solution:**
```bash
# Drop most recent stash
git stash drop

# Drop specific stash
git stash drop stash@{2}

# Clear ALL stashes (cannot be undone!)
git stash clear

# Drop all stashes older than 30 days
git reflog --date=relative --all | grep "stash@{"
# Or use a script to clean old stashes

# Remove stashes referencing deleted commits
git stash prune
```

---

## Scenario 46: Partial Stash - Only Some Files

**Problem:** Want to stash only specific files, not all changes.

**Solution:**
```bash
# Stash specific files
git stash push -m "partial work" -- app.js config.js

# Stash specific directory
git stash push -m "partial work" -- src/

# Stash only tracked files (not new files)
git stash --staged
git stash --include-untracked

# Interactive staging + stash
git add -p
# Stage specific hunks, then:
git stash --staged

# Use git stash -p for interactive partial stash
git stash -p
# Choose which hunks to stash
```

---

## Scenario 47: Stash with Message Containing Spaces

**Problem:** Stash message with special characters or spaces isn't saved correctly.

**Solution:**
```bash
# Use quotes for messages with spaces
git stash save "Work in progress - Feature X"

# Use double quotes for complex messages
git stash save "Fix for issue #123: user auth"

# Use single quotes if needed
git stash push -m 'My "special" message'

# Escape special characters
git stash save "Fix \$variable issue"
```

---

## Scenario 48: Recovering a Deleted Stash

**Problem:** Accidentally dropped a stash or cleared all stashes.

**Solution:**
```bash
# Check reflog for stash references
git reflog | grep stash
# Output:
# abc1234 refs/stash@{0}: WIP on main: def5678 Add homepage
# ghi9012 refs/stash@{1}: On feature: jkl3456 Add feature

# Recover using reflog
git stash apply abc1234  # Use the commit SHA, not stash@{X}

# Or create branch from reflog entry
git branch recovery-branch refs/stash@{0}

# If you cleared all stashes but have reflog
git reflog
# Find the stash references and recover

# Enable reflog for longer (safety net)
git config gc.reflogExpireUnreachable 30 days
```

---

# SECTION 5: UNDOING & REVERTING (49-60)

## Scenario 49: Unstaging Files

**Problem:** Accidentally staged files that shouldn't be committed.

**Solution:**
```bash
# Unstage specific file
git reset HEAD path/to/file
git restore --staged path/to/file  # Git 2.23+

# Unstage all files
git reset HEAD
git restore --staged .

# Unstage and discard changes (be careful!)
git checkout -- path/to/file
git restore path/to/file  # Git 2.23+

# Unstage certain file to specific commit state
git reset HEAD~1 -- path/to/file
```

**Cross-Question:**
> Q: What's the difference between `git reset`, `git checkout`, and `git restore`?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    UNSTAGING COMMANDS                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  git reset HEAD <file>                                              │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  Moves file FROM staging back TO working directory            │  │
│  │  Does NOT change file content                                 │  │
│  │  Changes HEAD reference for the file                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  git checkout -- <file>                                             │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  OLD way to restore file from HEAD (discarding changes)       │  │
│  │  Can also switch branches                                     │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  git restore --staged <file>                                        │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  NEW Git 2.23+ way to unstage                                 │  │
│  │  Clearer intent: --staged means "unstage"                     │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  git restore <file>                                                 │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  NEW Git 2.23+ way to discard changes                         │  │
│  │  Replaces: git checkout -- <file>                             │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 50: Discarding Local Changes

**Problem:** Made changes you don't want. Need to revert to last commit.

**Solution:**
```bash
# Discard all local changes
git checkout -- .
git restore .

# Discard specific file
git checkout -- path/to/file
git restore path/to/file

# Discard all changes including untracked files
git checkout -- .
git clean -fd  # Also remove untracked

# Discard to match remote branch
git fetch origin
git checkout -- . origin/main

# Use restore with path
git restore --source=HEAD -- path/to/file
```

---

## Scenario 51: Reverting a Commit (Not Reset)

**Problem:** Committed changes that broke something. Need to undo without rewriting history.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT REVERT VISUAL                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  BEFORE:                                                            │
│                                                                     │
│  A ── B ── C ── D (HEAD)                                           │
│              │                                                      │
│              └── D introduced the bug                               │
│                                                                     │
│  git revert D                                                       │
│                                                                     │
│  AFTER:                                                             │
│                                                                     │
│  A ── B ── C ── D ── E                                             │
│                          │                                          │
│                          └── E undoes D's changes                   │
│                          Original D still exists!                   │
│                          History is preserved!                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# Revert the last commit
git revert HEAD

# Revert specific commit (doesn't need to be HEAD)
git revert abc1234

# Revert without committing (just stage the changes)
git revert --no-commit abc1234

# Revert merge commit (requires -m to specify parent)
git revert -m 1 abc1234  # Keep changes from first parent
git revert -m 2 abc1234  # Keep changes from second parent

# Revert multiple commits
git revert abc1234 def5678 ghi9012
```

---

## Scenario 52: Soft, Mixed, and Hard Reset

**Problem:** Need to understand when to use `--soft`, `--mixed`, and `--hard`.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    GIT RESET MODES                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ HEAD~1 (one commit before current)                            │  │
│  │                                                               │  │
│  │  A ── B ── C (HEAD)                                           │  │
│  │         │                                                     │  │
│  │         └── Want to go back to B                              │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  --soft:  Moves HEAD only                                           │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  A ── B ── C (HEAD points to B)                               │  │
│  │           │                                                     │  │
│  │           └── C's changes are STAGED and ready to commit!     │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  --mixed (default): Moves HEAD, updates staging                    │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  A ── B ── C (HEAD points to B)                               │  │
│  │           │                                                     │  │
│  │           └── C's changes are UNSTAGED (in working dir)       │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  --hard:  Moves HEAD, updates staging, discards changes            │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  A ── B (HEAD points to B)                                    │  │
│  │           │                                                     │  │
│  │           └── C and its changes are GONE!                      │  │
│  │           Cannot be recovered!                                 │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# Soft reset - keep changes staged
git reset --soft HEAD~1
git status
# Changes are staged, ready to recommit

# Mixed reset (default) - keep changes unstaged
git reset HEAD~1
git status
# Changes are in working directory, not staged

# Hard reset - discard ALL changes
git reset --hard HEAD~1
git status
# Working directory matches B, C is gone

# Reset to specific commit (by SHA)
git reset --hard abc1234

# Reset specific file to commit
git reset abc1234 -- path/to/file
```

---

## Scenario 53: Undoing a Commit That's Already Pushed

**Problem:** Pushed a bad commit to shared branch. Need to undo.

**Solution:**
```bash
# PREFERRED for shared branches: Use revert
git revert abc1234
git push origin main

# This creates a NEW commit that undoes the bad one
# History is preserved, everyone can pull safely

# ALTERNATIVE: Only if you MUST rewrite history
# And have coordination with team
git reset --hard HEAD~1  # Locally undo
git push --force-with-lease origin main  # Push the rewrite
# ⚠️ WARNING: Only do this if no one has pulled the bad commit!
```

**Cross-Question:**
> Q: What's the safest way to undo pushed changes in a team environment?

```bash
# SAFETY FIRST: Always use revert in shared branches!

# Step 1: Identify the bad commit
git log --oneline -10

# Step 2: Revert it
git revert abc1234
# Opens editor for commit message

# Step 3: Push the revert
git push origin main

# Step 4: Verify
git log --oneline -5
# Should see: "Revert 'Bad commit message'"

# Why this is safe:
# - Original bad commit is preserved in history
# - Revert adds new commit that undoes it
# - Everyone can pull normally
# - Easy to revert the revert if needed!
```

---

## Scenario 54: Reverting Merged Branches

**Problem:** Merged a branch but need to undo the merge.

**Visual Output:**
```bash
$ git log --oneline --graph -10
*   abc1234 Merge branch 'feature/bad-feature' (HEAD -> main)
|\  
| * def5678 Add problematic feature
| * ghi9012 Fix that caused issues
* | jkl3456 Add unrelated change
|/  
* mno7890 Previous commit

$ git revert -m 1 abc1234
# -m 1 means "keep the first parent (main), discard feature branch changes"
```

**Solution:**
```bash
# Find the merge commit
git log --merges --oneline

# Revert the merge (need to specify parent)
git revert abc1234 -m 1
# -m 1 = First parent (main) - keep its changes
# -m 2 = Second parent (merged branch) - keep its changes

# If you want to undo the merge entirely, use -m 1
# This reverts all changes brought in by the merge

# Handle conflicts if they occur
# Resolve, add, then:
git revert --continue

# Abort if needed
git revert --abort
```

---

## Scenario 55: Fixing "Commit Already Pushed" Mistake

**Problem:** Made a commit, pushed, then realized it has a typo in the message.

**Solution:**
```bash
# AMEND locally first
git commit --amend -m "Correct message"

# Force push (with safety)
git push --force-with-lease origin main

# ⚠️ Only safe if you're sure no one pulled your bad commit!
# Better approach for shared branches:

# Instead of amend (rewrites history):
git revert HEAD~1  # Revert the bad commit
git push origin main  # Push the revert

# Then make new correct commit
git add .
git commit -m "Correct commit message"
git push origin main
```

---

## Scenario 56: Rolling Back to a Specific File Version

**Problem:** Need to get a single file from an older commit.

**Solution:**
```bash
# Get file from specific commit
git checkout abc1234 -- path/to/file.txt

# Get from HEAD~3
git checkout HEAD~3 -- path/to/file.txt

# Get from last commit (HEAD)
git checkout HEAD -- path/to/file.txt

# Use restore (Git 2.23+)
git restore --source=abc1234 path/to/file.txt
git restore --source=HEAD~3 path/to/file.txt

# View file without changing anything
git show abc1234:path/to/file.txt

# Copy file to current directory
git show abc1234:path/to/file.txt > path/to/file.txt
```

---

## Scenario 57: Undo Last N Commits but Keep Changes

**Problem:** Made 5 commits but need to redo them as 1 commit.

**Solution:**
```bash
# Reset last 5 commits, keep changes staged
git reset --soft HEAD~5

# Now commit all as one
git commit -m "Consolidated 5 commits into one"

# If you want changes unstaged (not staged)
git reset --mixed HEAD~5

# Now stage and commit
git add .
git commit -m "Consolidated 5 commits"
```

---

## Scenario 58: Recovering Lost Commits

**Problem:** Did a hard reset and lost commits. Need to recover.

**Solution:**
```bash
# Find the commit in reflog
git reflog
# Output might show:
# abc1234 HEAD@{0}: reset: moving to HEAD~5
# def5678 HEAD@{1}: commit: Made these important changes
# ghi9012 HEAD@{2}: commit: Another important commit

# Recover by creating branch from old commit
git branch recovery-branch def5678

# Or checkout directly
git checkout def5678
# You're now in detached HEAD at the lost commit

# Create branch if you want to keep working
git checkout -b recovery-branch
```

---

## Scenario 59: Undoing Changes to a Specific Hunk

**Problem:** Made multiple changes to a file but only want to undo specific parts.

**Solution:**
```bash
# Use interactive checkout for specific hunks
git checkout -p -- path/to/file.txt
# Or
git checkout -p HEAD -- path/to/file.txt

# This lets you selectively undo:
# Stage this hunk [y,n,a,d,/,s]? s  # split into smaller
# Stage this hunk [y,n,a,d,/,s]? y  # yes, stage this part
# Stage this hunk [y,n,a,d,/,s]? n  # no, don't change this part

# Use git restore for single file
git restore -p --source=HEAD -- path/to/file.txt

# Or use git reset -p (unstage specific hunks)
git reset -p -- path/to/file.txt
```

---

## Scenario 60: Checking Out a File While Keeping Others

**Problem:** Made changes to multiple files, want to undo only one of them.

**Solution:**
```bash
# View what changed
git status

# Save all changes first (safety)
git stash save "all my changes"

# Now checkout just the one file
git checkout HEAD -- path/to/one-file.txt

# If you want it unstaged instead of discarded
# Use the stashed version
git stash pop
# Discard only one file:
git checkout -- path/to/one-file.txt

# Alternative: Reset specific file
git checkout --path/to/one-file.txt
# This discards changes to that file only
```

---

# SECTION 6: REMOTE OPERATIONS (61-70)

## Scenario 61: Adding and Managing Remotes

**Problem:** Need to work with multiple remote repositories.

**Solution:**
```bash
# List all remotes
git remote -v

# Add new remote
git remote add upstream https://github.com/original/repo.git

# Add remote with different name
git remote add company https://github.com/company/repo.git

# Change remote URL
git remote set-url origin https://github.com/your-fork/repo.git

# Add push URL (separate from fetch URL)
git remote set-url --add --push origin git@github.com:your/repo.git

# Remove remote
git remote remove upstream

# Rename remote
git remote rename upstream upstream-repo
```

**Visual Output:**
```bash
$ git remote -v
origin  https://github.com/your-fork/repo.git (fetch)
origin  https://github.com/your-fork/repo.git (push)
upstream    https://github.com/original/repo.git (fetch)
upstream    https://github.com/original/repo.git (push)
```

---

## Scenario 62: Fetching Without Merging

**Problem:** Want to see what changes are on remote without affecting local.

**Solution:**
```bash
# Fetch all remotes
git fetch --all

# Fetch specific remote
git fetch origin

# Fetch specific branch
git fetch origin feature/branch-name

# Fetch and prune (clean up deleted remote branches)
git fetch --prune origin

# Fetch tags
git fetch --tags

# See what's new on remote
git log HEAD..origin/main
# Shows commits on origin/main not in your main

# See new branches
git branch -r  # Lists remote branches
```

**Cross-Question:**
> Q: Why is `git fetch` important even if you use `git pull`?

```bash
# git pull = git fetch + git merge

# If you only use git pull, you might:
# 1. Miss seeing what's available on remote
# 2. Accidentally merge when you didn't mean to
# 3. Get merge conflicts unexpectedly

# Better workflow:
git fetch origin           # See what's there
git log HEAD..origin/main # Review changes
git status                # See tracking status
# Now decide: merge? rebase? or just review?

git merge origin/main     # or
git rebase origin/main    # or
git pull --no-commit      # just fetch and stage
```

---

## Scenario 63: Pushing New Branch to Remote

**Problem:** Created a branch locally but it doesn't exist on remote.

**Solution:**
```bash
# Push current branch and set as upstream
git push -u origin feature/new-feature

# Or push specific branch
git push origin feature/new-feature

# After first push with -u, you can just:
git push

# Push to different remote
git push company feature/new-feature

# Push all branches
git push --all origin

# Push with lease (safer)
git push --force-with-lease origin feature/new-feature
```

---

## Scenario 64: Updating Forked Repository

**Problem:** Forked a repo, original updated. Need to sync your fork.

**Visual Workflow:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    FORK SYNC WORKFLOW                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  GitHub UI: Fork original/repo ──► your-fork/repo                  │
│                                                                     │
│  Local setup (one time):                                           │
│  git clone https://github.com/your-fork/repo.git                   │
│  git remote add upstream https://github.com/original/repo.git      │
│                                                                     │
│  Regular sync:                                                     │
│  git fetch upstream          # Get original's changes               │
│  git checkout main           # Switch to main                       │
│  git merge upstream/main     # Merge original into your main        │
│  git push origin main        # Update your fork                     │
│                                                                     │
│  Update feature branch:                                            │
│  git checkout feature/my-work                                       │
│  git rebase upstream/main    # Rebase on updated main               │
│  git push --force-with-lease origin feature/my-work                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Solution:**
```bash
# Add upstream (one time)
git remote add upstream https://github.com/original/repo.git

# Sync main branch
git fetch upstream
git checkout main
git merge upstream/main
git push origin main

# Sync feature branch
git checkout feature/my-feature
git rebase upstream/main
git push --force-with-lease

# Alternative: Merge instead of rebase
git checkout feature/my-feature
git merge upstream/main
git push origin feature/my-feature
```

---

## Scenario 65: Push Rejected - Remote Has Changes

**Problem:** Push rejected because remote has commits you don't have.

**Solution:**
```bash
# First, fetch and see what's different
git fetch origin
git log HEAD..origin/main

# Option 1: Rebase your changes on remote
git rebase origin/main
git push

# Option 2: Merge remote changes
git merge origin/main
# Handle conflicts if any, then push

# Option 3: Force push (ONLY if you're sure!)
git push --force-with-lease
# ⚠️ Use only for personal branches, never shared ones!
```

---

## Scenario 66: Git Push with Lease - Why and When

**Problem:** Team member warns about using `--force-with-lease`. Need to understand.

**Solution:**

```bash
# Normal push (fails if remote changed)
git push

# Force push (overwrites remote, may lose others' work)
git push --force
# ⚠️ DANGEROUS: Doesn't check if others pushed

# Force with lease (safe force push)
git push --force-with-lease
# ✓ Only succeeds if remote is at expected state
# ✓ Fails if someone else pushed (protects their work)

# How it works:
# 1. Git checks if remote's ref is same as your tracking ref
# 2. If yes, push succeeds
# 3. If no (someone else pushed), push fails
# 4. You must fetch and rebase before pushing

# When to use --force-with-lease:
# - After rebasing
# - After amending commits
# - On personal branches only
# - NEVER on shared branches
```

---

## Scenario 67: Cloning Specific Branch Only

**Problem:** Repository is huge. Need to clone only specific branch.

**Solution:**
```bash
# Clone with single branch
git clone --branch feature/my-branch --depth 1 https://github.com/repo.git

# Clone and immediately switch to branch
git clone --branch feature/my-branch https://github.com/repo.git

# Shallow clone (faster, less history)
git clone --depth 1 https://github.com/repo.git

# Later, get full history if needed
git fetch --unshallow

# Clone with multiple branches (no depth)
git clone --branch feature1 --branch feature2 https://github.com/repo.git
```

---

## Scenario 68: Using Git Bundle for Offline Transfer

**Problem:** Need to transfer repository to another machine without network access.

**Solution:**
```bash
# On source machine: Create bundle
git bundle create my-repo.bundle --all
# Creates file containing entire repo

# Or bundle only needed branches
git bundle create my-repo.bundle main feature/my-branch

# Verify bundle contents
git bundle verify my-repo.bundle

# On target machine: Clone from bundle
git clone my-repo.bundle my-repo

# Or pull from bundle
git pull my-repo.bundle main

# Bundle with incremental updates
git bundle create update.bundle origin/main..HEAD
# Recipient:
git pull update.bundle
```

---

## Scenario 69: Shallow Submodules

**Problem:** Repository has submodules and cloning is slow.

**Solution:**
```bash
# Clone with shallow submodules
git clone --recurse-submodules --depth 1 https://github.com/repo.git

# Initialize submodules after shallow clone
git submodule update --init --recursive

# Shallow submodule clones
git submodule update --init --depth 1

# Later, deepen submodule history
git submodule update --recursive --depth 1
# Or:
git fetch --unshallow  # For main repo

# Check submodule status
git submodule status
```

---

## Scenario 70: Mirror Clone for Full Backup

**Problem:** Need exact mirror of repository including all refs.

**Solution:**
```bash
# Create mirror clone (includes all branches, tags, refs)
git clone --mirror https://github.com/repo.git repo-backup.git

# Update mirror
cd repo-backup.git
git remote update

# Push mirror to new remote
git push --mirror https://github.com/new-location/repo.git

# For bare clone (without working directory)
git clone --bare https://github.com/repo.git repo-backup.git

# Mirror includes:
# - All branches (refs/heads/*)
# - All tags (refs/tags/*)
# - Other refs (refs/pull/* for GitHub forks)
# - Commit history
```

---

# SECTION 7: GITHUB WORKFLOWS & PRS (71-82)

## Scenario 71: Creating and Managing Pull Requests

**Problem:** Need to create PR from feature branch to main.

**Solution:**
```bash
# Using GitHub CLI
gh pr create --title "Add user authentication" --body "This PR adds..."
# Opens editor for title/body if not specified

# Create PR from specific branch
gh pr create --base main --head feature/user-auth

# Create draft PR
gh pr create --draft

# View PR
gh pr view 123

# List PRs
gh pr list
gh pr list --state=open
gh pr list --assignee=@me

# Close PR
gh pr close 123

# Reopen PR
gh pr reopen 123

# Update PR (if target changed)
git checkout feature/user-auth
git rebase main
git push --force-with-lease
# PR automatically updated
```

---

## Scenario 72: Reviewing Pull Requests via CLI

**Problem:** Need to review PR without opening browser.

**Solution:**
```bash
# Checkout PR locally to review
gh pr checkout 123

# View PR changes
gh pr diff 123

# See PR info
gh pr view 123

# Comment on PR
gh pr comment 123 --body "Great work! Please fix lint issue."

# Approve PR
gh pr review 123 --approve

# Request changes
gh pr review 123 --request-changes --body "Please address these issues"

# Merge PR
gh pr merge 123 --squash
gh pr merge 123 --rebase
gh pr merge 123 --merge

# Check PR status
gh pr status
```

---

## Scenario 73: Syncing PR with Base Branch

**Problem:** PR is behind base branch. Need to update.

**Solution:**
```bash
# Method 1: Rebase PR on updated base
git fetch origin
git checkout feature/pr-branch
git rebase origin/main
git push --force-with-lease

# Method 2: GitHub UI
# Click "Update branch" button on PR page

# Method 3: GitHub CLI
gh pr checkout 123
gh pr update 123

# Method 4: Merge instead of rebase
git fetch origin
git checkout feature/pr-branch
git merge origin/main
git push origin feature/pr-branch

# Verify update
gh pr view 123
# Should show "up-to-date" status
```

---

## Scenario 74: GitHub Actions Basic Setup

**Problem:** Need to set up CI/CD for repository.

**Solution:**
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Build
        run: npm run build
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist/

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run lint
```

---

## Scenario 75: Matrix Build in GitHub Actions

**Problem:** Need to test on multiple Node versions or OS combinations.

**Solution:**
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20, 22]
        os: [ubuntu-latest, windows-latest]
        # Don't run windows with node 22
        exclude:
          - os: windows-latest
            node-version: 22
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Install
        run: npm ci
      
      - name: Test on ${{ matrix.os }}
        run: npm test
```

---

## Scenario 76: Caching Dependencies in GitHub Actions

**Problem:** Build is slow because dependencies download every time.

**Solution:**
```yaml
# Node.js with cache
steps:
  - uses: actions/checkout@v4
  
  - name: Setup Node.js
    uses: actions/setup-node@v4
    with:
      node-version: '20'
      cache: 'npm'  # Automatic caching!
  
  - name: Install dependencies
    run: npm ci

# Python with cache
steps:
  - uses: actions/checkout@v4
  
  - name: Setup Python
    uses: actions/setup-python@v5
    with:
      python-version: '3.11'
      cache: 'pip'
  
  - name: Install
    run: pip install -r requirements.txt

# Manual cache for other tools
- name: Cache build tools
  uses: actions/cache@v4
  with:
    path: |
      ~/.cache/pip
      ~/.npm
    key: ${{ runner.os }}-deps-${{ hashFiles('**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-deps-
```

---

## Scenario 77: GitHub Actions Environment Variables and Secrets

**Problem:** Need to use secrets in workflow without exposing them.

**Solution:**
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # Environment with secrets
    
    steps:
      - uses: actions/checkout@v4
      
      # From repository secrets
      - name: Deploy
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
          API_URL: ${{ vars.API_URL }}
        run: |
          echo "Deploying with key..."
          ./deploy.sh $DEPLOY_KEY
      
      # From environment secrets (more secure)
      - name: Deploy to prod
        run: |
          curl -X POST https://api.example.com/deploy \
            -H "Authorization: Bearer ${{ secrets.PROD_TOKEN }}"
```

**Setup:**
```
# Repository secrets (Settings > Secrets)
# Available to all workflows

# Environment secrets (Settings > Environments > Production)
# Only available to jobs targeting that environment

# Organization secrets
# Available to specified repositories
```

---

## Scenario 78: GitHub Actions Artifacts and Caching

**Problem:** Need to share build artifacts between jobs.

**Solution:**
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build
        run: npm run build
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: build-artifacts
          path: dist/
          retention-days: 30
          compression-level: 9
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Download artifacts
        uses: actions/download-artifact@v4
        with:
          name: build-artifacts
          path: dist/
      
      - name: Deploy
        run: ./deploy.sh

  cleanup:
    if: always()
    needs: [build, deploy]
    runs-on: ubuntu-latest
    steps:
      - name: Cleanup artifacts
        run: echo "All jobs finished"
```

---

## Scenario 79: GitHub Actions Conditional Execution

**Problem:** Want job to run only on certain conditions.

**Solution:**
```yaml
jobs:
  # Only on main branch push
  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Only on main branch push"

  # Only on PRs
  test:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Only on PRs"

  # On tags
  release:
    if: startsWith(github.ref, 'refs/tags/')
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building release"
      - name: Get tag
        run: echo "TAG=${GITHUB_REF#refs/tags/}" >> $GITHUB_OUTPUT
        id: tag
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: dist/*
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # Matrix with condition
  build:
    strategy:
      matrix:
        config: [debug, release]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building ${{ matrix.config }}"
```

---

## Scenario 80: GitHub Actions Reusable Workflows

**Problem:** Multiple repositories need same deployment process.

**Solution:**
```yaml
# In shared-workflows repo: .github/workflows/deploy.yml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
    secrets:
      AZURE_CREDENTIALS:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - name: Deploy
        run: |
          echo "Deploying to ${{ inputs.environment }}"
```

```yaml
# In consuming repo: .github/workflows/production.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: organization/shared-workflows/.github/workflows/deploy.yml@v1.0
    with:
      environment: production
    secrets:
      AZURE_CREDENTIALS: ${{ secrets.AZURE_CREDENTIALS }}
```

---

## Scenario 81: GitHub Protected Branches and Required Checks

**Problem:** Need to ensure PR passes tests before merge.

**Solution:**

**Branch Protection Rules (in GitHub UI or API):**
```
# Settings > Branches > Add rule
Pattern: main

✓ Require pull request reviews before merging
  - Required reviewers: 1
  - Dismiss stale reviews: ✓
  - Require approval from code owners: ✓

✓ Require status checks to pass before merging
  - Require branches to be up to date before merge: ✓
  - Status checks:
    ✓ ci/test (GitHub Actions)
    ✓ lint (GitHub Actions)
    ✓ build (GitHub Actions)

✓ Include administrators
✓ Force pushers to create a named branch
✓ Require linear history
```

**Bash API to set branch protection:**
```bash
# Enable branch protection
curl -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/repos/OWNER/REPO/branches/main/protection \
  -d '{
    "required_status_checks": {
      "strict": true,
      "contexts": ["ci/test", "lint"]
    },
    "enforce_admins": true,
    "required_pull_request_reviews": {
      "required_approving_review_count": 1
    }
  }'
```

---

## Scenario 82: GitHub CODEOWNERS File

**Problem:** Want automatic review from team responsible for specific files.

**Solution:**
```bash
# Create .github/CODEOWNERS file
# Path: .github/CODEOWNERS (no extension)

# .github/CODEOWNERS content:
# Lines starting with # are comments

# Default owner for all files
*       @org/dev-team

# Specific file owners
# All backend files need backend team review
/backend/**       @org/backend-team

# All frontend files need frontend team review  
/frontend/**     @org/frontend-team @org/ui-design-team

# DevOps files need ops team
/infra/**        @org/devops-team
/.github/workflows/*  @org/devops-team

# Specific file types
*.md        @org/docs-team
*.sql       @org/dba-team

# Nested paths (most specific wins)
/apps/web/src/**  @org/web-team
/apps/mobile/src/**  @org/mobile-team

# Multiple owners for same path
/security/**   @org/security-team @org/compliance-team
```

---

# SECTION 8: CONFLICT RESOLUTION (83-90)

## Scenario 83: Understanding Three-Way Merge

**Problem:** Not sure how Git resolves conflicts using three-way merge.

**Visual Explanation:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    THREE-WAY MERGE                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  COMMON ANCESTOR (Base):                                            │
│                                                                     │
│  function hello() {                                                 │
│    return "Hello";                                                  │
│  }                                                                  │
│                                                                     │
│  YOUR CHANGE (Ours):                THEIR CHANGE (Theirs):          │
│                                                                     │
│  function hello() {                 function hello() {              │
│    return "Hello World";              return "Hi";                  │
│  }                                        }                          │
│                                                                     │
│  Changes in SAME FUNCTION, SAME LINES!                              │
│  = CONFLICT!                                                        │
│                                                                     │
│  RESOLUTION NEEDED:                                                 │
│                                                                     │
│  function hello() {                                                 │
│    // Your decision:                                               │
│    return "Hello World";  // Keep ours?                             │
│    // or                                                           │
│    return "Hi";  // Keep theirs?                                    │
│    // or                                                           │
│    return "Hello World!";  // Combine both?                         │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 84: Automatic vs Manual Conflict Resolution

**Problem:** Some conflicts can be resolved automatically, others need manual work.

**Solution:**
```bash
# Automatic resolution (no conflicts)
git merge feature-branch
# Git handles it automatically if possible

# Manual resolution needed (conflicts)
git merge feature-branch
# CONFLICT: needs manual intervention

# Git marks conflicts in files:
<<<<<<< HEAD
our changes
=======
their changes
>>>>>>> feature-branch

# After resolving manually:
git add resolved-file.txt
git commit

# Check if conflicts remain
git status
```

**Types of Automatic Resolution:**
```
┌─────────────────────────────────────────────────────────────────────┐
│                    AUTOMATIC vs MANUAL                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  AUTOMATIC (Git can resolve):                                       │
│  ✓ Different files changed                                         │
│  ✓ Different parts of same file changed                            │
│  ✓ One file deleted, other modified                               │
│                                                                     │
│  MANUAL (Git cannot resolve):                                       │
│  ✗ Same lines changed differently in both branches                 │
│  ✗ Same lines deleted in one, modified in other                   │
│  ✗ Binary file changes                                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Scenario 85: Using Merge Tools

**Problem:** Manual conflict editing is error-prone. Want a GUI tool.

**Solution:**
```bash
# Configure merge tool
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'

# Also set diff tool
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'

# Start merge tool
git mergetool

# If vscode not available, use other tools:
git config --global merge.tool p4merge
git config --global merge.tool meld
git config --global merge.tool kdiff3

# List available tools
git mergetool --tool-help

# Open diff tool for comparison
git difftool path/to/file

# Continue after resolving
git commit
```

---

## Scenario 86: Resolving Binary File Conflicts

**Problem:** Conflict in binary file (image, compiled file).

**Solution:**
```bash
# See binary file conflict
git status
# Unmerged (both modified): image.png

# Choose version
# Option A: Keep ours (HEAD)
git checkout --ours image.png
git add image.png

# Option B: Keep theirs (branch being merged)
git checkout --theirs image.png
git add image.png

# Option C: Keep both (if both are different)
# This doesn't work for binary files directly

# Or use external merge tool designed for binary
# Some tools can handle specific binary formats
```

---

## Scenario 87: Resolving Multiple Conflicts Efficiently

**Problem:** Many files have conflicts. Need efficient resolution.

**Solution:**
```bash
# List all conflicted files
git status | grep "both modified"

# Mark all as ours or theirs (batch operations)
# Take ours for all
git checkout --ours .
git add .

# Take theirs for all
git checkout --theirs .
git add .

# For more control, resolve one at a time
for file in $(git diff --name-only --diff-filter=U); do
  echo "Resolving: $file"
  # Open in editor, then:
  git add "$file"
done

# Use merge tool for each
git mergetool

# Check progress
git diff --name-only --diff-filter=U
# When empty, all resolved

# Commit
git commit -m "Merge branch with conflict resolution"
```

---

## Scenario 88: Aborting Merge with Conflicts

**Problem:** Made a mess resolving conflicts. Want to start over.

**Solution:**
```bash
# Abort the merge entirely
git merge --abort

# This returns to pre-merge state (like merge never happened)
# Your changes are back in working directory

# Alternative: reset to before merge attempt
git reset --hard HEAD
# Same effect, but might need --hard if you staged

# If you already committed merge (bad merge):
git reset --hard HEAD~1  # Go back before merge
# ⚠️ This removes the merge commit!
```

---

## Scenario 89: Merge Strategies for Difficult Conflicts

**Problem:** Standard merge isn't working. Need alternative strategies.

**Solution:**
```bash
# Recursive strategy (default)
git merge -s recursive feature-branch

# Resolve strategy (simpler, for corrupted objects)
git merge -s resolve feature-branch

# Ours strategy (keep our version, ignore theirs)
git merge -s ours feature-branch
# ⚠️ Discards ALL their changes!

# Prefer their changes for specific files
git checkout --theirs path/to/file
git add path/to/file
git commit

# Prefer our changes for specific files
git checkout --ours path/to/file
git add path/to/file
git commit

# Use -X for options
git merge -X ours feature-branch  # For conflicts, take ours
git merge -X theirs feature-branch  # For conflicts, take theirs
```

---

## Scenario 90: Cherry-Pick with Conflict Resolution

**Problem:** Cherry-picking commit causes conflicts.

**Solution:**
```bash
# Cherry-pick a commit
git cherry-pick abc1234

# If conflict occurs:
# CONFLICT (content): Merge conflict in file.js

# Resolve the conflict
# Edit file.js, remove markers, keep what you want

# Stage the resolved file
git add path/to/file.js

# Continue cherry-pick
git cherry-pick --continue
# Opens editor for commit message

# Or abort
git cherry-pick --abort

# Skip this commit (if you don't want it)
git cherry-pick --skip
```

---

# SECTION 9: SUBMODULES & ADVANCED GIT (91-100)

## Scenario 91: Adding and Using Git Submodules

**Problem:** Need to include another repository in yours.

**Solution:**
```bash
# Add submodule
git submodule add https://github.com/org/library.git libs/library

# Clones library into libs/library directory

# Commit the submodule reference
git commit -m "Add library as submodule"

# Clone repo with submodules
git clone --recurse-submodules https://github.com/repo.git

# If already cloned, init submodules
git submodule init
git submodule update
# OR
git submodule update --init --recursive

# Check submodule status
git submodule status
```

---

## Scenario 92: Updating and Managing Submodules

**Problem:** Submodule has new commits. Need to update.

**Solution:**
```bash
# Navigate to submodule
cd libs/library

# Pull latest in submodule
git fetch origin
git checkout main
git pull origin main

# Go back to main repo
cd ../..

# Commit submodule update
git add libs/library
git commit -m "Update library to latest version"

# Update all submodules
git submodule update --remote

# Update specific submodule
git submodule update --remote libs/library

# Set submodule to track specific branch
git config -f .gitmodules submodule.libs/library.branch main
```

---

## Scenario 93: Cloning with Submodules

**Problem:** After cloning, submodules are empty.

**Solution:**
```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/repo.git

# If already cloned, init and update
git submodule init
git submodule update

# Or combined
git submodule update --init --recursive

# Shallow clone submodules
git clone --recurse-submodules --depth 1 https://github.com/repo.git

# Later, deepen submodule
git submodule update --recursive --depth 1

# If submodule has its own submodules
git submodule update --init --recursive --depth 1
```

---

## Scenario 94: Removing Submodules

**Problem:** Need to remove a submodule from project.

**Solution:**
```bash
# Method 1: Using git submodule deinit (Git 1.8+)
git submodule deinit libs/library
git rm libs/library
git rm --cached libs/library  # Remove from index if needed
rm -rf .git/modules/libs/library  # Clean up .git/modules
git commit -m "Remove library submodule"

# Method 2: Manual removal
# 1. Remove from .gitmodules
git config -f .git/config --remove-section submodule.libs/library
git rm --cached libs/library
rm -rf .git/modules/libs/library
rm -rf libs/library
git commit -m "Remove library submodule"

# Verify removal
git submodule status  # Should not show library
```

---

## Scenario 95: Git Archive for Export

**Problem:** Need to export repository as zip without .git folder.

**Solution:**
```bash
# Create zip archive of main branch
git archive --format=zip --output project.zip main

# Create tar.gz archive
git archive --format=tar.gz --output project.tar.gz main

# Archive specific commit
git archive --format=zip --output project.zip abc1234

# Archive with prefix (subdirectory)
git archive --format=zip --prefix=project/ --output project.zip main

# Archive without .git
git archive -o project.zip main
# .git is never included in archive

# Archive specific directory
git archive --format=zip --output partial.zip main:src/
```

---

## Scenario 96: Git Bisect for Finding Bugs

**Problem:** Bug was introduced somewhere in history. Need to find which commit.

**Solution:**
```bash
# Start bisect
git bisect start

# Mark current state as bad
git bisect bad
# OR if current version works:
git bisect good abc1234  # Last known good commit

# Git will checkout middle commit for testing
# Test the code, then:
git bisect good   # If bug not present
git bisect bad    # If bug present

# Git narrows down until it finds the bad commit
# Final output shows which commit introduced the bug

# After finding, exit bisect
git bisect reset

# Automate testing (faster)
git bisect start
git bisect good abc1234
git bisect bad HEAD
git bisect run npm test
# Git automatically runs tests and narrows down

# Example output:
# abc1234 is first bad commit
# commit message: "Fix authentication that broke..."
```

---

## Scenario 97: Git Hooks Setup

**Problem:** Want to run checks before commits.

**Solution:**
```bash
# Check existing hooks
ls -la .git/hooks/
# Sample hooks (remove .sample extension):
# pre-commit
# pre-push
# post-commit

# Create pre-commit hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

echo "Running pre-commit checks..."

# Run linter
npm run lint
if [ $? -ne 0 ]; then
  echo "Linting failed!"
  exit 1
fi

# Run tests
npm test
if [ $? -ne 0 ]; then
  echo "Tests failed!"
  exit 1
fi

echo "All checks passed!"
exit 0
EOF

chmod +x .git/hooks/pre-commit

# For shared hooks across team, use Husky
npm install husky --save-dev
npx husky install
npx husky add .husky/pre-commit "npm run lint && npm test"
```

---

## Scenario 98: Git Grep and Search

**Problem:** Need to find text in repository history.

**Solution:**
```bash
# Search working directory
git grep "search term"

# Search in specific file
git grep "error" -- app.js

# Search in commits (current branch)
git log --all -S "search term"
git log --all -S "search term" --oneline

# Search in commits touching specific file
git log -S "search term" -- path/to/file

# Search with context
git grep -n "error"  # -n shows line numbers
git grep -C 3 "error"  # -C shows 3 lines context

# Search by author
git log --author="John" --all --oneline

# Search by message
git log --all --grep="fix bug" --oneline

# Use pickaxe (search diffs)
git log -p -S "function_name" --all
```

---

## Scenario 99: Git Attributes and Filtering

**Problem:** Need special handling for certain file types.

**Solution:**
```bash
# Create .gitattributes file
cat > .gitattributes << 'EOF'
# Binary files
*.png binary
*.jpg binary
*.pdf binary

# Large files - use Git LFS
*.psd filter=lfs diff=lfs merge=lfs -text

# Auto detect text files
* text=auto

# Specific file handling
README.md text eol=lf
scripts/* text eol=lf
*.sh text eol=lf

# Diff custom
*.sql linguist-language=MySQL
EOF

git add .gitattributes
git commit -m "Add gitattributes for file handling"

# What these do:
# binary - don't try to diff or merge
# filter=lfs - use Git LFS for large files
# text eol=lf - normalize line endings
```

---

## Scenario 100: Git Maintenance and GC

**Problem:** Repository is getting slow or large.

**Solution:**
```bash
# Check repository size
du -sh .git

# Check object count and size
git count-objects -vH

# Run garbage collection
git gc

# Aggressive garbage collection (more cleanup)
git gc --aggressive --prune=now

# Check for loose objects
git fsck --unreachable

# Repack all objects
git repack -a -d

# Remove unreachable objects
git prune --expire now

# Cleanup all refs and run maintenance
git maintenance run

# Schedule maintenance (auto)
git config --global gc.auto 100
git config --global gc.autodetach true

# Optimize repository
git clone --local . /path/to/backup-repo.git
```

---

# BONUS: GET SINGLE FILE FROM ANY COMMIT

## How to Get a Single File from Last Commit or Any Previous Commit

This is one of the most common and practical scenarios in Git. Here are all the methods:

---

## Method 1: Get File from Last Commit (HEAD)

```bash
# Using checkout (most common)
git checkout HEAD -- path/to/file.txt

# Using restore (Git 2.23+)
git restore path/to/file.txt

# Using restore with source
git restore --source=HEAD path/to/file.txt

# View file without changing anything
git show HEAD:path/to/file.txt

# Copy file to current directory
git show HEAD:path/to/file.txt > path/to/file.txt
```

---

## Method 2: Get File from Specific Commit SHA

```bash
# Get file from specific commit
git checkout abc1234 -- path/to/file.txt

# Using restore
git restore --source=abc1234 path/to/file.txt

# View file content
git show abc1234:path/to/file.txt

# Copy to specific location
git show abc1234:path/to/file.txt > /tmp/file.txt
```

---

## Method 3: Get File from N Commits Ago

```bash
# From last 3 commits
git checkout HEAD~3 -- path/to/file.txt

# From last commit (HEAD~1 is same as HEAD, but previous)
git checkout HEAD~1 -- path/to/file.txt

# Using restore
git restore --source=HEAD~3 path/to/file.txt

# View from N commits ago
git show HEAD~5:path/to/file.txt
```

---

## Method 4: Get File from Specific Branch

```bash
# From main branch
git checkout main -- path/to/file.txt

# From remote branch
git checkout origin/main -- path/to/file.txt

# From tag
git checkout v1.0.0 -- path/to/file.txt

# Using restore
git restore --source=main path/to/file.txt
```

---

## Method 5: Get File from Last Commit of Specific Branch

```bash
# Get file as it appears in another branch
git show main:path/to/file.txt

# Get and overwrite current version
git show main:path/to/file.txt > path/to/file.txt

# Get from feature branch
git show feature/my-feature:src/app.js > src/app.js
```

---

## Method 6: Get File from Stash

```bash
# Get file from stash (even if not committed)
git show stash@{0}:path/to/file.txt > path/to/file.txt

# From specific stash
git show stash@{2}:path/to/file.txt > path/to/file.txt
```

---

## Method 7: Get File from Pull Request

```bash
# Fetch PR branch
git fetch origin pull/123/head:pr-123
git checkout pr-123
git show pr-123:path/to/file.txt > path/to/file.txt

# Using GitHub CLI
gh pr checkout 123
git show HEAD:path/to/file.txt > path/to/file.txt
```

---

## Quick Reference Table

| Scenario | Command |
|----------|---------|
| Current commit (HEAD) | `git checkout HEAD -- file.txt` |
| Specific commit | `git checkout abc1234 -- file.txt` |
| 3 commits ago | `git checkout HEAD~3 -- file.txt` |
| Another branch | `git checkout main -- file.txt` |
| Just view, no change | `git show HEAD:file.txt` |
| Copy to location | `git show HEAD:file.txt > /tmp/file.txt` |
| Restore (new syntax) | `git restore --source=HEAD file.txt` |
| From stash | `git show stash@{0}:file.txt` |

---

## Pro Tips for File Retrieval

```bash
# Find file path at specific commit
git ls-tree HEAD~5 --name-only | grep file.txt

# Check file history
git log --follow -- path/to/file.txt

# Get file with history preserved
git checkout -p abc1234 -- file.txt
# Interactive: choose specific hunks

# Extract multiple files
git checkout abc1234 -- dir1/file1 dir1/file2

# Overwrite all files from another branch
git checkout main -- .
```

---

## Cross-Question

> Q: What's the difference between `git checkout -- file` and `git restore --source=HEAD file`?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CHECKOUT vs RESTORE                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  git checkout -- file                                               │
│  - Gets file from index (staging) if staged                        │
│  - Gets from HEAD if not staged                                    │
│  - Can also switch branches (ambiguous)                            │
│                                                                     │
│  git restore --source=HEAD file                                     │
│  - Explicitly gets from specified source (HEAD, commit, etc.)      │
│  - Clearer intent for restoring files                              │
│  - Git 2.23+ recommended approach                                  │
│                                                                     │
│  BOTH achieve the same result for restoring files!                 │
│  restore is just clearer about what you're doing                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Visual Workflow: Complete File Retrieval

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FILE RETRIEVAL DECISION TREE                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Where is the file?                                                 │
│                                                                     │
│  ┌─── HEAD (last commit)                                           │
│  │    └── git checkout HEAD -- file.txt                            │
│  │    OR: git restore --source=HEAD file.txt                        │
│  │    OR: git restore file.txt                                     │
│  │    OR: git show HEAD:file.txt (just view)                       │
│  │                                                                  │
│  ├─── Specific commit (abc1234)                                    │
│  │    └── git checkout abc1234 -- file.txt                         │
│  │    OR: git restore --source=abc1234 file.txt                    │
│  │                                                                  │
│  ├─── N commits ago                                                │
│  │    └── git checkout HEAD~3 -- file.txt                          │
│  │    OR: git restore --source=HEAD~3 file.txt                     │
│  │                                                                  │
│  ├─── Another branch                                               │
│  │    └── git checkout main -- file.txt                            │
│  │    OR: git restore --source=main file.txt                       │
│  │                                                                  │
│  ├─── Tag                                                          │
│  │    └── git checkout v1.0.0 -- file.txt                          │
│  │                                                                  │
│  └─── Stash                                                        │
│       └── git show stash@{0}:file.txt > file.txt                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

*Git & GitHub: 100 Real-World Scenarios*
*Total Scenarios: 100 + Bonus File Retrieval Section*
*Comprehensive Solutions and Cross-Interview Q&A*
