# Chapter 12: Git and Version Control Basics

## What version control gives you

Git records project history as commits. It lets you review changes, create branches, collaborate, and restore earlier versions. Visual Studio includes Git tooling for common tasks, while the Git command line provides another way to perform the same operations.

A repository contains the project and its history. A commit is a saved snapshot with a message. A branch is a movable name for a line of work. A remote is another copy hosted on a service such as GitHub.

## Create or open a repository

From Visual Studio, use the Git menu or the start window to create a repository, clone an existing repository, or open a folder containing Git history. Before committing, confirm the repository root and inspect which files are included.

You can check a local repository from the terminal:

~~~powershell
git status
git log --oneline
~~~

Do not initialize a second repository inside an existing repository unless you intentionally want a nested repository.

## Stage and commit changes

The Git Changes window shows modified, added, and deleted files. Review the diff, stage the intended files, write a descriptive message, and commit.

~~~powershell
git add README.md
git commit -m "Document project setup"
~~~

A focused commit explains one logical change. Avoid vague messages such as update or fix. Before committing, confirm that no secret or generated artifact is included.

## Branches

A branch lets you work on a change without immediately changing the main line.

~~~powershell
git switch -c feature/add-search
~~~

Create branches for focused features or fixes. Commit work on the branch, then merge or open a pull request according to the team's workflow. Switch branches only after saving or committing work you need.

## Push, pull, and remotes

Push sends local commits to a remote. Pull fetches remote updates and integrates them into the current branch. Fetch downloads remote history without changing the current branch.

~~~powershell
git remote -v
git push -u origin feature/add-search
git pull
~~~

The first push of a new branch commonly sets its upstream with -u. Confirm the current branch and remote before pushing. Visual Studio exposes similar operations through Git Changes and the Git Repository window.

## Resolve a merge conflict

A conflict happens when Git cannot automatically combine overlapping changes. Visual Studio can show conflicting sections and let you accept current, incoming, or combined content. Read the code and understand the intended result; blindly accepting one side can discard valid work.

After resolving:
1. Review the merged file.
2. Build and run tests.
3. Mark the conflict resolved.
4. Commit the merge or resolution.
5. Push the branch when ready.

## Ignore files and protect secrets

Use a .gitignore file to exclude generated output, local settings, and other files that should not be versioned. Do not commit passwords, tokens, connection strings with secrets, or private certificates. If a secret was committed, deleting it in a later commit does not erase it from history; rotate the secret and follow the repository's cleanup process.

## Exercises

1. What is a commit?
2. Why create a branch for a feature?
3. What is the difference between push and pull?
4. What should you inspect before committing?
5. What should you do if a secret was accidentally committed?

### Answers

1. A commit is a recorded snapshot of repository changes with metadata and a message.
2. It isolates work so the main branch can remain stable while the feature is developed.
3. Push sends local commits to a remote; pull fetches and integrates remote changes.
4. Review the diff, staged files, repository root, and ensure no generated files or secrets are included.
5. Rotate or revoke the secret immediately and follow the repository's history-remediation process; merely deleting it later is insufficient.

## Challenge: branch, commit, and merge

Create a practice repository or use a disposable project. Add a README line on a feature branch, commit it, switch back to the main branch, merge the feature, and inspect the final history.

### Example command sequence

~~~powershell
git switch -c feature/readme-note
# Edit README.md, then:
git add README.md
git commit -m "Add a README note"
git switch main
git merge feature/readme-note
git log --oneline --graph --decorate
~~~

In Visual Studio, perform the same actions from Git Repository and Git Changes windows. Confirm that both views show the expected branch and commit.

## Chapter checklist

Continue when you can inspect a diff, stage and commit a focused change, create a branch, push to a remote, and explain how to handle a conflict safely.

## Official references

- [Version control with Git in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/version-control/git-with-visual-studio)
- [Git changes window](https://learn.microsoft.com/en-us/visualstudio/version-control/git-make-commit)
- [Create and manage Git branches](https://learn.microsoft.com/en-us/visualstudio/version-control/git-create-branch)
- [Git documentation](https://git-scm.com/docs)
