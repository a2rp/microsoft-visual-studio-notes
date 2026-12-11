# Chapter 32: Troubleshooting, Repair, and Maintenance

When Visual Studio or a project fails, collect evidence and isolate the smallest cause before changing the installation. Build output, error list, activity logs, project files, recent changes, and a clean reproduction often reveal more than reinstalling the IDE immediately.

## Learning goals

- Read build and runtime errors systematically.
- Distinguish an IDE problem from a project or environment problem.
- Use safe repair and reset steps in a sensible order.
- Keep the IDE and project tooling maintained.

## A troubleshooting sequence

1. Record the exact error and what action produced it.
2. Identify whether it affects one file, one project, one solution, or all projects.
3. Check recent changes, selected startup project, target framework, SDK, and installed workload.
4. Clean and rebuild only when appropriate; inspect the first meaningful error, not just cascading messages.
5. Reproduce with a minimal project or another machine if possible.
6. Search official documentation and known issues using the exact version and error text.
7. Change one thing at a time and record the result.

The first compiler error often causes many later errors. Fix the earliest relevant error and build again before chasing every follow-on message.

## Build and restore issues

Check that the solution points to existing project files and that the required SDK/workload is installed. Package restore failures may come from network access, feed configuration, credentials, or incompatible package versions. Do not clear caches or change feeds blindly; capture the error and inspect the configured package sources first.

For a stuck or corrupted IDE state, closing and reopening Visual Studio may help. If a project-specific cache is suspected, use documented cleanup steps and ensure generated files can be recreated. Avoid deleting unknown directories or source files.

## Activity logs and repair

Visual Studio can produce diagnostic activity logs using documented command-line options. Review logs for extension load failures, package errors, and repeated exceptions. If a problem affects the IDE broadly after verifying updates and extensions, use Visual Studio Installer's repair workflow. Repair can take time and may change installed components; preserve important settings and note workloads first.

Safe Mode or disabling recent extensions can help determine whether an extension causes the issue. Reinstalling everything should not be the first diagnostic step.

## Maintenance habits

Keep Visual Studio and SDKs on supported versions for your projects. Use Visual Studio Installer to add/remove workloads deliberately. Keep repositories independent of personal paths, document required tooling, and commit project configuration changes with a clear explanation. Back up important work before major upgrades or repairs.

## Exercises

1. Take a sample compiler error and identify file, line, project, and first meaningful cause.
2. Determine whether a failure affects one project or all projects using a small clean sample.
3. Check installed SDK versions and compare them with a project's target.
4. Find the current official instructions for collecting a Visual Studio activity log.
5. Create a safe pre-repair checklist for workloads, source backup, and settings.

### Exercise answers

1. Open the Error List or build output, navigate to the first relevant diagnostic, and inspect surrounding code and project context.
2. If only one project fails, inspect its configuration/dependencies. If a clean sample also fails, investigate IDE/workload/environment.
3. Use `dotnet --list-sdks` and inspect the project target/framework settings; install or select a compatible supported SDK.
4. Use the current Microsoft Visual Studio command-line/activity-log documentation, since command details may change.
5. Confirm source is committed/backed up, note workloads and extensions, and preserve settings before changing installation components.

## Challenge: diagnose a broken build

A solution built yesterday but now fails with many errors after an SDK update. Use a structured process to identify whether the cause is a changed target, package restore, workload, or source change. Write down the evidence before applying a fix.

### Challenge solution outline

Check Git status and recent commits, inspect the first error, identify installed SDKs, review `global.json` if present, check target framework support and workload components, and restore packages from configured feeds. Reproduce with the prior SDK when feasible. Change one factor, rebuild, and record why it fixed the issue. Avoid deleting project configuration just to silence diagnostics.

## Chapter checklist

- [ ] I capture exact errors and reproduce before changing things.
- [ ] I fix first causes instead of chasing cascades.
- [ ] I distinguish project, extension, workload, and IDE issues.
- [ ] I use Installer repair only after narrower checks.

## Further reading

- [Visual Studio troubleshooting](https://learn.microsoft.com/visualstudio/ide/troubleshooting-visual-studio)
- [Visual Studio Installer](https://learn.microsoft.com/visualstudio/install/install-visual-studio)
- [dotnet SDK selection](https://learn.microsoft.com/dotnet/core/tools/global-json)
