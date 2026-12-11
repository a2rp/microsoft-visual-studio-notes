# Chapter 10: Variables, Watches, and the Call Stack

## Inspect values while paused

When a breakpoint pauses the program, Visual Studio can show values for variables that are in scope. The Locals and Autos windows help inspect values near the current statement. Hovering over a variable in the editor can also show its current value.

~~~csharp
int quantity = 3;
decimal unitPrice = 12.50m;
decimal total = quantity * unitPrice;
Console.WriteLine(total);
~~~

Pause after the calculation and inspect quantity, unitPrice, and total. If total is 37.50, the calculation behaved as expected for those inputs.

## Locals, Autos, and Watch

- **Locals** lists local variables and parameters in the current scope.
- **Autos** shows variables used near the current and previous statements.
- **Watch** lets you enter expressions to monitor while stepping through the program.

The available windows depend on the language and debugging context. A variable may be unavailable when execution is outside its scope.

Add an expression such as total or quantity * unitPrice to Watch. Watch evaluates expressions in the current paused context. Be cautious with expressions that call methods or have side effects; inspection should not unexpectedly change application state.

## Call Stack

The Call Stack shows the chain of method calls that led to the current instruction. The top frame is usually the current method; lower frames are its callers. Selecting a frame changes the context for inspecting local variables and source.

~~~csharp
void MainWork()
{
    ProcessOrder();
}

void ProcessOrder()
{
    decimal total = CalculateTotal(3, 12.50m);
    Console.WriteLine(total);
}

decimal CalculateTotal(int quantity, decimal price)
{
    return quantity * price;
}
~~~

If a breakpoint pauses inside CalculateTotal, the call stack can show that ProcessOrder called it and MainWork started the flow.

## Immediate window and evaluating expressions

The Immediate window can evaluate expressions or execute certain language commands while debugging. Exact capabilities depend on the language and runtime. Use it to inspect simple values, not to perform risky or irreversible actions.

If an expression has side effects, evaluating it can change the state of the program. Prefer reading variables or pure expressions during an investigation.

## Data tips and object inspection

For objects, the debugger may show properties and fields in a tree. Expand only the data you need. Large collections or properties that perform work can be expensive to inspect. A displayed property value may be computed by a getter, so do not assume inspection is always passive.

## Threads and async code

In multithreaded or asynchronous programs, several execution paths may exist. The Threads and Tasks windows can show active work. A value may change between observations because another thread is running. Use thread-aware debugging features when the issue involves concurrency. Avoid assuming the main thread is the only execution path.

## Exercises

1. Which window lists variables in the current scope?
2. What does the Call Stack show?
3. What is a Watch expression used for?
4. Why should you avoid evaluating a method with side effects in the debugger?
5. Why can a variable change between two observations in a multithreaded program?

### Answers

1. The Locals window, with Autos providing nearby values.
2. It shows the chain of method calls leading to the current execution point.
3. It evaluates an expression for inspection while the program is paused.
4. Calling the method may modify state or perform work, which changes the program being investigated.
5. Another thread may update shared state between the observations.

## Challenge: trace a nested call

Create three methods: MainWork calls ProcessOrder, which calls CalculateTotal. Set a breakpoint inside CalculateTotal, start debugging, inspect its parameters, then select the caller frame in Call Stack and inspect that method's local values.

### Example solution

~~~csharp
void MainWork()
{
    int orderQuantity = 3;
    ProcessOrder(orderQuantity);
}

void ProcessOrder(int quantity)
{
    decimal price = 12.50m;
    decimal total = CalculateTotal(quantity, price);
    Console.WriteLine(total);
}

decimal CalculateTotal(int quantity, decimal price)
{
    return quantity * price;
}

MainWork();
~~~

At the breakpoint, CalculateTotal receives quantity 3 and price 12.50. The Call Stack shows ProcessOrder as its caller. In the caller frame, inspect the local price and total.

## Chapter checklist

Continue when you can inspect local values, add a Watch expression, read call frames, and explain why debugger evaluation can sometimes affect state.

## Official references

- [Debug windows](https://learn.microsoft.com/en-us/visualstudio/debugger/debugger-windows)
- [View the call stack](https://learn.microsoft.com/en-us/visualstudio/debugger/how-to-use-the-call-stack-window)
- [Autos and Locals windows](https://learn.microsoft.com/en-us/visualstudio/debugger/autos-and-locals-windows)
- [Watch window](https://learn.microsoft.com/en-us/visualstudio/debugger/watch-and-quickwatch-windows)
