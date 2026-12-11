# Chapter 29: Security, Secrets, and Signing

Security needs to be part of everyday development. Visual Studio helps you inspect code, packages, configuration, and build output, but no IDE can make an application secure automatically. Protect secrets, validate untrusted input, use least privilege, and keep dependencies maintained.

## Learning goals

- Distinguish configuration from secret material.
- Keep credentials out of source control and logs.
- Understand code signing at a high level.
- Review dependency and input risks.
- Use Visual Studio and repository tools as parts of a security workflow.

## Protect secrets

Examples of secrets include passwords, private keys, access tokens, signing credentials, and connection strings that contain passwords. Do not commit them to source files, sample configuration, screenshots, build logs, or issue reports. If a secret is exposed, deleting the file is not enough: rotate or revoke the credential and review repository history and access.

Use local development secret storage or environment variables for development, and an approved secret manager for deployments. A checked-in sample configuration should contain placeholders or safe non-secret defaults. Never use a real production credential in a local tutorial.

## Validate untrusted data

Treat browser requests, files, command-line arguments, and database values as untrusted. Validate shape and range at application boundaries. Use parameterized database APIs, encode output according to its context, and enforce authorization server-side. Client-side validation is helpful for user experience but cannot replace server validation.

## Dependency hygiene

Review package source, publisher, version, license, maintenance, and security advisories before adding a dependency. Restore from trusted feeds and follow repository policy. A package lock file can help make restores more reproducible for some project types; follow the current tooling guidance for your ecosystem.

## Signing

Code signing can help identify a publisher and detect changes to signed artifacts. Signing requires protecting private keys and certificates. Use the platform's documented signing workflow, restrict access to signing material, and avoid putting keys into source control or container images. Signing does not prove an application is safe; it proves information about the signature and artifact integrity under the trust model.

## Visual Studio security review

Use code analysis, dependency advisories, build warnings, and debugger inspection where appropriate. Review exception handling to ensure internal stack traces and secrets are not returned to users. Use least-privilege permissions for local tools, CI jobs, and deployment identities.

## Exercises

1. Search a sample repository for strings that resemble credentials and classify each safely without revealing real values.
2. Replace a committed local password in a toy project with user secrets or an approved environment-based configuration approach.
3. Explain why client-side validation alone does not protect a web API.
4. Review a package before adding it: source, publisher, license, maintenance, and advisories.
5. Write the response steps if a token is accidentally committed.

### Exercise answers

1. Do not paste or publish actual credentials. If one is real, treat it as exposed and rotate it; otherwise replace it with a placeholder.
2. Follow the selected framework's official secret storage instructions and ensure the secret store is outside tracked files.
3. A client can be modified or bypassed, so the server must validate every request and enforce authorization.
4. Use trusted package metadata and security sources, and document why the dependency is needed.
5. Revoke/rotate the token immediately, inspect where it was used, remove it from current files, review repository history, and notify the responsible owner according to policy.

## Challenge: secure a sample API

Review a simple API that accepts a title, writes it to a database, and returns an error when something fails. Create a checklist covering validation, SQL injection, authorization, logging, secrets, dependency source, and safe error responses. Implement two fixes and tests.

### Challenge solution outline

Validate input server-side, use parameterized ORM queries, enforce authorization for protected operations, keep secrets in an approved store, log a correlation identifier and safe context without sensitive payloads, and return generic production errors. Tests should verify blank input rejection and that unauthorized callers cannot perform protected actions. Avoid logging raw tokens or returning stack traces.

## Chapter checklist

- [ ] I keep secrets out of tracked files and build logs.
- [ ] I rotate exposed credentials rather than only deleting them.
- [ ] I validate and authorize on the server.
- [ ] I protect signing material and review dependency trust.

## Further reading

- [Secret Manager in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/app-secrets)
- [Microsoft Security Development Lifecycle](https://www.microsoft.com/securityengineering/sdl)
- [NuGet package security best practices](https://learn.microsoft.com/nuget/consume-packages/package-references-in-project-files)
- [Code signing overview](https://learn.microsoft.com/windows-hardware/drivers/install/digital-signatures)
