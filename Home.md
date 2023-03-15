# Topics
* (My) Git workflow
* Useful commands
* Meaning Git commit messages

## Git workflow
* Hybrid of CLI and GUI
* Alias in CLI for common commands
  * Lightweight GUI (eg. Gitx, Fork)
  * Heavyweight GUIs (eg. Github Desktop, SourceTree)
* Squash multiple commits into 1 commit or multiple smaller ones
* Rebase frequently
  * Naturally happens when you are working in main branch
  * If working from a branch, rebase frequently
* Keep a copy of your work in progress in remote
* Using Merge Requests / Pull Requests to review your own code

## Demo
* Workflow
  * Checkout branch
  * Add commits and push to remote regularly
  * Review code locally
  * Review code on remote Git console
* Rebase before merging for a linear tree
* Use merge commits to group your changes, merge with --no-ff whenever possible

## Commands

```
git rebase
```
* `git rebase -i` with squash, fix up
* Do not rebase beyond existing remote history


```
git cherry-pick
```

```
git reflog
```

```
git commit --allow-empty
```




