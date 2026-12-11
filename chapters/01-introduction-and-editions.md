# Chapter 01: Introduction to Visual Studio and Its Editions

## What is Visual Studio?

Visual Studio is an integrated development environment, or IDE, for Windows. It combines a code editor with tools to build, run, debug, test, and publish software. It also includes source-control integration and can be extended with additional tools.

A common development cycle looks like this:

1. Create or open a project.
2. Write and organize code.
3. Build the project and review errors.
4. Run the program.
5. Debug unexpected behavior.
6. Test changes.
7. Share or publish the result.

Visual Studio supports multiple languages and project types. Which tools are available depends on your version, edition, and installed workloads.

## Visual Studio and Visual Studio Code

The names are similar, but the products are different.

| Visual Studio | Visual Studio Code |
| --- | --- |
| Full IDE for Windows | Lightweight, cross-platform code editor |
| Workload-based installer provides language and platform toolsets | Core editor is small; extensions add language and project support |
| Common for .NET, C++, Windows desktop, web, and large solutions | Common for web development, scripting, remote development, and many languages |
| Integrated build, test, and debugging workflows for supported workloads | Features depend on extensions and external tools |

You can install both. This course focuses on the Visual Studio IDE for Windows.

## Editions

Visual Studio has Community, Professional, and Enterprise editions. Features and license terms vary.

- **Community** is a free edition with a broad feature set. Eligibility and permitted use depend on Microsoft's license terms and the situation, such as individual, educational, open-source, or organizational use.
- **Professional** is intended for professional individual and small-team scenarios.
- **Enterprise** includes advanced tools for larger organizations and complex development workflows.

Check the current edition comparison and license terms before choosing an edition for work, school, or a team. The terms can change; this overview is not a substitute for the license agreement.

## IDE, project, and solution

The IDE is the Visual Studio application. A project describes one buildable part of an application, including its files, dependencies, and build settings. A solution organizes one or more related projects.

For example, a task-tracking product might contain a web application project, a class library for shared logic, and a test project. A solution keeps them together while each project has its own purpose.

The solution is a container, not the running program. A small project can be useful by itself; larger applications often use a solution to coordinate several projects.

## Build, run, debug, test, and publish

These words describe different actions:

- **Build** compiles or prepares project files and dependencies. A successful build means the configured build steps completed.
- **Run** starts the program.
- **Debug** pauses a running program so you can inspect what it is doing.
- **Test** runs checks that verify expected behavior.
- **Publish or deploy** prepares and distributes the application to another machine, server, or cloud service.

A successful build does not prove that the program is logically correct. For example, code can compile while calculating a discount incorrectly. Tests and debugging help catch those problems.

## Create a first console project

After installing Visual Studio with a workload for your chosen language:

1. Open Visual Studio and choose **Create a new project**.
2. Search for **Console App** and select the template for a language such as C#.
3. Give the project a clear name, for example FirstVisualStudioApp.
4. Choose a location you can find and select **Create**.
5. Open the main source file. In a C# console template it may be named Program.cs.
6. Add this small example:

~~~csharp
Console.WriteLine("Hello from Visual Studio!");

string learnerName = "Sam";
Console.WriteLine("Welcome, " + learnerName + "!");
~~~

7. Choose **Build > Build Solution** and review the result.
8. Press **Ctrl+F5** to run without debugging, or **F5** to start with the debugger.

Expected output:

~~~text
Hello from Visual Studio!
Welcome, Sam!
~~~

A template may include extra code or use a different language version. Read the generated file before replacing it. This example is C#; C++ and other languages use different syntax.

## A quick IDE orientation

- **Solution Explorer** shows the solution and its files.
- **Editor** is where you read and modify source code.
- **Error List** shows errors, warnings, and messages.
- **Output** shows details from build and other operations.
- **Menus and toolbars** expose common commands.
- **Start controls** run or debug the selected project.

Later chapters explore these windows with hands-on tasks. Visual Studio also has search for finding commands, files, and symbols; exact shortcuts can differ by version and settings.

## Common beginner misunderstandings

- Installing the IDE does not install every possible language tool. Select workloads for the project you want, and add others later when needed.
- A build checks whether the project can be built; it does not guarantee correct behavior.
- Visual Studio and Visual Studio Code are separate products.
- Editions can have different features and license rules. Verify the current terms.
- A project and a solution are related but not identical: a solution can contain multiple projects.

## Exercises

1. What does IDE stand for, and what does an IDE help you do?
2. Name three Visual Studio tasks besides editing code.
3. How is a project different from a solution?
4. What does a successful build tell you? What does it not prove?
5. Which application does this course cover?
6. What should you verify before choosing an edition for organizational use?

### Answers

1. IDE means integrated development environment. It combines tools for editing, building, running, debugging, testing, and sharing software.
2. Examples: compile a project, debug a program, run tests, manage Git changes, or publish an application.
3. A project is one buildable application component. A solution organizes one or more related projects.
4. It tells you the configured build steps succeeded. It does not prove the program's logic is correct or that all tests pass.
5. The Visual Studio IDE for Windows.
6. Review the current Microsoft edition comparison and license terms for that use.

## Challenge: change and verify the greeting

Create the console project, change the learner name to your own, build it, and run it. Then describe one kind of bug that could remain even though the build succeeds.

### Example answer

The build might succeed even if the program displays the wrong greeting or calculates a value incorrectly. The compiler checks language and build rules; a test or manual check is needed to verify intended behavior.

## Chapter checklist

Continue when you can distinguish Visual Studio from Visual Studio Code, explain project versus solution, and describe the difference between building, running, debugging, testing, and publishing.

## Official references

- [What is Visual Studio?](https://learn.microsoft.com/en-us/visualstudio/get-started/visual-studio-ide)
- [Visual Studio editions and features](https://visualstudio.microsoft.com/vs/compare/)
- [Install Visual Studio and choose workloads](https://learn.microsoft.com/en-us/visualstudio/install/install-visual-studio)
- [Tour the Visual Studio IDE](https://learn.microsoft.com/en-us/visualstudio/ide/quickstart-ide-orientation)
- [Projects and solutions](https://learn.microsoft.com/en-us/visualstudio/get-started/tutorial-projects-solutions)
