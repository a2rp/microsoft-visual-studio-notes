# Chapter 07: Build, Compile, and Dependencies

## What happens during a build?

A build runs the steps needed to turn project source and dependencies into output. For a C# project, the compiler checks syntax and type rules, then produces assemblies and related files. Other project types may use different compilers and build tools.

A build can fail because of a syntax error, missing SDK, incompatible dependency, project configuration, or a custom build step. Read the first useful error and its file and line information.

## Build commands

Visual Studio provides several build commands:

- **Build Solution** builds projects that need updating.
- **Rebuild Solution** cleans and builds the solution again.
- **Clean Solution** removes generated build output for the selected configuration.
- **Build Project** builds only the selected project and required dependencies.

Rebuild can help when generated output is stale, but it is not a general fix for every error. Understand the error first.

## Configurations and platforms

Common configurations include Debug and Release.

- **Debug** is intended for development and debugging. It commonly includes symbols and settings that make inspection easier.
- **Release** is intended for optimized output and distribution. Exact settings depend on the project.

A platform target such as Any CPU, x64, or ARM64 controls the architecture or target supported by the build. Not every project supports every target.

Select the configuration and platform in the toolbar or project settings. Build the configuration you intend to run or publish.

## Read build output and diagnostics

The Error List summarizes errors and warnings. The Output window contains detailed build messages. If the error list looks empty but the build failed, check Output and select the build output category.

A useful troubleshooting sequence:

1. Read the first relevant error, including project and file.
2. Check whether the project targets an installed SDK.
3. Confirm referenced projects and packages restore successfully.
4. Fix the underlying source or configuration.
5. Rebuild and verify the error is gone.

Warnings may indicate reliability or compatibility risks. Do not silence them without understanding why they occur.

## Project dependencies and references

A project may depend on another project, a framework, or a package. A project reference usually points to another project in the solution. A package reference declares a NuGet dependency. The build system resolves dependencies and uses them during compilation.

Keep dependencies explicit. Avoid copying compiled DLL files into a project as a substitute for a proper project or package reference unless the deployment design specifically requires it.

## Build from the command line

For supported .NET projects, the dotnet CLI can build a project or solution. Open a terminal in the project directory:

~~~powershell
dotnet build
~~~

To choose a configuration:

~~~powershell
dotnet build -c Release
~~~

The CLI and Visual Studio may use different SDK selection, environment variables, or configuration. If they produce different results, compare the SDK version, current directory, environment, and project settings.

## Build output folders

Generated files are usually placed under folders such as bin and obj in .NET projects. These are build artifacts. Source control typically ignores them because they can be regenerated. Do not delete unknown folders indiscriminately; confirm a folder is generated output before removing it.

## Exercises

1. What is the purpose of a build?
2. How is Rebuild different from Build?
3. Why might a project fail to build after opening it on a new computer?
4. Where can you find detailed build messages?
5. Why is it useful to build the Release configuration before publishing?
6. What does a project reference represent?

### Answers

1. It runs tools that validate and produce the project's output.
2. Rebuild cleans generated output and then builds again; Build may reuse existing output when it is up to date.
3. Required SDKs, workloads, packages, or environment settings may be missing or different.
4. The Output window, with build output selected.
5. Release settings may differ from Debug, so the output intended for distribution should be verified.
6. A dependency on another project, allowing the current project to use its public types and build output.

## Challenge: diagnose a build failure

Create a console project and intentionally remove a closing parenthesis from a method call. Build the project and inspect Error List and Output. Restore the parenthesis, build again, then build Release.

### Example answer

The first build reports a syntax error in the source file. Restoring the parenthesis removes that error. A successful Release build confirms the selected Release configuration built, but testing is still needed to check behavior.

## Chapter checklist

Continue when you can build a project and solution, distinguish Debug and Release, locate build diagnostics, and describe how SDKs and dependencies affect a build.

## Official references

- [Compile and build in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/compiling-and-building-in-visual-studio)
- [Build configurations](https://learn.microsoft.com/en-us/visualstudio/ide/understanding-build-configurations)
- [dotnet build](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-build)
