# Chapter 98: Visual Studio Shortcuts and Quick Reference

Keyboard shortcuts speed up common work, but key bindings can vary by Visual Studio version, profile, extension, and operating system. Use **Tools > Options > Environment > Keyboard** or Visual Studio's current keyboard shortcut reference to confirm the binding on your installation. If a shortcut differs, search for the command name rather than assuming a key combination.

## Everyday navigation and editing

Common default bindings in many Visual Studio configurations include:

| Task | Common shortcut | Notes |
|---|---|---|
| Build solution | Ctrl+Shift+B | Builds the selected solution/configuration |
| Start debugging | F5 | Starts with the debugger |
| Start without debugging | Ctrl+F5 | Runs without debugger attachment |
| Toggle breakpoint | F9 | At the current executable line |
| Step over | F10 | Executes current line without entering a called method |
| Step into | F11 | Enters a called method when possible |
| Step out | Shift+F11 | Runs until returning from the current method |
| Quick search | Ctrl+Q | Search IDE commands/settings; behavior may vary by release |
| Find in files | Ctrl+Shift+F | Search text across files |
| Replace in files | Ctrl+Shift+H | Preview and scope broad replacements carefully |
| Go to definition | F12 | Navigate to a symbol definition |
| Rename symbol | Ctrl+R, Ctrl+R | Confirm the command in your keymap |
| Format document | Ctrl+K, Ctrl+D | Formats according to project/editor settings |
| Comment selection | Ctrl+K, Ctrl+C | Common mapping; verify installed keymap |
| Uncomment selection | Ctrl+K, Ctrl+U | Common mapping; verify installed keymap |

These are common defaults, not a promise for every customized environment. Visual Studio can use different keyboard mapping schemes, and extensions may add commands or conflicts.

## Debugging reminder

- F5: start or continue debugging.
- F9: toggle a breakpoint.
- F10: step over.
- F11: step into.
- Shift+F11: step out.
- Shift+F5: stop debugging in many default mappings.

While paused, inspect Locals, Autos, Watch, Call Stack, and the current exception. A breakpoint is useful only if the relevant code path executes and symbols are loaded.

## Build and test reminder

Select the intended startup project, configuration, platform, and target framework before building. Build output and the Error List can contain different levels of detail; inspect the first meaningful diagnostic. Test Explorer runs discovered tests, so confirm that tests were discovered and executed rather than relying on a green IDE indicator alone.

## Source control reminder

Before a commit, inspect Git Changes and review staged files. Add only related changes, write a clear message, and check whether generated output or secrets are included. Pull and resolve conflicts deliberately; do not discard local changes without understanding them.

## Exercises

1. Open Visual Studio's keyboard options and confirm the shortcut for Build Solution and Go to Definition.
2. Set a breakpoint, start debugging, step over one statement, and inspect a local variable.
3. Use Find in Files to search for a method name, then use symbol navigation to find its definition.
4. Format one small file and review the diff.
5. Change one shortcut in a temporary profile or setting, then restore it.

### Exercise answers

1. The displayed binding in your installed Visual Studio is authoritative for your configuration.
2. F9 sets a breakpoint in common mappings, F5 starts debugging, and F10 steps over; inspect Locals or Watch while paused.
3. Find in Files searches text; Go to Definition resolves a symbol and navigates to its declaration when available.
4. The diff should show formatting changes consistent with the project's editor configuration; unexpected changes should be investigated.
5. Use the Keyboard options search by command name and restore the previous binding after the experiment.

## Challenge: make a personal quick-reference card

Create a short card with ten commands you actually use. Include the command name and the shortcut shown in your own Keyboard settings. Share the card with a teammate only after labeling the Visual Studio version/keymap it matches.

### Challenge solution outline

A useful card includes Build Solution, Start/Stop Debugging, Toggle Breakpoint, Step Over/Into/Out, Find in Files, Go to Definition, Rename, and Format Document. Verify each command in the IDE, note keymap/version, and explain that users can customize bindings.

## Further reading

- [Visual Studio keyboard shortcuts](https://learn.microsoft.com/visualstudio/ide/default-keyboard-shortcuts-in-visual-studio)
- [Customize keyboard shortcuts](https://learn.microsoft.com/visualstudio/ide/identifying-and-customizing-keyboard-shortcuts-in-visual-studio)
- [Debugging in Visual Studio](https://learn.microsoft.com/visualstudio/debugger/)
