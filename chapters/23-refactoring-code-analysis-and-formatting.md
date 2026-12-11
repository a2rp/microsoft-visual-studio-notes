# Chapter 23: Refactoring, Code Analysis, and Formatting

Refactoring improves the internal structure of code while preserving its externally observable behavior. Visual Studio offers code actions, rename, extract-method, formatting, analyzers, and navigation tools that can help. These tools reduce repetitive edits, but you remain responsible for reviewing the resulting diff and running relevant tests.

## Learning goals

- Tell refactoring apart from adding a feature or fixing behavior.
- Use safe rename and extract-method operations.
- Format code consistently and interpret analyzer suggestions.
- Use tests and source control to reduce refactoring risk.

## A safe refactoring loop

1. Make sure the project builds and relevant tests pass.
2. Save or commit a clean baseline.
3. Choose one small structural improvement.
4. Use a refactoring command such as Rename or Extract Method.
5. Review all changed files and the diff.
6. Build and run tests again.

A rename refactoring can update symbol references across a solution. Plain text replace may also change comments, unrelated identifiers, or strings, so use symbol-aware rename when changing code symbols.

## Example: extract a method

Suppose a method calculates a discounted price and also formats it for display. Separate calculation from presentation so each responsibility can be reused and tested.

~~~csharp
static decimal ApplyDiscount(decimal price, decimal discountRate)
{
    if (price < 0m)
        throw new ArgumentOutOfRangeException(nameof(price));

    if (discountRate is < 0m or > 1m)
        throw new ArgumentOutOfRangeException(nameof(discountRate));

    return price * (1m - discountRate);
}

static string FormatPrice(decimal price) => price.ToString("C");
~~~

The caller now decides when to calculate and when to format. Currency formatting depends on the current culture unless an explicit culture is provided. In business applications, make that choice deliberate.

## Formatting and analyzers

Use the repository's formatting conventions and `.editorconfig` when available. A formatter can fix whitespace and layout, but formatting does not prove correctness. Static analyzers identify patterns that may be risky or inconsistent. Read the rule and understand the context before applying a suggestion; suppress a rule only with a clear reason and narrow scope.

Visual Studio can show lightbulb suggestions when the caret is on a supported construct. Apply an action, inspect the changed code, and undo if the transformation is not what you intended. For a large change, use preview or inspect the Git diff before accepting it.

## Rename and code navigation

Use Rename on a symbol to change its name and update references. Preview changes when offered. After renaming public APIs or serialized properties, consider compatibility implications: names may be used by reflection, JSON contracts, databases, or other projects.

## Common problems

- **Refactor changes behavior:** restore the previous change, make a smaller edit, and add a focused test first.
- **Rename misses dynamic references:** search for string-based/reflection use and update it intentionally.
- **Analyzer creates noisy changes:** apply one rule at a time and align repository-wide configuration.
- **Format changed unrelated files:** limit formatting to intended files and inspect the diff.
- **Build passes but behavior differs:** run unit and integration tests and manually check affected workflows.

## Exercises

1. Select a repeated code block and extract it into a method. Compare before and after behavior.
2. Rename a local variable and a public method with the IDE's Rename action. Inspect which references changed.
3. Run a code formatter on one file and inspect the diff.
4. Enable or inspect one analyzer warning, read its explanation, and decide whether to fix or document it.
5. Add a unit test before refactoring a calculation method, then rerun it afterward.

### Exercise answers

1. The extracted method should produce the same result for existing inputs. A test or caller comparison can verify that.
2. Symbol-aware rename changes references the IDE can resolve; dynamic string references may need manual updates.
3. The intended file may show whitespace or layout changes. Unexpected unrelated edits should be reverted or scoped more carefully.
4. The right action depends on the rule and code. Fix a real issue; suppress only when the case is intentional and document the reason.
5. Passing the same test before and after supports behavior preservation for that tested case, but more tests may be needed for edge cases.

## Challenge: simplify a validation method

Find a method with repeated validation or nested conditions. Add tests for normal, boundary, and invalid inputs. Refactor it into small named methods or early returns. Keep behavior unchanged and review the final diff.

### Challenge solution outline

Use a test-first approach, make one structural change at a time, and keep error types/messages stable if callers depend on them. Run tests after every change. A clean diff should show how responsibilities became clearer without introducing unrelated formatting or feature changes.

## Chapter checklist

- [ ] I use symbol-aware rename for code identifiers.
- [ ] I inspect refactoring diffs and analyzer actions.
- [ ] I use tests to verify behavior before and after a refactor.
- [ ] I keep formatting and behavior changes clearly reviewable.

## Further reading

- [Refactoring and code fixes in Visual Studio](https://learn.microsoft.com/visualstudio/ide/refactoring-in-visual-studio)
- [Code analysis overview](https://learn.microsoft.com/visualstudio/code-quality/code-analysis-overview)
- [EditorConfig in Visual Studio](https://learn.microsoft.com/visualstudio/ide/create-portable-custom-editor-options)
