---
name: github-sync
description: "Safely commit and push code to GitHub with automatic conflict detection, resolution guidance, and version consistency checks."
---

# GitHub Sync Skill

## Overview

This skill provides a safe and reliable workflow for committing and pushing code to GitHub repositories. It handles conflict detection, provides resolution guidance, and ensures version consistency before pushing changes.

## Core Workflow

When invoked, this skill executes the following steps:

### 1. Pre-Sync Validation

**Check Repository Status:**
- Verify the current directory is a git repository
- If not initialized, ask user whether to initialize git and set up remote
- Check for uncommitted changes using `git status`
- Identify untracked, modified, and deleted files

**Check Remote Connection:**
- Verify remote repository is configured (`git remote -v`)
- If no remote exists, prompt user to add one
- Test connectivity to remote repository

### 2. Fetch Latest Changes

**Sync with Remote:**
- Run `git fetch origin` to get latest remote state
- Compare local branch with remote using `git status -sb`
- Identify if local is ahead, behind, or diverged from remote

**Divergence Detection:**
- If local is behind: Inform user and recommend pulling first
- If local is ahead: Safe to proceed with push
- If diverged: Conflict situation detected, proceed to conflict handling

### 3. Commit Local Changes

**Stage Changes:**
- Show user all changes to be committed
- Ask user to confirm which files to stage
- Use `git add` for selected files
- Option to stage all with `git add .` or selective staging

**Create Commit:**
- Analyze staged changes to draft meaningful commit message
- Follow repository's commit message style (check recent commits)
- Include summary of changes (new features, bug fixes, refactoring, etc.)
- Add co-author tag: `Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>`
- Execute commit with `git commit -m "message"`

### 4. Conflict Handling

**Pull with Rebase Strategy:**
- If remote has new commits, pull with rebase: `git pull --rebase origin <branch>`
- This replays local commits on top of remote commits
- Reduces merge commits and keeps history clean

**Conflict Detection:**
- Monitor for merge conflicts during pull/rebase
- If conflicts occur, run `git status` to identify conflicted files
- Use `git diff` to show conflict markers

**Conflict Resolution Guidance:**
- List all conflicted files with their paths
- For each file, show the conflict sections
- Explain the conflict: what changed locally vs remotely
- Provide resolution options:
  1. Keep local changes
  2. Accept remote changes
  3. Manually merge both changes
  4. Abort and review manually

**Resolution Execution:**
- Based on user choice, resolve conflicts
- Use `git checkout --ours <file>` for local version
- Use `git checkout --theirs <file>` for remote version
- For manual merge, guide user to edit files and remove conflict markers
- After resolution, stage resolved files: `git add <file>`
- Continue rebase: `git rebase --continue`

**Abort Option:**
- If user wants to abort: `git rebase --abort`
- Restore to pre-sync state
- User can review and resolve manually

### 5. Version Consistency Checks

**Pre-Push Validation:**
- Run tests if test command exists (check package.json, Makefile, etc.)
- Verify build succeeds if build command exists
- Check for common issues:
  - Uncommitted package-lock.json or requirements.txt changes
  - Version number mismatches in package.json, setup.py, etc.
  - Breaking changes in API contracts

**Version File Checks:**
- Identify version files (package.json, pyproject.toml, Cargo.toml, etc.)
- Compare version numbers with remote
- If version unchanged but code changed, warn user
- Suggest version bump if appropriate

### 6. Push to Remote

**Safe Push:**
- Push commits to remote: `git push origin <branch>`
- If push rejected (remote has new commits), restart from step 2
- Use `--force-with-lease` only if explicitly requested and safe

**Push Verification:**
- Confirm push succeeded
- Show remote URL and branch
- Display commit hash and message
- Provide link to view changes on GitHub (if possible)

### 7. Post-Sync Summary

**Report Results:**
- Summary of commits pushed
- Files changed statistics
- Any warnings or issues encountered
- Next steps or recommendations

## Error Handling

**Common Errors:**
- Authentication failures: Guide user to set up SSH keys or tokens
- Network issues: Suggest checking connection and retrying
- Permission denied: Check repository access rights
- Detached HEAD state: Guide user to checkout proper branch

**Safety Measures:**
- Never use `git push --force` without explicit user confirmation
- Always fetch before push to detect conflicts early
- Create backup branch before complex operations
- Provide clear rollback instructions if something goes wrong

## Usage Examples

**Basic usage:**
```
/github-sync
```

**With custom commit message:**
```
/github-sync -m "feat: add user authentication"
```

**Dry run (show what would happen):**
```
/github-sync --dry-run
```

## Key Principles

- **Safety First**: Always fetch and check for conflicts before pushing
- **Clear Communication**: Explain what's happening at each step
- **User Control**: Ask for confirmation on important operations
- **Conflict Transparency**: Show exactly what conflicts exist and why
- **Version Awareness**: Check version consistency to prevent issues
- **Rollback Ready**: Provide clear instructions to undo if needed
