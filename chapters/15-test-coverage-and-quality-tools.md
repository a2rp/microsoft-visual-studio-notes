# Chapter 15: Test Coverage and Quality Tools

## What code coverage measures

Code coverage estimates which parts of source code ran while tests executed. It can report covered lines, branches, or other code elements depending on the tool and configuration.

Coverage is a diagnostic signal, not a score of correctness. A test can execute a line without checking its result. High coverage does not prove that important edge cases are tested.

## Run coverage in Visual Studio

Visual Studio provides test and coverage experiences that vary by edition, project type, and installed components. Open Test Explorer, run the relevant tests, and use the available coverage command or extension for your setup. Some workflows require additional tools or packages.

After collecting coverage:
1. Confirm the test run completed successfully.
2. Inspect uncovered critical paths.
3. Add meaningful tests for missing behaviors.
4. Review whether tests assert the expected result.
5. Re-run tests and coverage.

Do not add tests solely to increase a percentage.

## Branches and edge cases

Consider this method:

~~~csharp
bool IsEligible(int age)
{
    return age >= 18;
}
~~~

A test with age 25 covers the true path. A test with age 16 covers the false path. Testing the boundary age 18 checks the exact threshold.

For more complex code, test validation failures, empty collections, null inputs where allowed, and error handling. Choose cases based on the requirement and risk.

## Static analysis and code quality

Static analysis inspects source without running the application. It can identify possible defects, suspicious patterns, style issues, or security concerns. Visual Studio may surface compiler diagnostics, analyzers, code-style suggestions, and extensions.

Treat warnings as information to investigate. Some can be suppressed with justification, but a blanket suppression removes future feedback. Prefer fixing root causes and documenting unavoidable exceptions.

## EditorConfig and team consistency

An .editorconfig file can define formatting and code-style rules for a repository. Keeping it in source control helps contributors use consistent settings. Rules can differ by language and tool version, so test the configuration with the team's supported environment.

~~~ini
root = true

[*.cs]
indent_style = space
indent_size = 4
end_of_line = crlf
charset = utf-8
~~~

This is a small example; repositories may prefer LF line endings. Follow existing project conventions instead of changing them arbitrarily.

## Quality workflow

A practical quality check before commit or pull request:

1. Build the relevant configuration.
2. Run focused tests, then the full suite when appropriate.
3. Inspect test failures and coverage for critical logic.
4. Review compiler and analyzer warnings.
5. Review the diff for unrelated changes, secrets, and generated files.
6. Record the commands or IDE actions used to validate the change.

## Exercises

1. What does coverage measure?
2. Why does 100% line coverage not guarantee correct behavior?
3. Which two tests exercise both outcomes of age >= 18?
4. What does static analysis do?
5. Why keep EditorConfig in source control?

### Answers

1. It estimates which code elements were executed during a test run.
2. Executing a line does not prove that assertions check all expected outcomes or edge cases.
3. One test below 18 and one test at or above 18; a boundary test at exactly 18 is especially useful.
4. It examines code without running the application to find potential issues or style violations.
5. It helps contributors share consistent formatting and code-style rules.

## Challenge: test a decision table

For a method that grants free shipping when an order total is at least 50 and the customer is active, list test cases for both Boolean outcomes and the boundary total. Write tests that assert the result, not just execute the method.

### Example test cases

| Active customer | Total | Expected free shipping |
| --- | ---: | --- |
| Yes | 49.99 | No |
| Yes | 50.00 | Yes |
| No | 100.00 | No |

These cases cover the threshold and the independent customer-status condition. Add a case for an active customer with a zero total if the business rules define that behavior.

## Chapter checklist

Continue when you can explain the limits of coverage, add boundary tests, inspect static-analysis feedback, and use consistent repository formatting rules.

## Official references

- [Code coverage in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/test/using-code-coverage-to-determine-how-much-code-is-being-tested)
- [Code analysis in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/code-quality/)
- [EditorConfig in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options)
