# Chapter 20: Windows Desktop Apps with WinForms and WPF

Visual Studio supports several ways to build Windows desktop applications. Windows Forms (WinForms) offers a visual designer and a direct event-driven model. Windows Presentation Foundation (WPF) uses XAML for its interface and supports richer layout, data binding, styles, and templates. Both are Windows desktop technologies; choose based on your application, team, target framework, and maintenance needs.

## Learning goals

- Recognize the differences between WinForms and WPF at a high level.
- Create a desktop project using a matching Visual Studio template.
- Connect a control to an event handler.
- Understand why UI work normally runs on the UI thread.
- Debug a desktop application and handle common startup issues.

## Choose a template

In Visual Studio choose **Create a new project**, then search for either Windows Forms App or WPF Application. Select the current supported .NET template appropriate for your installed tools. Older tutorials may use .NET Framework templates; check the project target before following their instructions.

A desktop project usually has an entry point, a main window or form, and UI resources. The designer can edit the visual tree, while the code editor contains event handlers and application logic. Avoid changing generated designer files by hand unless you understand the generated structure; prefer the designer or the supported XAML editor.

## WinForms: wire up a button

Create a WinForms app and add a Label and Button using the designer. Name the label `statusLabel` and the button `greetButton`. Double-click the button in the designer to generate its click handler. Add:

~~~csharp
private void greetButton_Click(object sender, EventArgs e)
{
    statusLabel.Text = "Hello from the button!";
}
~~~

When clicked, the event handler runs on the UI thread and changes the label. Names matter: meaningful names make both code and the Properties window easier to understand.

## WPF: a small XAML window

Create a WPF app. In the window XAML, place a text box, button, and text block. The following is a compact illustration; integrate the elements into the existing root window rather than adding a second root element.

~~~xml
<StackPanel Margin="24">
    <TextBox x:Name="NameInput" Width="240" />
    <Button Content="Say hello" Click="SayHello_Click" Margin="0,8,0,8" />
    <TextBlock x:Name="GreetingText" />
</StackPanel>
~~~

In the window's code-behind, add a handler:

~~~csharp
private void SayHello_Click(object sender, RoutedEventArgs e)
{
    var name = NameInput.Text.Trim();
    GreetingText.Text = string.IsNullOrEmpty(name)
        ? "Please enter your name."
        : $"Hello, {name}!";
}
~~~

XAML describes the visual tree. The `Click` attribute connects a UI event to a method. For larger applications, separate presentation logic from the view, often with a pattern such as MVVM, rather than putting all behavior into code-behind.

## Layout and responsiveness

Prefer layout containers over fixed coordinates. In WPF, panels such as Grid, StackPanel, and DockPanel arrange controls. In WinForms, use layout panels and anchoring or docking. Test resizing, high-DPI display, keyboard navigation, and long text. A window that looks fine at one size can become unusable when the user resizes it or changes display scaling.

## Debugging

Set a breakpoint in the click handler, start the app under the debugger, and click the control. Inspect input values and step through validation. Use the Output window for framework or binding diagnostics. For WPF binding problems, check the binding path and the Output window; a binding error can leave a control blank without crashing the app.

Do not block the UI thread with long operations. For network or file I/O, use asynchronous APIs and update controls on the UI thread through the framework's supported dispatcher/context mechanisms. Keep error messages useful to users and details in appropriate diagnostics.

## Common problems

- **Desktop template missing:** install the appropriate .NET desktop development workload and a compatible SDK.
- **App exits immediately:** check startup project, entry point, and exceptions in the debugger.
- **Button does nothing:** verify the event handler is connected and the method signature matches.
- **WPF control stays blank:** inspect the binding path, data context, property notifications, and Output diagnostics.
- **Designer fails to load:** build the project, inspect XAML for malformed markup, and restart the designer after fixing compile errors.
- **Window freezes:** identify synchronous long-running work on the UI thread and move I/O or computation to a suitable asynchronous/background workflow.

## Exercises

1. Create one WinForms project and one WPF project. Find each application's startup window or form.
2. Add a button and make it update a label or text block.
3. Add a text field and show a friendly message when it is empty.
4. Resize each app and note which controls adapt poorly. Improve the layout with the framework's layout containers.
5. Put a breakpoint in the click handler and inspect the entered value.

### Exercise answers

1. In WinForms, inspect the configured startup form and application entry point. In WPF, inspect the application startup configuration and main window.
2. Connect the button's click event to a handler and assign the control's text property.
3. Trim the input and use `string.IsNullOrWhiteSpace` or an equivalent check before displaying a greeting.
4. Replace hard-coded positions with WinForms layout panels/anchoring or WPF Grid/StackPanel/DockPanel as appropriate.
5. Start with debugging, click the button, and inspect the input variable while paused.

## Challenge: a small task counter

Build a window with a text box, Add button, count label, and list of task titles. Ignore blank entries. When a title is valid, add it to the visible list, clear the input, and update the count. Keep the UI responsive and test keyboard use as well as mouse clicks.

### Challenge solution outline

Keep the task collection as data, bind it to a list control where practical, and update a count from the collection size. Validate with `string.IsNullOrWhiteSpace` before adding. In WPF, use an observable collection for updates that should appear automatically; in WinForms, use a suitable binding/list control or explicitly refresh the control after adding. Add a breakpoint to verify the collection and count remain consistent.

## Chapter checklist

- [ ] I can choose between a WinForms and WPF project based on needs.
- [ ] I can connect a button click to a handler.
- [ ] I use layout containers and test resizing.
- [ ] I can debug a UI event and avoid blocking the UI thread.

## Further reading

- [Windows Forms documentation](https://learn.microsoft.com/dotnet/desktop/winforms/)
- [WPF documentation](https://learn.microsoft.com/dotnet/desktop/wpf/)
- [Create a Windows Forms app in Visual Studio](https://learn.microsoft.com/dotnet/desktop/winforms/get-started/create-app-visual-studio)
- [Create a WPF app in Visual Studio](https://learn.microsoft.com/dotnet/desktop/wpf/get-started/create-app-visual-studio)
