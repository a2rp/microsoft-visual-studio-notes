# Chapter 04: Projects, Solutions, and Templates

## Project and solution recap

A project contains the files and settings needed to build one component. A solution groups related projects. A project file describes its target framework, dependencies, build settings, and source files. The exact project format depends on the language and platform.

A small console application may need only one project. A larger application might include:

- A web project that accepts requests.
- A class library containing business rules.
- A test project that checks those rules.

The solution makes it possible to open, build, and test those related parts together.

## Create a project from a template

Templates provide starter files and settings for a project type.

1. Choose **File > New > Project** or select **Create a new project** from the start window.
2. Search by project type or language, such as Console App or Class Library.
3. Review the language, platform, and project-type labels.
4. Select the right template and choose **Next**.
5. Enter the project name and location.
6. Choose whether to place the project in a new solution or an existing solution.
7. Review any framework or template options and select **Create**.

The available templates depend on installed workloads and SDKs. If a template is absent, first check the installer and project filters.

## Naming and location

Use a clear project name such as Inventory.Core or Inventory.Tests. Avoid spaces and unusual punctuation in identifiers that may become namespaces or package names. Store projects in a stable development folder rather than Downloads or a temporary directory.

The solution name can match the main application or describe the whole product. A folder structure could look like this:

~~~text
InventoryApp/
  InventoryApp.sln
  src/
    Inventory.Web/
    Inventory.Core/
  tests/
    Inventory.Core.Tests/
~~~

The exact structure is a team convention. Keep it consistent and make sure all project files are included in source control.

## Add a project to a solution

In Solution Explorer, use the solution context menu to add a new project or an existing project. For example, add a class library named Inventory.Core and a test project named Inventory.Core.Tests.

A project reference tells one project to use another project's output. Add references through the IDE or project configuration rather than manually copying compiled files. A reference can introduce build ordering and dependency rules.

## Startup project and multiple projects

A solution can contain multiple projects, but Visual Studio needs to know which one to start when you run or debug. Set the startup project from the context menu or solution properties.

A web application may start a web server; a class library cannot normally run by itself. A test project is run by a test runner. Choose the right startup target for the task.

## Framework and template options

Project creation dialogs may ask for a target framework, authentication option, container support, or other settings. These choices affect generated code and dependencies. Check what each option means before selecting it. You can usually change some project properties later, but not every change is a simple toggle.

A target framework is not the same thing as the Visual Studio version. Confirm that the required SDK is installed and supported by your project and deployment environment.

## Solution folders

Solution folders organize projects in Solution Explorer. They are virtual organization inside the solution and do not always correspond to physical folders on disk. Use physical directories as well when the source layout itself needs organization.

## Exercises

1. Explain the difference between a project and a solution.
2. What is a project template?
3. Why might a class library not be a valid startup project?
4. What does a project reference do?
5. What should you check if the template from a tutorial is missing?
6. Are solution folders always real folders on disk?

### Answers

1. A project describes one buildable component; a solution organizes one or more related projects.
2. It creates a starter structure with files and settings for a common kind of application.
3. A class library is usually built for another project to use and has no executable entry point.
4. It declares that one project depends on another project's output or public API.
5. Check installed workloads, SDKs, and the language/platform/project-type filters.
6. No. Solution folders can be virtual organization in the IDE.

## Challenge: organize a small solution

Create a solution called ReadingTracker with a console app named ReadingTracker.App and a class library named ReadingTracker.Core. Add a project reference from the app to the library. Set the console app as the startup project and build the solution.

### Example answer

The solution contains two projects. The app project is the startup project and references the core library. Building the solution builds the dependency in the appropriate order. The exact menu labels can differ slightly by Visual Studio version.

## Chapter checklist

Continue when you can create a project from a template, add projects to a solution, add a project reference, and choose a startup project.

## Official references

- [Introduction to projects and solutions](https://learn.microsoft.com/en-us/visualstudio/get-started/tutorial-projects-solutions)
- [Create a new project in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/create-new-project)
- [Project and solution properties](https://learn.microsoft.com/en-us/visualstudio/ide/solutions-and-projects-in-visual-studio)
