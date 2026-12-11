# Chapter 06: Navigation, Search, and Productivity

## Search commands before memorizing menus

Visual Studio has search features for commands, settings, and code. Feature search helps locate an IDE command such as **Build Solution** or **Open Terminal**. Code search can find files, types, methods, or other symbols. Exact shortcuts vary by version and keymap; use the search box or the Keyboard Shortcuts settings if a shortcut differs.

Search is especially useful when you know what you want to do but not which menu contains it.

## Find in files

Use Find in Files to search across the current document, project, solution, or a chosen folder. You can limit the search to file types or directories. Start with a narrow scope to avoid unrelated results.

Use Replace in Files carefully:

1. Choose the correct search scope.
2. Preview or inspect matches.
3. Replace a small sample first if the scope is broad.
4. Review the diff and build or test.

A text replacement is not the same as a language-aware rename. Use a rename refactoring for code symbols when available.

## Go To All and symbol navigation

Go To All searches for files, types, members, and other code symbols in the solution. Go To Definition opens the declaration or implementation. Find All References finds usages. These tools use language services, so results improve when the solution is loaded and dependencies are restored.

For example, to inspect a method named CalculateTotal, search for the method, open its definition, then use Find All References to see its callers.

## Bookmarks and navigation history

Bookmarks mark lines you want to revisit. They are useful when moving between several files during a debugging or review task. Navigation history can take you back to earlier editor locations.

Do not use bookmarks as a substitute for writing down important project decisions. They are local workflow aids and may not be shared with teammates.

## Task List and TODO comments

The Task List can surface comments such as TODO or HACK, depending on settings and language support. These comments are not tracked work items by themselves. For team tasks, use the team's issue tracker and link the work appropriately.

~~~csharp
// TODO: Add input validation after the API contract is agreed.
void SaveRecord()
{
    // Implementation goes here.
}
~~~

A comment should identify a real follow-up and, where helpful, explain its context.

## Keyboard shortcuts and command discovery

Learn a few shortcuts you use daily, such as saving, building, searching, and starting debugging. Avoid trying to memorize the entire shortcut list. The IDE lets you inspect or change keyboard mappings; a customized mapping may differ from documentation examples.

The command search can be quicker than navigating nested menus. If you cannot find a command, search for its name and inspect the available results.

## Productivity habits

- Keep related files grouped in projects and namespaces.
- Use tabs and split views to compare related code.
- Search the solution before introducing a duplicate helper.
- Use symbol navigation before changing a method used in many places.
- Make focused edits and review the changes before committing.
- Use formatting and code cleanup consistently.

## Exercises

1. What is the difference between feature search and code search?
2. When should you use a symbol-aware rename instead of Replace in Files?
3. What should you check before using Replace in Files across a solution?
4. How can Find All References help before changing a method?
5. Are TODO comments the same as issue-tracker tasks?

### Answers

1. Feature search finds IDE commands and settings. Code search finds files and code symbols.
2. Use symbol-aware rename when changing the name of a code element and its references.
3. Check the search scope, preview matches, test a small sample, and review the resulting diff.
4. It shows callers and usages that may be affected by the change.
5. No. A TODO is a source comment; a team issue tracker is the shared place for assigned and prioritized work.

## Challenge: trace a code path

In a sample project, search for the entry point, navigate to a method it calls, and find all references to that method. Set a bookmark on one relevant caller. Write down the sequence of files you visited and remove the bookmark when finished.

### Example answer

I found the application entry point, navigated to CalculateTotal, used Find All References to locate the caller in the checkout flow, and bookmarked that call while reviewing it. The bookmark helped me return to the line but did not change the source.

## Chapter checklist

Continue when you can find commands and symbols, search within a controlled scope, inspect references before changing code, and explain why text replacement can be risky.

## Official references

- [Visual Studio keyboard shortcuts](https://learn.microsoft.com/en-us/visualstudio/ide/default-keyboard-shortcuts-in-visual-studio)
- [Search code and features in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/go-to)
- [Find and replace text](https://learn.microsoft.com/en-us/visualstudio/ide/finding-and-replacing-text)
- [Code navigation](https://learn.microsoft.com/en-us/visualstudio/ide/navigating-code)
