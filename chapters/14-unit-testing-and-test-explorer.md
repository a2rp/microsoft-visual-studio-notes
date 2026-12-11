# Chapter 14: Unit Testing and Test Explorer

## Why write tests?

A unit test checks a small piece of behavior, usually a method or class, under controlled inputs. Tests help catch regressions when code changes. A test does not prove that a whole application is correct, but a clear set of tests can give fast feedback about important rules.

A good test has:
- A clear starting condition.
- One action being checked.
- An expected result.
- A useful name that explains the behavior.

## Create a test project

In Visual Studio, add a test project to the solution using the template for the testing framework selected by the team. MSTest, xUnit, and NUnit are common .NET test frameworks. Follow the repository's existing convention rather than mixing frameworks without a reason.

Add a project reference from the test project to the code project. Restore packages, build, and open Test Explorer.

## Example with MSTest

Suppose the application has this calculator:

~~~csharp
namespace SampleApp;

public class Calculator
{
    public int Add(int left, int right)
    {
        return left + right;
    }
}
~~~

An MSTest test can verify the result:

~~~csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using SampleApp;

namespace SampleApp.Tests;

[TestClass]
public class CalculatorTests
{
    [TestMethod]
    public void Add_TwoPositiveNumbers_ReturnsTheirSum()
    {
        var calculator = new Calculator();

        int result = calculator.Add(2, 3);

        Assert.AreEqual(5, result);
    }
}
~~~

The test name describes the condition and expected behavior. The arrange, act, assert structure is visible: create the calculator, call Add, compare the result.

## Run tests in Test Explorer

Build the test project, then open **Test > Test Explorer**. Visual Studio discovers tests from supported frameworks and adapters. Select **Run All** or run a single test. The results show passed, failed, and skipped tests.

If tests do not appear:
1. Confirm the test project builds.
2. Confirm the correct test SDK and adapter packages are installed.
3. Check that test attributes and framework versions match.
4. Rebuild and refresh Test Explorer.
5. Inspect Output for discovery errors.

## Test names and cases

Test behavior at boundaries as well as typical values. For a percentage calculation, test zero, typical, and maximum supported values. For invalid input, verify the documented error or result.

~~~csharp
[TestMethod]
public void Add_NegativeNumber_ReturnsExpectedSum()
{
    var calculator = new Calculator();

    int result = calculator.Add(-2, 5);

    Assert.AreEqual(3, result);
}
~~~

Avoid tests that depend on the current time, network, production databases, or test execution order unless those dependencies are isolated and controlled.

## Debug a failing test

When a test fails, inspect its assertion message and expected/actual values. Double-click the test to navigate to source. You can debug a test to pause inside it and inspect state.

A failing test may reveal a code bug or an incorrect test expectation. Verify the requirement before changing either.

## Exercises

1. What is a unit test intended to verify?
2. Name the three common stages of a simple unit test.
3. Where can you see discovered tests in Visual Studio?
4. Why test boundary values?
5. Tests do not appear in Test Explorer. Name two checks.

### Answers

1. A small piece of behavior under controlled conditions.
2. Arrange the starting state, act by calling the behavior, and assert the expected result.
3. In Test Explorer after the test project builds and the test adapter discovers the tests.
4. Boundary cases often reveal off-by-one, validation, and limit errors.
5. Check that the project builds and the test SDK/framework adapter and attributes are configured correctly.

## Challenge: test a discount method

Create a method that applies a discount rate from 0 through 1. Write tests for no discount, a 25% discount, and invalid rates below 0 and above 1.

### Example solution

~~~csharp
public static decimal ApplyDiscount(decimal price, decimal rate)
{
    if (price < 0)
        throw new ArgumentOutOfRangeException(nameof(price));
    if (rate < 0 || rate > 1)
        throw new ArgumentOutOfRangeException(nameof(rate));

    return price * (1 - rate);
}
~~~

A test suite should check price 100 with rate 0 returns 100, price 100 with rate 0.25 returns 75, and rates -0.1 and 1.1 throw the documented exception. Use the test framework's exception assertion API for the chosen version.

## Chapter checklist

Continue when you can create a test project, write an assertion-based test, run tests in Test Explorer, and investigate a failing result.

## Official references

- [Use testing tools in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/test/improve-code-quality)
- [Create and run unit tests](https://learn.microsoft.com/en-us/visualstudio/test/getting-started-with-unit-testing)
- [MSTest documentation](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-mstest-intro)
