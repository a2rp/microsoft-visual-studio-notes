# Chapter 18: C++ Development Workflow

This chapter shows how Visual Studio supports a basic C++ project. The compiler toolset, Windows SDK, language standard, and templates depend on installed components and project configuration.

## Install the C++ workload

In Visual Studio Installer, add the workload for C++ desktop development and the components required by the target platform. C++ projects may need a compiler toolset and Windows SDK. Confirm the installed toolchain and target architecture before building.

## Create a console project

Choose **Create a new project**, select a C++ Console App template, choose a location, and create it. Visual Studio generates a project and one or more source files. A C++ source file commonly ends in .cpp; a header commonly ends in .h or .hpp.

A minimal program:

~~~cpp
#include <iostream>

int main()
{
    std::cout << "Hello from Visual Studio!" << std::endl;
    return 0;
}
~~~

Build the project and run it. If the project cannot find a compiler or SDK, verify the workload and project platform settings.

## Compile and link

C++ builds typically involve compiling source files into object files and linking them into an executable or library. A compile error points to invalid source or an unavailable declaration. A linker error often means a definition or library cannot be found.

Read the first meaningful error and its file and line. Avoid adding random libraries to silence a linker error; check which symbol is missing and where it should be defined.

## Debug C++ code

Set a breakpoint on an executable line, start debugging, and inspect variables in Locals or Watch. Step Over, Step Into, and Step Out help follow execution. Debug builds commonly include symbols that make source-level debugging easier.

Choose the intended platform such as x64 or ARM64 when appropriate. The platform setting affects the generated binary and compatible native libraries.

## Add files and configure the project

Use Solution Explorer to add source and header files. Keep declarations in headers and definitions in source files when that organization makes the project clearer. Include the correct headers and avoid defining the same non-inline function in multiple translation units.

The project properties configure compiler standard, include paths, preprocessor definitions, linker inputs, and output settings. Change them deliberately and document non-default requirements.

## Small example: average a list

~~~cpp
#include <iostream>
#include <vector>

int main()
{
    const std::vector<int> scores{80, 75, 90};
    int total = 0;

    for (int score : scores)
    {
        total += score;
    }

    const double average =
        static_cast<double>(total) / scores.size();

    std::cout << "Average: " << average << std::endl;
    return 0;
}
~~~

The cast makes the division produce a fractional result. A robust application would also handle an empty vector before dividing by its size.

## Exercises

1. What does the compiler do, and what does the linker do?
2. Which Visual Studio workload should you investigate for native desktop C++?
3. What can a missing-symbol linker error suggest?
4. Why is an empty-vector check needed before calculating an average?
5. Where do you choose an x64 or other target platform?

### Answers

1. The compiler translates source files into object code; the linker combines object files and libraries into a final output.
2. The C++ desktop-development workload and its required compiler/SDK components.
3. A definition or library may be missing, or the project may not include the file that defines the symbol.
4. Dividing by zero elements is invalid and does not produce a meaningful average.
5. In the solution or project platform configuration and related build settings.

## Challenge: calculate the maximum score

Modify the example to compute the maximum score in the vector. Handle an empty vector by displaying a useful message. Build and step through the loop with a breakpoint.

### Example solution

~~~cpp
if (scores.empty())
{
    std::cout << "No scores were provided." << std::endl;
}
else
{
    int highest = scores[0];

    for (int score : scores)
    {
        if (score > highest)
        {
            highest = score;
        }
    }

    std::cout << "Highest: " << highest << std::endl;
}
~~~

## Chapter checklist

Continue when you can create a C++ project, build and run it, distinguish compile from linker errors, and inspect a variable in the debugger.

## Official references

- [C++ in Visual Studio](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-in-visual-studio)
- [Create a C++ console app](https://learn.microsoft.com/en-us/cpp/get-started/tutorial-console-cpp)
- [C++ project properties](https://learn.microsoft.com/en-us/cpp/build/reference/property-pages-visual-cpp)
