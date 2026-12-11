# Chapter 33: Capstone — Build a Task Tracker

This capstone brings together Visual Studio fundamentals: project setup, editing, debugging, testing, Git, and publishing. Build a small task tracker as a console app first, then optionally add a web or desktop interface. Keeping the first version small makes each learning objective clear.

## Requirements

The app should let a user:

- Add a task with a non-empty title.
- List all tasks with an ID and completion state.
- Mark a task complete by ID.
- Show a helpful message for invalid input or unknown IDs.
- Preserve task data only for the current run in the starter version.

Persistence, authentication, and a graphical interface are optional extensions, not required for the first milestone.

## Create the project in Visual Studio

1. Create a new C# Console App project named `TaskTracker`.
2. Choose a supported .NET target installed on your machine.
3. Build and run the untouched template once.
4. Add a test project to the solution and reference the application project.
5. Initialize Git or use the repository's existing Git integration.

For a beginner implementation, put the task model and task operations into a small class or service rather than writing the whole application in `Main`.

## Starter model

~~~csharp
public sealed class TaskItem
{
    public int Id { get; init; }
    public required string Title { get; init; }
    public bool IsComplete { get; set; }
}
~~~

The `required` keyword needs a compatible C# version. On older targets, use a constructor to ensure the title is supplied. IDs should be assigned by the service and remain unique during the application's run.

A simple service can own the collection and operations:

~~~csharp
public sealed class TaskService
{
    private readonly List<TaskItem> _items = [];
    private int _nextId = 1;

    public IReadOnlyList<TaskItem> GetAll() => _items;

    public TaskItem Add(string title)
    {
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("A title is required.", nameof(title));

        var item = new TaskItem { Id = _nextId++, Title = title.Trim() };
        _items.Add(item);
        return item;
    }

    public bool Complete(int id)
    {
        var item = _items.FirstOrDefault(task => task.Id == id);
        if (item is null)
            return false;

        item.IsComplete = true;
        return true;
    }
}
~~~

This in-memory service is intentionally simple. For a larger app, consider encapsulating mutable objects so callers cannot change state unexpectedly, and use a persistent data store when tasks must survive a restart.

## Console interaction

Create a loop that prints menu options, reads user input, validates the selected command, and calls the service. Keep parsing separate from business operations. `int.TryParse` is appropriate for IDs because invalid text should produce a friendly message instead of an unhandled exception.

Pseudocode:

~~~text
create TaskService
repeat until user chooses Quit
    display menu
    read choice
    if choice is Add:
        read title
        call Add and show result
    else if choice is List:
        print all tasks
    else if choice is Complete:
        parse ID
        call Complete and report success or not found
    else:
        show a helpful message
~~~

Build after each small piece. Run with the debugger, set breakpoints in `Add` and `Complete`, and inspect the list after each operation.

## Add meaningful tests

Test the service independently from console input. Example xUnit-style tests require an xUnit test project and package references created using the current Visual Studio template or NuGet guidance.

~~~csharp
[Fact]
public void Add_trims_title_and_assigns_an_id()
{
    var service = new TaskService();

    var item = service.Add("  Read a chapter  ");

    Assert.Equal(1, item.Id);
    Assert.Equal("Read a chapter", item.Title);
    Assert.False(item.IsComplete);
}

[Fact]
public void Complete_returns_false_for_unknown_id()
{
    var service = new TaskService();

    Assert.False(service.Complete(99));
}
~~~

Also test a blank title, completing a known item, and assigning distinct IDs to multiple tasks. Avoid testing only implementation details; assert observable behavior.

## Git workflow

Commit in small meaningful steps: project scaffold, task model/service, console interaction, tests, documentation. Before each commit, inspect the diff and ensure no generated secrets, local databases, or personal files are included. Use a clear message such as `Add task completion behavior`.

## Debugging checklist

- If a task does not appear, inspect the collection after `Add`.
- If the wrong task completes, inspect parsed ID and selected item.
- If invalid input crashes, identify the parse path and use `TryParse` or validation.
- If tests do not appear in Test Explorer, build the test project and check test adapter/framework compatibility.

## Exercises

1. Implement the menu using the service. Keep the app running until Quit is selected.
2. Add a command that lists only incomplete tasks.
3. Add a test that rejects a whitespace-only title.
4. Add a test proving IDs are unique across three tasks.
5. Use a breakpoint to trace the completion of one task.
6. Review the Git diff and make one commit per logical feature.

### Exercise answers

1. Use a loop with a clearly handled quit command. Parse menu input and show a fallback for unknown values.
2. Filter tasks where `IsComplete` is false and print the result; keep the service's full list intact.
3. Call `Add` with whitespace and assert the documented exception or validation result.
4. Add three tasks and assert their IDs differ and are assigned in the expected order.
5. Inspect the requested ID, found item, and changed completion flag in the debugger.
6. Each commit should represent one coherent change and exclude unrelated generated files or secrets.

## Challenge: persist tasks safely

Add JSON file persistence so tasks load at startup and save after changes. Handle a missing file as an empty list, use a predictable app data location, and report invalid/corrupt data without crashing or overwriting it silently. Add tests for serialization and recovery behavior.

### Challenge solution outline

Create a persistence component separate from `TaskService`. Use the platform's application data directory rather than the repository root or a hard-coded personal path. Write through a temporary file and replace the target safely where supported, handle I/O and JSON exceptions, and preserve a corrupt file for diagnosis instead of immediately replacing it. Test missing file, valid round-trip, malformed JSON, and access failure. Do not store secrets in the task file.

## Final review

Before calling the project complete, verify:

- The solution builds from a clean checkout.
- Tests run and cover valid, invalid, and boundary behavior.
- The console gives understandable feedback.
- Git status contains only intended files.
- README explains prerequisites and how to run/test the app.
- Any optional persistence or UI is documented honestly.

## Further reading

- [Create a .NET console application in Visual Studio](https://learn.microsoft.com/dotnet/core/tutorials/with-visual-studio)
- [Unit testing in .NET](https://learn.microsoft.com/dotnet/core/testing/)
- [Visual Studio Git experience](https://learn.microsoft.com/visualstudio/version-control/git-with-visual-studio)
