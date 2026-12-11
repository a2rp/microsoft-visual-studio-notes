# Chapter 16: NuGet Packages and Dependency Management

## What is NuGet?

NuGet is the package manager used by .NET projects to consume reusable libraries and tools. A package can provide compiled code, analyzers, build tasks, or other assets. A project can depend on direct packages and on packages those dependencies require.

Visual Studio integrates NuGet through the Package Manager UI and Package Manager Console. The exact interface depends on project type and installed tools.

## Add a package in Visual Studio

1. Select the project in Solution Explorer.
2. Choose **Project > Manage NuGet Packages**.
3. Select the package source, commonly nuget.org for public packages.
4. Search for the package by its package ID.
5. Review its owner, description, supported frameworks, version, and dependencies.
6. Select a version compatible with the project and install it.
7. Build and test the project.

Do not install a package only because its name looks familiar. Check that it is the intended package and comes from a source you trust.

## Package ID and namespace

A NuGet package ID and a code namespace are related concepts but are not guaranteed to have the same name. After installing a package, use its documentation to find the correct namespace and API.

For example, a project can add a PackageReference in its project file:

~~~xml
<ItemGroup>
  <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
</ItemGroup>
~~~

The version is an example, not a recommendation to always use that version. Select a currently supported version that is compatible with the project and team policy.

## Restore dependencies

Restore downloads or locates packages declared by the project. Visual Studio often restores automatically after project changes. You can also use the CLI for supported .NET projects:

~~~powershell
dotnet restore
dotnet build
~~~

Restore does not mean that every dependency is safe or up to date. Review the dependency list and source configuration.

## Update and remove packages

The NuGet Package Manager can show installed packages and available updates. Update intentionally, one group at a time when needed, then build and run tests. A package update may introduce API changes or change transitive dependencies.

Remove a package through the package manager or project file, then verify that no code or project configuration still requires it. Avoid manually deleting arbitrary cache folders to fix package issues.

## Package sources and supply-chain safety

NuGet can use multiple package sources, including private feeds. A repository-level NuGet.Config can configure sources. Source mapping can restrict which feeds are allowed to provide particular package IDs when supported by the project's tooling.

A package can execute build tasks or contain code that runs in your application. Protect package feeds and credentials, prefer trusted sources, review package maintenance and license information, and monitor vulnerability advisories. Do not put feed passwords or access tokens in a committed configuration file.

## Direct and transitive dependencies

A direct dependency is declared by your project. A transitive dependency is brought in by another package. Transitive packages can affect the application even though your code does not reference them directly.

~~~powershell
dotnet list package
~~~

Use the package list and project file to understand dependencies. Central package management may be used in multi-project solutions to keep versions consistent; follow the repository's chosen approach.

## Example: serialize a small object

After installing a JSON library such as Newtonsoft.Json, use the documented API:

~~~csharp
using Newtonsoft.Json;

var item = new { Name = "Notebook", Quantity = 2 };
string json = JsonConvert.SerializeObject(item);

Console.WriteLine(json);
~~~

This example is for learning. Review the library's current docs and licensing before using a package in a real project.

## Exercises

1. What does NuGet manage?
2. Where can you add a package in Visual Studio?
3. Does a successful restore prove every package is safe?
4. What is a transitive dependency?
5. Why should you test after updating a package?
6. Why should feed credentials not be committed?

### Answers

1. Reusable libraries, tools, analyzers, and other package assets used by a project.
2. Through **Project > Manage NuGet Packages**, or another supported NuGet workflow.
3. No. Restore confirms packages can be resolved; it does not assess every security, licensing, or maintenance risk.
4. A dependency required by another package rather than declared directly by your project.
5. Updates can change APIs or transitive dependencies and can introduce behavior changes.
6. A committed credential can be copied and used by anyone who can read repository history.

## Challenge: add and verify a dependency

In a disposable .NET console project, add a JSON package from the package manager, serialize a small object, build, run, and inspect the project file. Then remove the package and confirm the project still builds after deleting the code that used it.

### Example answer

I confirmed the package ID and source, added it through Manage NuGet Packages, used the package's documented namespace, and verified the PackageReference appeared in the project file. After removal, I deleted the dependent code and rebuilt successfully.

## Chapter checklist

Continue when you can add, restore, inspect, update, and remove packages; distinguish direct and transitive dependencies; and protect private feed credentials.

## Official references

- [Install and manage packages in Visual Studio](https://learn.microsoft.com/en-us/nuget/tools/package-manager-ui)
- [NuGet package quickstart for Visual Studio](https://learn.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio)
- [Package restore](https://learn.microsoft.com/en-us/nuget/consume-packages/package-restore)
- [Package source mapping](https://learn.microsoft.com/en-us/nuget/consume-packages/package-source-mapping)
