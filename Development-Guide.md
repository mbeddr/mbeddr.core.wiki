# Development Guide

This document describes how we use git in the mbeddr project for contributing changes.

## Commit messages

In case you commit a major change that relates to a GitHub issue, then your commit message should always start with the issue title, followed by a **short** optional paragraph (not longer than 80 chars) describing the change:
```
ClassCastException on FilteringActionManager #1207

Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
```

In contrast, if your commit is just a minor fix, then you simply mention the modified mbeddr subsystem (e.g., `mpsutil:`, `core:` or `ext:`) and provide a short description, followed by a **short** optional paragraph (not longer than 80 chars) describing the change: 
```
core,ext: Lorem ipsum dolor sit amet.

Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
```

The optional paragraph at the end of your commit message contains further information about the change: tests were added or describe why the fix was necessary, maybe there are special conditions when the issue surfaces. This is also the place where you can put Github [issue command](https://help.github.com/articles/closing-issues-via-commit-messages/) to close or reference other issues.

## Branches
In our development process we make heavy use of branches. You should commit your changes on a branch, if your task requires more than one commit.

We have to types of branches: `feature` and `refactor`. First should be used for new features, second for bug fixes or code refactorings. They are  distinguished by prefix: a feature branch **my-awesome-stuff** would be named `feature/my-awesome-stuff` or `refactor/my-awesome-stuff`, if it is a refactoring branch. Both kind of branches should be short living (a couple of days) to reduce the risk of diverting to far from master and causing huge afford to merge. Ideally, no commits happen directly to master and every commit is first of all evaluated on a feature/refactoring branch. 

### Merging
Once your work is done it needs to be integrated into the master branch. Because your branch most likely  diverted from master, merging it into master would normally end up with a merge commit on the master branch. We have learned the hard way that merging clutters git history and makes all intermediate commits of the branch end up in master. To prevent this, our suggested workflow is to rebase your branch onto master and thereby squash all your commits into a single one. 

## Example

This example shows you how to integrate your branch into the master branch by using **rebase** instead of **merge**.

Below you can see our starting point in the repository:
```
* 1ed51e3        (HEAD -> master) added another file
* 5cee848        initial commit
```
 
Now we create our new feature branch named `feature/my-awesome-stuff` and commit some changes on it. While we worked on our branch someone else commited changes into the master branch. Hence, for integrating our changed into master we would end up with a merge:

```
* 3c36424        (HEAD -> master) fixed some super important issue
| * 66beba4      (feature/my-awesome-stuff) more work on my awesome feature
| * cca995e      did some stuff
|/
* 1ed51e3        added another file
* 5cee848        initial commit
```

In order to get our commits into master, we first all make sure our local history is up to date by running `git fetch`. Next, we rebase our commits and this way prevent a merge from happening. This is achieved with the following git command on our branch: `git rebase -i origin/master`. Git will now ask us how to proceed with our commits:

```
pick cca995e did some stuff
pick 66beba4 more work on my awesome feature
```

We now squash both commits into a single commit while rebasing:

```
pick cca995e did some stuff
squash 66beba4 more work on my awesome feature
```

After we did this, git will ask us to enter a message for the new commit. The default message it offers is simple a concatenation of all the commits messages from the commits to squash. However, you want to make the new commit message fit the pattern described in 
[Commit Messages](https://github.com/mbeddr/mbeddr.core/wiki/Development-Guide#commit-messages).

After rebasing our git history looks like this:
```
* afc0fb5        (HEAD -> feature/my-awesome-stuff)  42: super awesome feature
* 3c36424        (master) fixed some super important issue
* 1ed51e3        added another file
* 5cee848        initial commit
```

We still have to branches, now its time to merge them! Change your git branch to master. Make sure you have pulled from the remote and your branch is up to date! Now run `git merge --ff-only feature/my-awesome-stuff` the `--ff-only` is important to force git to not merge if it would produce a merge commit.

Now git history looks like this:

```
* afc0fb5        (HEAD -> master, feature/my-awesome-stuff)  42: super awesome feature
* 3c36424        fixed some super important issue
* 1ed51e3        added another file
* 5cee848        initial commit
```

We have not created a merge commit and all commits from our branch appear as a single commit in the git history. You are good to go to push back to the repo. But wait, what if somebody has changes things in the meantime on remote, wouldn't the pull create a new merge? Yes it would! Therefor **don't** use a plain `git pull` but use `git pull --rebase` in case you are pulling from the repo into your local master branch. This way git will not produce a new merge commit but rebase your local changes on top of the remote changes.

## Proposal: Test Organization
### Naming
The test solution for language `com.mbeddr.x.lang` should be named `test.com.mbeddr.x.lang`. Respectively, the test solution for solution `com.mbeddr.y.sol`should be named `test.com.mbeddr.y.sol`. If we need a special language for testing purposes, it should be named `test.com.mbeddr.x.[lang|sol].testsupport` (or similar suffix).

This way, we can easily discriminate between "real" code below namespace `com.mbeddr` and test code below namespace `test`. We should also place any demo or playground modules outside the `com.mbeddr` namespace for the same reason.

By following this scheme, we can easily build productive code in the UI by building everything below `com.mbeddr` in the Modules Pool, and be assured not to be interfered by test, demo, or playground code.

### Project Structure
All languages, solutions, tests, demos, and playgrounds of one feature should be placed below a common virtual folder bearing the name of the feature. An exception might be build models.

This allows us to quickly access all artifacts constituting one feature.

### File System
All test code should be placed in a special folder in the file system:
```
${PROJECT_HOME}/
  solutions/   Contains all productive solutions
  languages/   Contains all productive languages
  tests/       Contains all solutions and languages required for test, demo, playground
```