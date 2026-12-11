# Chapter 09: Debugging, Breakpoints, and Stepping

## What debugging helps you discover

Debugging lets you pause a running program and inspect its state. It is useful when the program builds but its behavior is unexpected. A debugger helps answer questions such as:

- Which line ran?
- What values did the variables contain?
- Which branch did the program take?
- Which method called this code?

A debugger shows what the program did. You still need to reason about whether that behavior is correct.

## Set and manage a breakpoint

A breakpoint pauses execution when the program reaches a line. In the editor, click in the left margin beside an executable line or use the breakpoint command. A filled marker indicates an enabled breakpoint.

~~~csharp
decimal CalculateTotal(int quantity, decimal unitPrice)
{
    decimal total = quantity * unitPrice; // Set a breakpoint here
    return total;
}
~~~

Start debugging with F5. When execution pauses, Visual Studio highlights the current statement. The line has not necessarily executed yet; inspect the current instruction carefully.

Breakpoints on comments, declarations, or lines that do not generate executable instructions may not bind as expected. Place the breakpoint on a line that runs.

## Step through code

Common stepping actions include:

- **Step Over** runs the current line and pauses at the next line in the current method.
- **Step Into** enters a method call so you can inspect its body.
- **Step Out** finishes the current method and returns to its caller.
- **Continue** resumes execution until another breakpoint or the program ends.

Keyboard shortcuts are commonly F10 for Step Over, F11 for Step Into, and Shift+F11 for Step Out. Check the current keyboard shortcut reference because mappings can differ.

Use Step Into when you need to inspect a method. Use Step Over when the method is trusted and you want to continue through the caller. Avoid stepping through framework internals unless that is the problem you are diagnosing.

## Conditional breakpoints and hit counts

A conditional breakpoint pauses only when a condition is true. For example, pause when quantity is greater than 100. A hit count can pause on the first, nth, or a repeated visit to a line.

Conditions should be valid expressions for the language and current scope. If they are incorrect, the debugger may show an error or never pause.

## Logpoints and tracepoints

Some debugger versions support breakpoints that log a message and continue without pausing. These can help observe repeated behavior while minimizing interruption. Do not log passwords, tokens, private data, or high-volume output that could harm performance.

## Reproduce and isolate

A useful debugging loop:

1. Reproduce the problem with known input.
2. Set a breakpoint before the suspected logic.
3. Start debugging.
4. Inspect the input values and control flow.
5. Step through a small section.
6. Identify the first point where actual behavior differs from expected behavior.
7. Fix the cause and add a test if possible.

Avoid changing many lines while paused and then forgetting which version produced the observed state. Restart after substantial code changes unless Hot Reload behavior is understood.

## Example: find a calculation bug

Suppose the expected total for 3 items at 12.50 each is 37.50, but the program returns 15.50.

~~~csharp
decimal CalculateTotal(int quantity, decimal unitPrice)
{
    decimal total = quantity + unitPrice; // Bug: addition instead of multiplication
    return total;
}
~~~

Set a breakpoint on the calculation line. Inspect quantity and unitPrice. You can see that the method adds values. Replace the operator with multiplication and rerun the test.

## Exercises

1. What happens when execution reaches an enabled breakpoint?
2. When should you use Step Into?
3. What is the difference between Step Over and Step Out?
4. What does a conditional breakpoint do?
5. Why should you avoid logging sensitive data in a tracepoint?

### Answers

1. The debugger pauses before or at the selected executable statement so you can inspect the program.
2. Use it when you need to enter a called method and inspect its implementation.
3. Step Over executes the current line without entering a call. Step Out runs until the current method returns.
4. It pauses only when its specified condition is satisfied.
5. Diagnostic output can be stored or shared and may expose credentials or personal information.

## Challenge: debug an off-by-one error

Create a loop intended to print numbers 1 through 5, but make the condition stop at 4. Add a breakpoint inside the loop, inspect the counter, and correct the condition.

### Example solution

~~~csharp
for (int number = 1; number <= 5; number++)
{
    Console.WriteLine(number);
}
~~~

The loop condition uses <= 5 so the final iteration prints 5. A test could verify the first and last values or the number of output lines.

## Chapter checklist

Continue when you can set and remove a breakpoint, run under the debugger, step through a method, and use a breakpoint to find the first incorrect value or branch.

## Official references

- [First look at the debugger](https://learn.microsoft.com/en-us/visualstudio/debugger/debugger-feature-tour)
- [Use breakpoints](https://learn.microsoft.com/en-us/visualstudio/debugger/using-breakpoints)
- [Step through code](https://learn.microsoft.com/en-us/visualstudio/debugger/navigating-through-code-with-the-debugger)
- [Keyboard shortcuts](https://learn.microsoft.com/en-us/visualstudio/ide/default-keyboard-shortcuts-in-visual-studio)
