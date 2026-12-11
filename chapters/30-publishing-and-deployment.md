# Chapter 30: Publishing and Deployment

Publishing turns a development project into an artifact or running application for users. The steps differ by application type and hosting platform. Visual Studio can help create publish profiles and deployment packages, but a successful publish command does not by itself verify configuration, security, availability, or rollback readiness.

## Learning goals

- Distinguish build, publish, package, and deploy.
- Select a target-appropriate publish method.
- Separate development and production configuration.
- Verify a deployment and plan a rollback.

## The deployment path

A typical path is: restore dependencies, build, run tests, publish an artifact, deploy it to a target, and verify health. Keep the artifact and deployment configuration traceable to a source commit. Use separate environments for development, staging, and production when practical.

For .NET apps, Visual Studio's Publish workflow can target supported platforms such as folders, web hosts, containers, or cloud services. Available destinations vary. `dotnet publish` is another route for creating deployment output. Read the target platform's current instructions to decide whether the app should be framework-dependent, self-contained, containerized, or packaged in another format.

~~~powershell
dotnet publish .\src\ExampleApp\ExampleApp.csproj -c Release -o .\artifacts\ExampleApp
~~~

This command is illustrative: project path and target-specific options differ. Build and test before publishing. Avoid copying local development secrets into the published artifact.

## Configuration and secrets

Production configuration should be supplied securely by the runtime environment or platform. Avoid checking credentials into publish profiles or source control. Verify that logging, error pages, TLS, allowed hosts, and database endpoints are appropriate for the deployment target.

## Verify and recover

After deploying, verify the expected version, health endpoint, key user workflow, logs, and dependencies. Monitor for errors and latency. Have a rollback or forward-fix plan before a risky release. Database changes may not be safely reversible, so plan migrations separately and use backups and tested recovery procedures.

## Exercises

1. Explain build vs. publish vs. deploy in one sentence each.
2. Publish a sample app to a local folder in Release configuration.
3. Inspect the output and identify files that should not contain development secrets.
4. Write a post-deployment smoke test for a web app or desktop installer.
5. Describe one rollback approach and one case where rollback may be unsafe.

### Exercise answers

1. Build compiles the project; publish prepares output for a target; deploy places/runs that output in an environment.
2. Use Visual Studio's Publish workflow or `dotnet publish`, adapting paths and options to the actual project.
3. No production credential should appear in tracked or published configuration. If one does, rotate it and correct the source.
4. Check the running version, health endpoint, a critical page/API, and expected dependency connectivity without exposing sensitive output.
5. Redeploy a known previous artifact or use a platform rollback. A destructive database schema/data migration may not be reversible without a planned restore or forward fix.

## Challenge: release checklist

Create a release checklist for a sample app that covers tests, artifact version, secret configuration, deployment target, smoke tests, monitoring, and rollback. Run it against a local or staging deployment and record pass/fail evidence.

### Challenge solution outline

Tie the artifact to a commit identifier; run relevant tests; verify required configuration is present without printing secret values; deploy to the intended environment; check health and one critical workflow; observe logs/metrics; and ensure a known recovery plan. A checklist should name owners and evidence, not merely say “looks good.”

## Chapter checklist

- [ ] I distinguish build, publish, and deployment.
- [ ] I use Release output and target-specific settings.
- [ ] I keep secrets out of profiles and artifacts.
- [ ] I verify the live result and plan recovery.

## Further reading

- [Publish .NET apps](https://learn.microsoft.com/dotnet/core/deploying/)
- [Visual Studio publishing overview](https://learn.microsoft.com/visualstudio/deployment/)
- [ASP.NET Core deployment](https://learn.microsoft.com/aspnet/core/host-and-deploy/)
