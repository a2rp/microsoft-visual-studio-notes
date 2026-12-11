# Chapter 24: Performance Profiling and Memory

Performance work starts with a measurable symptom, not a guess. Visual Studio includes diagnostic and profiling tools that can help investigate CPU use, memory allocations, responsiveness, and other behavior. Tool availability and exact menus vary by edition, project type, and Visual Studio release.

## Learning goals

- Form a measurable performance question.
- Capture and compare a profiling session.
- Distinguish CPU time, allocation volume, retained memory, and I/O wait.
- Use a repeatable process to test a proposed optimization.

## Start with a question

Examples of focused questions include: “Why does this search take 900 ms on 100,000 records?” or “Which operation allocates repeatedly while this screen refreshes?” Record the workload, data size, environment, and baseline. Without a repeatable workload, before-and-after numbers can mislead.

Do not optimize a tiny method because it looks inefficient. Profile the actual path first. The largest cost is often elsewhere: network latency, database queries, excessive rendering, or repeated work.

## Use Visual Studio diagnostics

Depending on the project, start a profiling session from Visual Studio's Performance Profiler or use diagnostic tools while debugging. Select a tool suited to the question, such as CPU usage or memory usage. Start the same workload, collect a trace, stop collection, and inspect the hottest functions or allocation sources.

Profiling can change runtime behavior, especially on small workloads. Use Release builds for representative measurements, while still using the debugger for correctness. Compare runs under the same conditions and consider warm-up, machine load, data shape, and caching.

## Example: avoid repeated work

This example repeatedly computes the same total inside a loop:

~~~csharp
var names = new List<string>();
for (var i = 0; i < users.Count; i++)
{
    var total = users.Count;
    names.Add(users[i].Name + " (" + total + ")");
}
~~~

Here `Count` for a list is inexpensive, so the improvement may be negligible. But if the calculation were an expensive query or repeated database call, moving it outside the loop could matter. Measure the real implementation rather than extrapolating from this toy example.

~~~csharp
var total = users.Count;
var names = new List<string>(capacity: total);
foreach (var user in users)
{
    names.Add($"{user.Name} ({total})");
}
~~~

The second version preallocates a list and avoids repeated lookup syntax, but do not claim it is faster for every workload. Benchmark or profile to establish whether it matters.

## Memory and allocation concepts

An allocation creates an object or buffer. High allocation rates can cause more garbage collection. Retained memory is memory that remains reachable; a leak often means objects stay reachable longer than intended. A large allocation may be more problematic than many small short-lived objects. The memory profiler can help inspect allocation call stacks and object retention patterns.

Take snapshots at comparable points in the same scenario. Compare object counts and retaining paths. A difference between snapshots is evidence to investigate, not automatically proof of a leak.

## Improve safely

1. Capture a baseline.
2. Identify the dominant cost in the trace.
3. Form one hypothesis.
4. Change one thing.
5. Run correctness tests.
6. Capture the same workload again.
7. Keep the change only if results improve without unacceptable tradeoffs.

## Common problems

- **No clear hotspot:** increase workload or capture the relevant scenario; the operation may be I/O-bound or outside the captured process.
- **Numbers vary:** reduce background load, repeat runs, and compare medians or distributions.
- **Memory grows:** compare snapshots and inspect references/retaining paths, then test whether growth plateaus.
- **Optimized code is harder to read:** retain only changes with meaningful measured benefit.
- **Profiler option unavailable:** check edition, project compatibility, and current Visual Studio documentation.

## Exercises

1. Select a repeatable operation in a sample app and write down a baseline time and data size.
2. Capture CPU usage and identify the highest-cost method.
3. Capture memory before and after repeating an operation. Compare the object count of one relevant type.
4. Make one small optimization and run correctness tests plus a second profile.
5. Explain why a single timing run is weak evidence.

### Exercise answers

1. A useful baseline includes workload, input size, build configuration, machine, and measured duration.
2. The result depends on the application; inspect inclusive and exclusive time and trace callers before changing code.
3. Similar snapshots help reveal allocation and retention patterns, but account for caches and normal runtime warm-up.
4. Keep the change only if tests pass and comparable measurements show a useful improvement.
5. A single run is sensitive to warm-up, system load, JIT compilation, caches, and measurement noise.

## Challenge: profile a slow list screen

Create or use a screen that displays a large list. Measure initial load, scroll responsiveness, CPU, and memory. Determine whether the dominant cost is data retrieval, object creation, or UI rendering. Apply one targeted improvement and document measurements before and after.

### Challenge solution outline

Use representative data and the same device/build for both runs. Separate data-loading time from rendering time with instrumentation or profiler traces. If data loading dominates, reduce fields/rows or use pagination. If rendering dominates, virtualize items and simplify expensive templates. If allocations dominate, inspect hot allocation stacks. Confirm UI correctness and report results with caveats rather than a single universal performance claim.

## Chapter checklist

- [ ] I begin with a measurable question and baseline.
- [ ] I choose profiler tools based on the suspected bottleneck.
- [ ] I compare memory snapshots at equivalent points.
- [ ] I test correctness and performance after each targeted change.

## Further reading

- [Visual Studio performance tools](https://learn.microsoft.com/visualstudio/profiling/)
- [Performance Profiler](https://learn.microsoft.com/visualstudio/profiling/which-tool-should-i-use)
- [.NET diagnostics](https://learn.microsoft.com/dotnet/core/diagnostics/)
