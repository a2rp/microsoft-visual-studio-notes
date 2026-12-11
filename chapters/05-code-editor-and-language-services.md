# Chapter 05: Code Editor and Language Services

## The editor is more than a text box

The Visual Studio editor understands the language and project context for supported files. It can color syntax, complete names, show parameter information, find errors, and navigate between definitions and references. These features come from language services and installed components.

A feature may be unavailable when the language workload or SDK is missing, when a file is not included in a project, or when the project has not finished loading.

## Syntax highlighting and diagnostics

Syntax highlighting uses colors to distinguish items such as keywords, strings, comments, and types. Colors are visual help; they do not change how code runs.

Red squiggles commonly indicate errors that prevent compilation or parsing. Other squiggles may be warnings, style suggestions, or analyzer messages. Hover over an underline or open Error List to read details. Fix the underlying issue instead of hiding every diagnostic.

~~~csharp
int quantity = 3;
decimal unitPrice = 12.50m;
decimal total = quantity * unitPrice;

Console.WriteLine(total);
~~~

In C#, a decimal literal used for currency-like arithmetic often uses the m suffix. The type rules belong to C#, not the Visual Studio editor.

## IntelliSense and completion

IntelliSense can suggest members and symbols while you type. Use the arrow keys to select a suggestion and accept it with the displayed key, often Tab or Enter depending on context and settings. Parameter info can show the expected argument types. Quick Info can display documentation for a symbol.

Suggestions are not automatically correct. Read the accepted code and build or test it. Completion may insert a symbol that exists but is not appropriate for your design.

## Quick actions and refactoring

A lightbulb or quick-action menu can offer fixes or refactorings, such as adding a missing import, extracting a method, or renaming a symbol. Review the preview when available. A refactoring changes code structure; verify the behavior with tests and a build.

Rename a symbol with the IDE's rename refactoring rather than a text-only search when you want references to update safely. A plain text search can still be useful when you need to find comments, strings, or documentation.

## Formatting and whitespace

Formatting commands apply language-specific style rules. Configure formatting through editor settings or repository-level configuration when a team needs consistent output. Formatting should not change program behavior, but broad changes make code review harder if mixed with a logic change.

Use spaces and indentation consistently. Do not rely on whitespace style alone to communicate important program structure.

## Comments and code snippets

Comments explain intent or constraints that are not obvious from the code. Avoid comments that simply restate the next line. Code snippets can insert common patterns, but inspect generated content before using it.

~~~csharp
// Keep the discount within the supported business range.
decimal ApplyDiscount(decimal price, decimal rate)
{
    if (rate < 0 || rate > 1)
    {
        throw new ArgumentOutOfRangeException(nameof(rate));
    }

    return price * (1 - rate);
}
~~~

The example's validation is part of application logic; syntax highlighting and completion do not guarantee its correctness.

## Editor navigation

Use Go To Definition to inspect a symbol's implementation or declaration. Find All References shows places that use a symbol. Peek Definition can show code without opening a separate tab. Navigation options depend on language support and project state.

If navigation fails, check that the file belongs to a loaded project and that the solution has finished restoring or indexing.

## Exercises

1. What does syntax highlighting do?
2. Does an IntelliSense suggestion guarantee that the code is correct?
3. How does a symbol-aware rename differ from replacing text?
4. Where can you read a diagnostic's full message?
5. Why should formatting changes be separated from unrelated logic changes in a review?

### Answers

1. It colors language elements to make code easier to read; it does not alter execution.
2. No. The suggestion may be syntactically valid but logically or architecturally wrong.
3. Symbol-aware rename can update references to the selected code symbol, while text replacement may change unrelated strings or comments and miss semantic references.
4. Hover over the diagnostic, use Error List, or inspect build output.
5. Keeping the diff focused makes the behavior change easier to review.

## Challenge: improve a method with editor tools

In a practice C# project, create a method that returns a total from quantity and unit price. Use completion for a type or method, rename one variable with the IDE refactoring, format the file, and build it. Record which editor feature helped with each step.

### Example solution

~~~csharp
decimal CalculateTotal(int itemCount, decimal pricePerItem)
{
    return itemCount * pricePerItem;
}
~~~

A correct result for itemCount 3 and pricePerItem 12.50 is 37.50. You can call the method from a small console program and print the result.

## Chapter checklist

Continue when you can read editor diagnostics, use completion thoughtfully, navigate to definitions, rename a symbol safely, and format code consistently.

## Official references

- [Visual Studio code editor](https://learn.microsoft.com/en-us/visualstudio/ide/writing-code-in-the-code-and-text-editor)
- [IntelliSense in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/using-intellisense)
- [Refactorings in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/refactoring-in-visual-studio)
- [Code style and formatting](https://learn.microsoft.com/en-us/visualstudio/ide/code-styles-and-code-cleanup)
