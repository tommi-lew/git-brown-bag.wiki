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
git bisect
```
[https://www.git-tower.com/learn/git/faq/git-bisect](https://www.git-tower.com/learn/git/faq/git-bisect)

```
git commit --allow-empty
```

# Commit messages

### Meaningful messages
* Assume that the project management tool may change
* Communicate briefly sufficiently in 1st line
* Use verbs in their base form - “add” vs “adds” vs “added”
* Provide more detailed description from the 3rd line onwards

Example
```
[PROJ-9627] Add ability for admin user to set discount prices
<empty space>
- This is a additional price field and does not impact the existing "price" field that allows the operations team to set the selling price
- Note that this does not include customer facing UI
```

### Conventional commits
[https://www.conventionalcommits.org/en/v1.0.0/](https://www.conventionalcommits.org/en/v1.0.0/)


# Git GUI
* [https://git-fork.com/](https://git-fork.com/)
* [https://gitx.frim.nl/](https://gitx.frim.nl/), [https://rowanj.github.io/gitx/](https://rowanj.github.io/gitx/)

