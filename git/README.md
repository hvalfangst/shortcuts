# Git Commands (Terminal)

## Basic Commands
- `git status` - Check repository status
- `git add .` - Stage all changes
- `git add filename` - Stage specific file
- `git commit -m "message"` - Commit with message
- `git push` - Push to remote repository
- `git pull` - Pull from remote repository
- `git clone url` - Clone repository from remote

## Branch Management
- `git branch` - List local branches
- `git branch -a` - List all branches (local and remote)
- `git checkout branch-name` - Switch to existing branch
- `git checkout -b branch-name` - Create and switch to new branch
- `git merge branch-name` - Merge branch into current branch
- `git branch -d branch-name` - Delete local branch
- `git push origin --delete branch-name` - Delete remote branch

## History and Information
- `git log` - View commit history
- `git log --oneline` - View commit history (compact)
- `git log --graph` - View commit history with graph
- `git show commit-hash` - Show specific commit details
- `git diff` - Show unstaged changes
- `git diff --staged` - Show staged changes
- `git diff branch1..branch2` - Compare branches

## Undoing Changes
- `git reset HEAD filename` - Unstage file
- `git checkout -- filename` - Discard changes to file
- `git reset --soft HEAD~1` - Undo last commit (keep changes staged)
- `git reset --hard HEAD~1` - Undo last commit (discard changes)
- `git revert commit-hash` - Create new commit that undoes previous commit

## Remote Management
- `git remote -v` - Show remote repositories
- `git remote add origin url` - Add remote repository
- `git fetch` - Download changes without merging
- `git push -u origin branch-name` - Push and set upstream branch

## Stashing
- `git stash` - Temporarily save changes
- `git stash pop` - Apply and remove most recent stash
- `git stash list` - List all stashes
- `git stash apply stash@{n}` - Apply specific stash
- `git stash drop stash@{n}` - Delete specific stash

## Configuration
- `git config --global user.name "Your Name"` - Set global username
- `git config --global user.email "email@example.com"` - Set global email
- `git config --list` - Show current configuration