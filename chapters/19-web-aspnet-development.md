# Chapter 19: Web Development with ASP.NET

This chapter shows how Visual Studio helps you build, run, test, and debug web applications with ASP.NET Core. The exact template names and screens can change between Visual Studio releases, but the basic workflow remains: create a project, run it locally, inspect requests, and iterate.

## Learning goals

After this chapter, you should be able to:

- Choose a web project template that fits a small learning project.
- Explain the roles of the browser, web server, route, endpoint, and response.
- Create and run an ASP.NET Core app from Visual Studio.
- Add a simple API endpoint and test it locally.
- Use launch profiles, breakpoints, and logs while debugging.
- Recognize common setup mistakes without committing secrets.

## Before you begin

Install Visual Studio with the ASP.NET and web development workload. You will also need a supported .NET SDK. Visual Studio normally installs or detects compatible SDKs, but check the current Microsoft support and installation documentation if a project reports that its target framework is missing.

A web app has a server process and one or more clients. While developing locally, Visual Studio starts the server on a local address such as `https://localhost:7001`. The browser sends an HTTP request; the server runs code and returns a response. The exact port is assigned by the app's launch profile and may differ on your computer.

## Create a starter project

1. In Visual Studio, choose **Create a new project**.
2. Search for an ASP.NET Core template. For a small API exercise, choose an ASP.NET Core Web API template. For a page-based app, choose an appropriate Razor Pages or MVC template.
3. Name the project `ReadingListApi` and choose a location.
4. Select a target framework supported by your installed Visual Studio and SDK. Keep optional authentication off for this first local exercise.
5. Create the project and wait for package restore and initial build to finish.
6. Press the run button for the HTTPS profile. Accept the local development certificate prompt only when you understand it is for local development on your own machine.

The project template may generate sample endpoints, OpenAPI support, or other starter files. Read the generated code instead of assuming every release uses identical defaults.

## Understand the request path

A minimal API maps an HTTP method and URL path to a handler. For example, a GET request to `/api/books` can return a list of books. The browser or API client sends the request; ASP.NET Core selects the matching endpoint; the handler creates a response; the client displays the returned status and data.

Add a small endpoint to the app's startup file. In current minimal hosting templates this is commonly `Program.cs`; if your selected template uses controllers or another startup pattern, adapt the idea to that template.

~~~csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var books = new[]
{
    new { Id = 1, Title = "The Little Prince" },
    new { Id = 2, Title = "A Wizard of Earthsea" }
};

app.MapGet("/api/books", () => Results.Ok(books));
app.MapGet("/api/books/{id:int}", (int id) =>
{
    var book = books.FirstOrDefault(item => item.Id == id);
    return book is null ? Results.NotFound() : Results.Ok(book);
});

app.Run();
~~~

If the template already contains a `builder` or `app` declaration, do not paste a second copy. Add only the `books` data and endpoint mappings before `app.Run()`.

The first endpoint returns status 200 and JSON data. The second returns one matching book or status 404. The `int` route constraint means a non-integer value does not match this route. This example keeps data in memory; restarting the app resets it, so it is not a database.

## Test the endpoint

Run the app and note the exact local HTTPS URL shown by Visual Studio or the browser. Visit the path `/api/books`. Then visit `/api/books/1` and `/api/books/999`. You should see a list, one book, and a not-found response respectively. Some templates expose an OpenAPI page or integrate an API testing interface; use it when available, but the endpoint itself does not depend on that interface.

You can also use PowerShell to send a request, replacing the port with your app's actual port:

~~~powershell
Invoke-RestMethod -Uri 'https://localhost:7001/api/books'
~~~

If certificate validation prevents a local request, check the development certificate setup and the exact URL. Do not disable TLS validation as a general fix and never copy insecure test settings into production.

## Add validation and a create endpoint

An API should reject invalid input clearly. This small example accepts a title and returns the created item. The list is still in memory, and this minimal sample does not yet include persistence, authentication, or a database.

~~~csharp
app.MapPost("/api/books", (CreateBookRequest request) =>
{
    if (string.IsNullOrWhiteSpace(request.Title))
    {
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["title"] = ["Title is required."]
        });
    }

    return Results.Created("/api/books/3", new { Id = 3, request.Title });
});

record CreateBookRequest(string Title);
~~~

This illustrates a validation response and a `201 Created` response. A real app should generate a unique ID, store the record, and return a URL that points to the actual newly created resource. For larger applications, use the validation patterns recommended by the framework and your chosen API design.

## Debug a web request in Visual Studio

1. Put a breakpoint inside the endpoint handler.
2. Start the project with the debugger.
3. Send the request from a browser or API client.
4. When Visual Studio pauses, inspect `id`, `book`, and the call stack.
5. Step over the lookup, then continue execution.
6. Inspect the response status and body in the client.

A browser refresh creates another request. A breakpoint may therefore be hit more than once. Check the request path and method when the debugger stops.

## Configuration and launch profiles

The project typically has one or more launch profiles that select a URL, environment, and launch behavior. The development environment is useful for local diagnostics. Do not treat a local profile as production configuration. Keep credentials out of source files; use supported local secret storage for development secrets and an appropriate secret store in deployed environments.

Configuration can come from several providers, and later providers may override earlier ones. When a value surprises you, inspect the environment name, launch profile, user secrets, and environment variables before changing code.

## Common problems

- **Template missing:** install or modify Visual Studio and add the ASP.NET and web development workload; confirm a compatible SDK is installed.
- **Target framework unavailable:** install the SDK or retarget to a framework supported by the installed tools.
- **Port already in use:** stop the other process or select another available development port.
- **404 response:** check the HTTP method, exact route, route constraints, and whether the current app instance is the one receiving the request.
- **HTTPS warning:** verify the local development certificate and URL; avoid turning off security checks as a permanent workaround.
- **Changes do not appear:** confirm the project rebuilt, the intended startup project is selected, and the browser request reaches the expected process.
- **API request gives 500:** inspect the exception in Visual Studio's debugger and Output window; return safe error details to clients rather than exposing stack traces in production.

## Exercises

1. Run the starter app and write down the exact local URL and port that Visual Studio selected.
2. Call `/api/books`, `/api/books/1`, and `/api/books/999`. Record each status and response shape.
3. Add a third book to the in-memory data and verify the list updates.
4. Put a breakpoint in the single-book handler. Request `/api/books/2` and inspect the route value.
5. Change the route to `/api/library/books` and update your test URL. Confirm the old path no longer maps to the endpoint.
6. Add a test for a blank title to the create endpoint and observe the validation response.

### Exercise answers

1. The URL and port vary by machine and launch profile. Copy the values shown by your running app; do not assume the example port is yours.
2. The collection route returns a success response with a JSON array; ID 1 returns one JSON object; ID 999 returns not found.
3. Add another item to the `books` array, rebuild or restart, and request `/api/books` again.
4. The handler receives `2` as its integer route value. The debugger shows whether the matching object was found.
5. Requests to `/api/library/books` match after updating the route mapping; `/api/books` no longer matches that mapping.
6. A whitespace-only title should produce a validation error response instead of a created response.

## Challenge: add a category filter

Add a query-string filter so `/api/books?title=wizard` returns only titles containing `wizard`, ignoring letter case. Keep the existing no-filter behavior and return an empty array when nothing matches.

### Challenge solution

Use a request parameter that ASP.NET Core binds from the query string. One possible implementation is:

~~~csharp
app.MapGet("/api/books", (string? title) =>
{
    var matches = string.IsNullOrWhiteSpace(title)
        ? books
        : books.Where(book => book.Title.Contains(
            title, StringComparison.OrdinalIgnoreCase));

    return Results.Ok(matches);
});
~~~

The sample's anonymous array and filtered sequence have slightly different concrete types, which may require declaring the data as a named record list before using this exact code. A clearer version is to define `record Book(int Id, string Title);`, create a `List<Book>`, and then filter that list. Test no query, a matching query, a mixed-case query, and a query with no matches.

## Chapter checklist

- [ ] I can explain a local HTTP request and response.
- [ ] I can create and run an ASP.NET Core project in Visual Studio.
- [ ] I can test endpoints and debug a request.
- [ ] I know that in-memory sample data is not durable storage.
- [ ] I keep secrets out of committed configuration and avoid unsafe TLS workarounds.

## Further reading

- [ASP.NET Core documentation](https://learn.microsoft.com/aspnet/core/)
- [Create an ASP.NET Core web app in Visual Studio](https://learn.microsoft.com/visualstudio/ide/quickstart-aspnet-core)
- [Create a web API with ASP.NET Core](https://learn.microsoft.com/aspnet/core/tutorials/first-web-api)
- [Visual Studio IDE documentation](https://learn.microsoft.com/visualstudio/ide/)
