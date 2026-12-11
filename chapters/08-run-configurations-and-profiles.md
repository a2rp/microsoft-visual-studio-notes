# Chapter 08: Run Configurations and Profiles

## Choose what Visual Studio starts

A solution can contain several projects, but only an executable project can normally start as an application. Right-click the project in Solution Explorer and choose **Set as Startup Project**. The startup project name appears near the run controls.

For a solution that needs several services at once, Visual Studio can support multiple startup projects. Use that only when the applications must run together, such as a web client and a local API.

## Run without debugging or with debugging

- **Start Without Debugging** runs the program without attaching the debugger. In common configurations, Ctrl+F5 starts this mode.
- **Start Debugging** starts the program under the debugger. F5 is a common shortcut.

Both options can build first, depending on project settings. The green Start button's label and target depend on the selected project and run profile.

## Launch profiles

Some project types use launch profiles to define how the application starts. A profile may select a launch target, command-line arguments, environment variables, or a URL. For .NET web projects, profiles are commonly stored in Properties/launchSettings.json. Other project types may use different settings.

Example profile structure:

~~~json
{
  "profiles": {
    "TaskTracker": {
      "commandName": "Project",
      "commandLineArgs": "--sample",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
~~~

This is an illustrative configuration. Do not copy it blindly into a project that uses another launch format. Keep secrets out of launch settings committed to a shared repository.

## Command-line arguments

A program can read command-line arguments. For C#:

~~~csharp
foreach (string argument in args)
{
    Console.WriteLine(argument);
}
~~~

Set arguments in the project debug properties or the active launch profile. Then run the application and confirm that the program receives the expected values.

## Environment variables

An environment variable can change how a process behaves without changing source code. Use development-only values for local testing. Do not store passwords, API keys, or production credentials in source-controlled profiles.

When a profile sets an environment variable, it applies to that launched process and its child processes. The exact mechanism depends on project type and launch configuration.

## Debug and release behavior

Run profiles and build configurations work together but represent different choices:

- The configuration selects build settings such as Debug or Release.
- The profile selects how the application is launched.

A profile may be called Project, IIS Express, or another name depending on the project. Do not assume that selecting Release also changes the launch target.

## Working with web applications

A web project may launch a local development server, choose an HTTP or HTTPS URL, and open a browser. Port settings can be stored in project configuration. If a port is already in use, choose a valid development port or stop the conflicting local service. Do not expose a development server to an untrusted network without understanding its security settings.

## Exercises

1. What is the startup project?
2. How does Start Without Debugging differ from Start Debugging?
3. What kinds of settings can a launch profile contain?
4. Why should secrets not be placed in launchSettings.json in a shared repository?
5. How are build configuration and launch profile different?

### Answers

1. It is the executable project Visual Studio starts when you run or debug the solution.
2. Start Without Debugging runs without the debugger attached; Start Debugging lets you pause and inspect execution.
3. Depending on project type, it can include target, command-line arguments, environment variables, and launch URL.
4. The file may be committed and shared, exposing credentials to everyone with repository access.
5. Build configuration controls how the project is compiled; launch profile controls how the application starts.

## Challenge: run with a sample argument

Create a small console app that prints every command-line argument. Add a run profile or debug property with two sample arguments, start the app, and confirm both values appear. Remove any sensitive test values before committing configuration.

### Example answer

~~~csharp
Console.WriteLine("Argument count: " + args.Length);

foreach (string argument in args)
{
    Console.WriteLine(argument);
}
~~~

With sample arguments such as alpha and beta, the program should print an argument count of 2 followed by those two values.

## Chapter checklist

Continue when you can select a startup project, distinguish the two run modes, configure simple arguments, and keep secrets out of shared launch settings.

## Official references

- [Run and debug .NET projects](https://learn.microsoft.com/en-us/visualstudio/debugger/debugging-in-visual-studio)
- [Launch profiles](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/launch-settings)
- [Set project properties](https://learn.microsoft.com/en-us/visualstudio/ide/property-pages-project-reference)
