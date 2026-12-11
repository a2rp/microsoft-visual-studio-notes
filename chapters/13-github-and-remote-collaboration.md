# Chapter 13: GitHub and Remote Collaboration

## Local repository and GitHub repository

A local Git repository stores files and history on your computer. A GitHub repository is a hosted remote copy that teammates can access according to its visibility and permissions. Linking them does not automatically publish every local file; you choose commits and push them.

In Visual Studio, you can clone a GitHub repository, open a local repository, or publish a local repository to GitHub. The exact prompts depend on sign-in state, repository permissions, and the installed Visual Studio version.

## Clone a repository

Cloning downloads a remote repository and creates a local working copy.

~~~powershell
git clone https://github.com/example-org/sample-app.git
cd sample-app
git status
~~~

For a private repository, you need permission and an approved authentication method. Never paste access tokens into source files, shell history, screenshots, or commit messages.

## Create a branch and publish changes

A common collaboration workflow:

1. Pull or fetch the latest main branch.
2. Create a feature branch.
3. Make a focused change.
4. Build and test.
5. Commit the change.
6. Push the branch.
7. Open a pull request for review.

~~~powershell
git switch main
git pull
git switch -c feature/improve-help
# Make and test a change.
git add .
git commit -m "Improve command help"
git push -u origin feature/improve-help
~~~

Before using git add ., inspect status and ensure the repository has a correct .gitignore. Staging specific files is safer when you are uncertain.

## Pull requests

A pull request (PR) proposes merging one branch into another. It gives reviewers a focused diff, discussion, checks, and approval workflow. A PR should explain what changed, why, and how it was tested.

Visual Studio can integrate with GitHub features in supported configurations, while web-based review remains common. Follow the repository's branch protection and review rules.

## Keep the branch current

Remote branches can change while you work. Fetch updates and integrate them according to the team's policy. If the branch has diverged, Git may require a merge or rebase. Do not rewrite shared history without agreement.

A conflict means Git could not automatically combine overlapping edits. Use the conflict editor, inspect both versions, produce the intended result, run tests, then commit the resolution.

## Authentication and permissions

Use an approved Git credential manager or sign-in flow. Access tokens are credentials: keep them in secure storage and give them only required scopes. A successful sign-in does not grant permission to every repository. Check the account, organization membership, and repository access when a push is denied.

## Exercises

1. What does cloning create?
2. Why work on a feature branch?
3. What does a pull request ask reviewers to do?
4. What should a PR description include?
5. Why should you inspect status before git add .?
6. What is a conflict?

### Answers

1. A local working copy with the repository's files and history.
2. It isolates the change from the main branch and gives reviewers a focused diff.
3. Review and consider merging the proposed changes into the target branch.
4. The change, its purpose, and how it was tested.
5. It may stage generated files, local settings, or secrets that should not be committed.
6. It is a set of overlapping changes Git could not combine automatically.

## Challenge: prepare a pull request

Clone a repository you own or use a practice repository. Create a feature branch, change one documentation sentence, commit and push it, then prepare a PR with a clear title, summary, and test note. Do not merge into a shared project without following its review policy.

### Example PR summary

- Change: clarify the setup instruction in README.
- Reason: a new contributor could not tell which workload to install.
- Validation: checked the link and followed the setup steps on a test project.

## Chapter checklist

Continue when you can clone a repository, create and push a branch, prepare a useful PR, and explain the role of review and authentication.

## Official references

- [Git and GitHub in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/version-control/git-with-visual-studio)
- [Clone a repository](https://learn.microsoft.com/en-us/visualstudio/version-control/git-clone-repository)
- [GitHub pull requests](https://docs.github.com/en/pull-requests)
- [GitHub authentication](https://docs.github.com/en/authentication)
