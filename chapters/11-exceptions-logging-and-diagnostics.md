# Chapter 11: Exceptions, Logging, and Diagnostics

## Exceptions and the debugger

An exception signals that an operation could not continue normally. When an unhandled exception occurs, Visual Studio can pause and show the exception details, source location, and call stack.

~~~csharp
int ParseQuantity(string input)
{
    return int.Parse(input);
}
~~~

Calling this method with text such as "many" throws a format exception. Use the exception helper and call stack to locate the source, then decide whether the input should be validated or the exception should be handled.

## Break when an exception is thrown

Visual Studio's exception settings can control when the debugger breaks. You can often configure it to break when an exception is thrown, not only when it remains unhandled. This helps find where an exception first occurs, especially when code catches it later.

Breaking on every exception can be noisy because frameworks may use exceptions internally. Enable the setting for a specific exception type or investigation, then restore your normal settings.

## Handle expected failures

Catch an exception when the code can recover, add useful context, or convert the failure into a meaningful result. Do not catch everything and silently continue.

~~~csharp
bool TryParseQuantity(string input, out int quantity)
{
    return int.TryParse(input, out quantity) && quantity > 0;
}

string input = "3";
if (TryParseQuantity(input, out int quantity))
{
    Console.WriteLine("Quantity: " + quantity);
}
else
{
    Console.WriteLine("Enter a positive whole number.");
}
~~~

For expected invalid user input, a TryParse pattern can be clearer than throwing and catching an exception for normal control flow.

## Logging versus debugging

The debugger is interactive and useful during development. Logging records information during program execution and can help diagnose issues that occur elsewhere or later.

Good logs include useful context such as operation name, correlation identifier, and safe error details. Avoid logging passwords, access tokens, payment details, or unnecessary personal data. Use structured logging when the application framework supports it.

~~~csharp
try
{
    SaveOrder(order);
}
catch (Exception ex)
{
    logger.LogError(ex, "Could not save order {OrderId}", order.Id);
    throw;
}
~~~

The example logs context and rethrows so a higher layer can decide how to respond. Do not show raw stack traces or database internals to end users.

## Output, diagnostics, and performance tools

The Output window can show build, debug, and diagnostic messages. The Diagnostic Tools window may show events, memory use, and CPU information during debugging, depending on project type and settings.

Use a profiler or diagnostic tool to measure a suspected problem rather than guessing. A slow line is not always the root cause; the code may be waiting on I/O, locks, or a remote service.

## Exception handling principles

- Catch the narrowest exception type you can handle meaningfully.
- Preserve useful context when logging or rethrowing.
- Do not use exceptions for ordinary input checks when a simpler validation method exists.
- Do not leave the application in a partially updated state after failure.
- Add a test for a failure path when it is important to the application.

## Exercises

1. What is an exception?
2. Why might you ask the debugger to break when an exception is thrown?
3. Should every exception be caught and ignored?
4. Name three useful pieces of context for an error log.
5. What is the risk of logging an access token?

### Answers

1. It represents an abnormal condition that interrupts normal execution.
2. It helps locate the original throw site, even if later code catches the exception.
3. No. Ignoring errors can hide failures and leave data or application state incorrect.
4. Examples include operation name, correlation ID, relevant record ID, and exception details.
5. Logs may be retained or shared, allowing someone with access to use the token.

## Challenge: validate user input

Write a console program that asks for a positive whole-number quantity. If the input is invalid, display a helpful message without crashing. Use TryParse and test with both valid and invalid input.

### Example solution

~~~csharp
Console.Write("Enter a positive quantity: ");
string? input = Console.ReadLine();

if (int.TryParse(input, out int quantity) && quantity > 0)
{
    Console.WriteLine("Accepted quantity: " + quantity);
}
else
{
    Console.WriteLine("Please enter a whole number greater than zero.");
}
~~~

Try the values 4, 0, and hello. Only the first should be accepted.

## Chapter checklist

Continue when you can locate an exception's source, choose between validation and exception handling, and write useful logs without exposing secrets.

## Official references

- [Exception settings in the debugger](https://learn.microsoft.com/en-us/visualstudio/debugger/exception-settings-dialog-box)
- [Debug managed code](https://learn.microsoft.com/en-us/visualstudio/debugger/debugging-managed-code)
- [Diagnostic tools in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/profiling/diagnostic-tools)
- [Logging in .NET](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/logging-tracing)
