# Chapter 17: C# Development Workflow

This chapter focuses on using Visual Studio for C# work. It is not a complete C# language reference; use the linked language tutorials when you need a full explanation of syntax.

## Create a C# project

Install the .NET development workload appropriate for the application type. In Visual Studio, choose **Create a new project**, search for a C# template such as Console App, choose the target framework supported by your environment, and create the project.

The generated project usually includes a C# source file such as Program.cs and a project file ending in .csproj. The project file declares target settings and package references.

## Edit and run a first program

~~~csharp
Console.Write("What is your name? ");
string? name = Console.ReadLine();

if (string.IsNullOrWhiteSpace(name))
{
    Console.WriteLine("Hello, learner!");
}
else
{
    Console.WriteLine("Hello, " + name.Trim() + "!");
}
~~~

Build the project, then run with or without the debugger. Try entering a name, spaces only, and an empty line. Observe how the conditional handles each input.

## Organize code into methods and classes

A method groups a reusable operation. A class can group related data and behavior. Keep each type focused and use clear names.

~~~csharp
public class PriceCalculator
{
    public decimal CalculateTotal(int quantity, decimal unitPrice)
    {
        if (quantity < 0)
        {
            throw new ArgumentOutOfRangeException(nameof(quantity));
        }

        if (unitPrice < 0)
        {
            throw new ArgumentOutOfRangeException(nameof(unitPrice));
        }

        return quantity * unitPrice;
    }
}
~~~

Use IntelliSense to inspect method signatures, Go To Definition to inspect declarations, and tests to verify expected behavior.

## Build configurations and target frameworks

Visual Studio projects can target a particular .NET framework or SDK. Ensure the target is installed and supported by the application environment. Debug and Release configurations may use different compiler options. Build both when validating a release.

Do not change the target framework simply to silence an error. Check project requirements, package support, deployment runtime, and team compatibility first.

## C# editor and debugging workflow

A common workflow is:

1. Edit source code.
2. Save the file.
3. Read editor diagnostics.
4. Build the project.
5. Run a focused test.
6. Set a breakpoint if runtime values are unexpected.
7. Review the diff and commit a focused change.

Visual Studio can show nullable reference warnings, analyzer suggestions, and code-style diagnostics. Resolve warnings that indicate real risks; do not suppress them without understanding the impact.

## Async and application types

C# supports many application styles, including console, web, desktop, services, and cross-platform projects. Each has different startup and deployment behavior. An async method may use Task or Task<T> and should be awaited appropriately. Avoid blocking asynchronous code with .Result or Wait without understanding deadlock and performance risks.

~~~csharp
static async Task<string> ReadTextAsync(string path)
{
    return await File.ReadAllTextAsync(path);
}
~~~

The example reads a file asynchronously. In a real app, handle file errors and validate the path.

## Exercises

1. Which file usually contains the C# project configuration?
2. What does a method help you organize?
3. Why should you test the empty input case in the greeting example?
4. Should you change a target framework just to remove a warning?
5. What should happen to the result of an async operation?

### Answers

1. A project file ending in .csproj.
2. A reusable operation or behavior.
3. Empty or whitespace input exercises a different branch and checks that the program responds safely.
4. No. Check project and deployment requirements before changing the target.
5. Await it or otherwise handle it using the asynchronous API pattern appropriate to the project.

## Challenge: build a small score summary

Create a C# console app that asks for three whole-number scores, validates each input, calculates the average, and prints a label such as Pass or Review. Add tests for the passing threshold and invalid input.

### Example solution sketch

~~~csharp
int[] scores = { 80, 75, 90 };
double average = scores.Average();

string result = average >= 60 ? "Pass" : "Review";
Console.WriteLine("Average: " + average);
Console.WriteLine(result);
~~~

This sketch assumes valid scores. Extend it to collect input safely and decide what score range is allowed. Put the decision rule into a method so it can be tested.

## Chapter checklist

Continue when you can create a C# project, build and run it, use editor diagnostics, and debug or test a small method.

## Official references

- [C# and Visual Studio overview](https://learn.microsoft.com/en-us/visualstudio/get-started/csharp/visual-studio-ide)
- [C# language documentation](https://learn.microsoft.com/en-us/dotnet/csharp/)
- [Create a C# console app](https://learn.microsoft.com/en-us/dotnet/core/tutorials/with-visual-studio)
- [Async programming in C#](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
