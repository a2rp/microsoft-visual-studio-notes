# Chapter 99: Review Exercises, Challenges, and Answer Key

Use this chapter to review the course. Try each question before reading its answer. The answers explain one reasonable approach; many Visual Studio workflows vary by project type, version, and installed workload.

## Quick knowledge check

### Questions

1. What is the difference between a solution and a project?
2. What does a build do, and what does a publish step add?
3. What is the difference between starting with and without the debugger?
4. When should you use a breakpoint?
5. What does package restore do?
6. Why should a pull request run automated tests?
7. Where should a local development secret be stored?
8. What is a migration used for?
9. Why should you profile before optimizing?
10. What does a CI pipeline prove, and what does it not prove?

### Answers

1. A solution groups one or more projects and their configuration. A project defines an app, library, test suite, or other buildable unit.
2. Build compiles and validates project output. Publish prepares output for a target runtime or deployment process; deployment places/runs it in an environment.
3. Starting with the debugger attaches debugging tools; starting without it runs the program without that debugger session.
4. Use a breakpoint to pause execution on a relevant path and inspect state, control flow, and the call stack.
5. Restore resolves the dependencies declared by the project and makes the needed packages available for build/test, subject to configured sources and tooling.
6. Automated tests provide repeatable feedback on behaviors before changes are merged; tests cover only the scenarios they assert.
7. Use a supported local secret store or environment-based mechanism appropriate to the framework. Never commit a real secret.
8. A migration records a database schema change so it can be reviewed and applied in a controlled way.
9. Profiling identifies actual bottlenecks. Optimizing by guess can add complexity without improving the measured workload.
10. CI proves that the configured jobs passed on the tested commit and runner. It does not prove the entire product is defect-free or secure.

## Practical challenge 1: fix a failing build

A project fails after opening it on a new machine. Create a troubleshooting plan with at least five checks before changing source code.

### Suggested answer

Check the first meaningful build diagnostic; installed SDK and target framework; selected startup project/configuration; required Visual Studio workload/components; package source and restore result; repository's `global.json` or documented tool versions; and recent source-control changes. Change one thing at a time and rebuild to record evidence.

## Practical challenge 2: debug a wrong result

An API returns an incorrect total for an order. Describe a debugger workflow and two tests to add.

### Suggested answer

Reproduce with a known order, set breakpoints where line items are loaded and total is calculated, inspect values and call stack, step through the calculation, and compare intermediate totals. Add tests for a normal order and an edge case such as an empty order or a discount/tax boundary. The exact expected behavior should come from the business requirements.

## Practical challenge 3: review a code change

A teammate's change adds a package, modifies a public method, and updates a generated file. What should you inspect?

### Suggested answer

Review the package's source, publisher, license, maintenance, and advisories; understand why it is needed; check API compatibility and callers; inspect tests and documentation; verify whether the generated file should be committed; build and run tests; and inspect the complete diff for secrets or unrelated changes.

## Practical challenge 4: plan a release

Write a small release plan for a web application with a database. Include checks before, during, and after deployment.

### Suggested answer

Before: tie the artifact to a commit, run build/tests/security checks, validate configuration and migration plan, and confirm rollback/backup strategy. During: deploy to the intended environment with protected credentials and apply reviewed migration steps. After: check health, critical endpoints, logs, errors, latency, and database connectivity; retain monitoring and recovery readiness.

## Capstone extension challenge

Extend the Chapter 33 task tracker with persistent storage, filtering, unit tests, and a simple UI. Keep business operations testable without launching the UI. Add a CI workflow and document setup.

### Suggested answer outline

Separate domain/service logic, persistence, and presentation. Use a store abstraction if it helps tests. Write tests for validation, IDs, completion, filtering, and storage failure cases. Keep UI code thin. Add a CI job that restores, builds, and tests the solution on pull requests. Document prerequisites and commands, and keep secrets out of the repository. Run the full workflow from a clean checkout before calling it done.

## Self-assessment

Rate each statement from 1 (need practice) to 5 (can do independently):

- I can create/open a project and select the right startup target.
- I can navigate code, rename symbols, and use editor assistance.
- I can build and interpret compiler errors.
- I can debug a reproducible issue with breakpoints and watches.
- I can write and run unit tests.
- I can use Git to inspect, stage, commit, and sync work.
- I can identify and protect secrets.
- I can profile before optimizing.
- I can publish and verify an artifact safely.
- I can explain the limits of what my tests and pipeline verify.

For any score below 3, revisit the corresponding course chapter and repeat its exercises in a small project. Keep a list of unresolved questions and consult current official documentation where screens, target frameworks, or service steps may have changed.

## Final completion checklist

- [ ] Every chapter file contains explanations, examples, exercises, and answers.
- [ ] The README links to each chapter and describes prerequisites.
- [ ] The project builds and tests where executable examples are included.
- [ ] Links point to authoritative documentation and should be checked for current URLs.
- [ ] Git history contains focused commits and the working tree is clean.

## Keep learning

Visual Studio, .NET, SDKs, and cloud tools change over time. Use these notes as a foundation, then verify current requirements in official Microsoft documentation before installing workloads, selecting frameworks, or deploying an application.

- [Visual Studio documentation](https://learn.microsoft.com/visualstudio/)
- [.NET documentation](https://learn.microsoft.com/dotnet/)
- [Visual Studio release notes](https://learn.microsoft.com/visualstudio/releases/)
