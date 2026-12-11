# Chapter 31: CI/CD with GitHub Actions and Azure DevOps

Continuous integration (CI) automatically builds and tests changes. Continuous delivery/deployment (CD) prepares or releases an application through defined environments. Visual Studio can connect to source control and Azure services, while hosted automation runs independently of a developer's machine. This chapter introduces the pipeline concepts; exact configuration syntax and service features can change.

## Learning goals

- Explain workflow triggers, jobs, steps, runners, artifacts, and environments.
- Set up a basic build-and-test workflow for a .NET repository.
- Store deployment credentials as protected secrets.
- Understand how Visual Studio fits into a pipeline-based release process.

## Pipeline concepts

A trigger starts a workflow, such as a push or pull request. A runner provides the machine. A job contains steps that run commands or actions. An artifact preserves output for later jobs or release. An environment can add approvals and scoped configuration. Keep CI workflows small, readable, and least-privileged.

## Example GitHub Actions workflow

Save this as `.github/workflows/dotnet.yml` and update the SDK version, solution path, and test layout to match your repository. Check the current official actions documentation for supported action versions and security guidance.

~~~yaml
name: Build and test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 8.0.x
      - name: Restore
        run: dotnet restore Example.sln
      - name: Build
        run: dotnet build Example.sln --configuration Release --no-restore
      - name: Test
        run: dotnet test Example.sln --configuration Release --no-build
~~~

The example uses illustrative pinned major action tags and an example SDK target. Select versions supported by your project and current runner policy; avoid copying outdated configuration blindly. If your project uses another framework or SDK, adapt the workflow accordingly.

## Run CI before merge

A pull request workflow can provide evidence before code is merged. Require relevant checks in branch protection when appropriate. A passing pipeline only verifies the checks it actually ran; it does not prove the app has no defects. Include build, unit tests, and any meaningful integration or security checks that fit the project.

## Deployment workflow

For deployment, use separate jobs/environments, protect secrets, and apply least privilege. Prefer short-lived identity federation or the hosting provider's recommended authentication over long-lived credentials when supported. Restrict deployment to trusted branches and environments. Do not print secrets in logs.

## Azure DevOps and Visual Studio

Azure DevOps can host repositories, pipelines, test plans, and artifacts. Visual Studio supports connecting to Azure DevOps and managing work. Pipeline YAML and UI configuration vary by project and service updates. Keep pipeline definitions in source control when possible so changes can be reviewed alongside application code.

## Exercises

1. Identify the trigger, runner, job, and three steps in the sample workflow.
2. Adapt the workflow to your real solution and run it on a feature branch.
3. Add a test project and verify that the pipeline fails when a test fails.
4. Explain why a deployment secret should not be stored in workflow YAML.
5. Add an artifact step for a publish directory, following current official actions docs.

### Exercise answers

1. Trigger: push/pull request on `main`; runner: Windows hosted runner; job: `build-and-test`; steps: checkout, install SDK, restore, build, test.
2. Replace solution path and SDK with supported project values, then open a pull request to observe the workflow result.
3. Introduce a controlled failing test, confirm the CI job fails, then revert the test change.
4. Workflow YAML is committed and visible to repository readers; use protected secret storage or federated identity.
5. Use a maintained artifact upload action and include only intended files; don't upload credentials or local developer artifacts.

## Challenge: protect the main branch

Configure a pipeline that restores, builds, and tests the project on pull requests. Require it before merge. Add a release job that publishes only from a trusted branch or protected environment and uses no credentials in repository files.

### Challenge solution outline

Create a pull request workflow with least-privilege read permissions and reliable test steps. Configure repository branch protection to require the check. For deployment, use environment protections, scoped secrets or short-lived identity, and only run from approved refs. Test the workflow with a harmless sample change and confirm failure blocks merge when policy says it should.

## Chapter checklist

- [ ] I can identify CI workflow components.
- [ ] Build and tests run automatically for changes.
- [ ] Workflow permissions and deployment access are limited.
- [ ] Secrets are stored outside committed workflow files.

## Further reading

- [GitHub Actions documentation](https://docs.github.com/actions)
- [Building and testing .NET](https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-net)
- [Azure Pipelines documentation](https://learn.microsoft.com/azure/devops/pipelines/)
- [Visual Studio and Azure DevOps](https://learn.microsoft.com/visualstudio/azure-devops/)
