# Chapter 26: Terminal, Command Prompt, and CLI

Visual Studio's graphical interface is only one way to build and work with projects. A terminal helps automate repeatable tasks, inspect source control, run tests, and build in CI. Visual Studio includes a developer command prompt that configures environment variables for some native toolchains. The `dotnet` CLI is commonly used with .NET projects and can also be invoked from Visual Studio's integrated terminal.

## Learning goals

- Open an integrated terminal or developer command prompt.
- Use basic `dotnet` commands to inspect, build, test, and run a project.
- Understand current directory and solution/project paths.
- Keep command-line actions reproducible and safe.

## Start in the right directory

In Visual Studio, open the integrated terminal or use the Windows Terminal/PowerShell. Change to the repository root, then inspect the files. Commands operate relative to the current directory, so confirm it before creating, deleting, or building files.

~~~powershell
Get-Location
Get-ChildItem
~~~

Useful .NET CLI commands include:

~~~powershell
dotnet --info
dotnet sln list
dotnet build
dotnet test
dotnet run --project .\src\ExampleApp\ExampleApp.csproj
~~~

The project path above is an example. Replace it with a real path in your repository. `dotnet build` can build a solution or project in the current directory when it can find one. `dotnet test` runs discovered tests; it does not guarantee meaningful coverage. `dotnet run` builds and runs a selected project.

## Developer command prompt

For C++ and other native workflows, Visual Studio may install developer command prompts that configure compiler and SDK paths. Use the prompt matching the installed Visual Studio version and target architecture. A regular PowerShell may not have the same environment variables. If `cl.exe` is not found, check the workload and open the correct developer prompt.

## Scripts and repeatability

Put recurring project commands in documented scripts or use standard build targets. Scripts should fail clearly when a prerequisite is missing and should not embed credentials. Read a command before running it, especially commands that remove directories, rewrite files, or change Git history.

## Exercises

1. Open a terminal at a .NET repository and run `dotnet --info`.
2. List solution projects and build the solution.
3. Run the test suite and note which projects were discovered.
4. Run one app project using an explicit `.csproj` path.
5. Open a developer command prompt and check whether the native compiler is available if you have the C++ workload.

### Exercise answers

1. The command reports SDK/runtime and environment information. Exact versions depend on installed tooling.
2. `dotnet sln list` shows solution projects; `dotnet build` reports build success or compiler errors.
3. `dotnet test` runs tests that the solution/project discovers. Review output to ensure tests actually ran.
4. Substitute the actual app path for the example. The app should start if its dependencies and configuration are valid.
5. In a matching Visual Studio developer prompt, `cl` should display compiler information if the C++ tools are installed; otherwise inspect installed components.

## Challenge: create a repeatable verification script

Create a PowerShell script that restores, builds, and tests a known solution. Stop at the first failure and return a nonzero exit code. Do not use hard-coded personal paths.

### Challenge solution

~~~powershell
$ErrorActionPreference = 'Stop'
$solution = Join-Path $PSScriptRoot 'Example.sln'

if (-not (Test-Path -LiteralPath $solution)) {
    throw "Solution not found: $solution"
}

dotnet restore $solution
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

dotnet build $solution --no-restore
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

dotnet test $solution --no-build
exit $LASTEXITCODE
~~~

Replace `Example.sln` with the solution's real relative path. This example runs restore, build, and test in order, stopping after a failed command. In a PowerShell script, explicitly inspect `$LASTEXITCODE` for native executables such as `dotnet`.

## Chapter checklist

- [ ] I confirm the current directory before running commands.
- [ ] I can build, test, and run a .NET project with the CLI.
- [ ] I know when to use a Visual Studio developer command prompt.
- [ ] I avoid hard-coded personal paths and embedded secrets in scripts.

## Further reading

- [.NET CLI overview](https://learn.microsoft.com/dotnet/core/tools/)
- [dotnet build](https://learn.microsoft.com/dotnet/core/tools/dotnet-build)
- [dotnet test](https://learn.microsoft.com/dotnet/core/tools/dotnet-test)
- [Developer command prompt and PowerShell](https://learn.microsoft.com/visualstudio/ide/reference/command-prompt-powershell)
