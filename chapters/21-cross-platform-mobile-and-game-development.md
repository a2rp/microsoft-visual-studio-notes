# Chapter 21: Cross-Platform, Mobile, and Game Development

Visual Studio can be part of cross-platform development, but the exact tooling depends on the framework and target device. .NET MAUI projects can share application code across supported platforms. Unity uses its own editor for many game tasks, while Visual Studio can provide C# editing and debugging integration. Native mobile builds can also require platform-specific SDKs, workloads, signing assets, and sometimes a Mac or physical device.

## Learning goals

- Identify the additional tools a cross-platform project may need.
- Create or open a supported .NET MAUI project in Visual Studio.
- Understand shared code versus platform-specific code.
- Use Visual Studio to edit and debug a C# project.
- Avoid assuming every target can build on every operating system.

## Check prerequisites first

Before creating a mobile or game project, check the current framework documentation and Visual Studio workload requirements. Install only the workloads and platform SDKs needed for your target. Android development typically involves Android SDK components and an emulator or device. Apple platform builds require Apple tooling and signing rules; a Windows-only setup may not be sufficient for every build or publish operation. Unity project support depends on the Unity version and selected Visual Studio integration.

A template appearing in Visual Studio does not guarantee that all device targets are ready. Verify the SDK, emulator, signing, and operating-system requirements for the exact target you intend to run.

## Shared and platform-specific code

A shared project contains logic and interface code used on more than one platform. Platform-specific code handles capabilities that differ, such as device sensors, notification permission, file locations, or native lifecycle events. Keep the shared part as large as is practical, but use clear platform-specific adapters when behavior truly differs.

For a MAUI example, a button can update a label through an event handler. In a larger app, use data binding and view models so presentation logic is easier to test:

~~~csharp
public sealed class CounterViewModel
{
    public int Count { get; private set; }

    public string Message => $"Count: {Count}";

    public void Increment()
    {
        Count++;
    }
}
~~~

This small class does not notify a UI automatically. A real view model must implement the framework's change-notification pattern or use a supported observable base type so bound controls refresh when the value changes.

## Run on an emulator or device

1. Open the project in Visual Studio and allow restore to complete.
2. Select the intended target framework and startup project.
3. Choose an available emulator or connected device.
4. Build, deploy, and start debugging.
5. Inspect logs and breakpoints in shared code.
6. Repeat on each supported target; a successful Android run does not prove an iOS or Windows target is correct.

Emulators are useful for repeatable tests, but physical devices reveal real screen sizes, permissions, sensors, performance, and installation behavior. Test both when the feature depends on hardware.

## Unity and game projects

For Unity, install the Unity editor and enable its supported Visual Studio integration. Open the Unity solution or project from Unity so generated project files stay synchronized. Use Visual Studio for C# scripts, navigation, and debugging when the integration is configured. Unity's editor remains responsible for scenes, assets, and many play-mode tasks.

Do not edit generated project files to force a game engine integration unless its documentation directs you to. After changing editor or package versions, regenerate or reload project files using the engine's supported process.

## Debugging platform differences

Use conditional compilation only for genuinely platform-specific code, and keep conditions small and testable. Prefer an abstraction such as `IStorageService` with platform implementations over spreading platform checks throughout the application. Logs should identify the platform and relevant non-sensitive context. Do not log tokens, passwords, personal data, or signing material.

## Common problems

- **Workload missing:** use Visual Studio Installer to add the required workload and components.
- **Emulator unavailable:** verify the platform SDK, virtualization requirements, emulator image, and device connection.
- **Build works but deploy fails:** check device target, package identifier, permissions, signing, and platform-specific deployment requirements.
- **Shared UI behaves differently:** test layout, safe areas, font scaling, and input on each target.
- **Unity solution is stale:** regenerate or reopen project files through Unity's supported integration.
- **A target is absent:** check whether that target can be built from your operating system and installed toolchain.

## Exercises

1. List the target platforms supported by the project you plan to create and the tools each requires.
2. Build a tiny shared counter model and explain what notification mechanism the UI needs to observe changes.
3. Run a sample app on an emulator and one physical device if available; record one difference.
4. Find a platform-specific feature in your app and sketch an interface that hides platform details from shared code.
5. For a Unity project, locate the generated solution and identify which files are engine-managed.

### Exercise answers

1. The list depends on the framework and OS. Use the official current setup guide for each target and include SDK, emulator/device, signing, and host-machine requirements.
2. The view model must raise change notifications or use the framework's observable model so bindings refresh after `Count` changes.
3. Results vary by devices. Common differences include screen density, permissions, performance, keyboard behavior, and sensor availability.
4. Define an interface around the capability, then provide a platform implementation selected by dependency injection or the framework's registration mechanism.
5. Unity-generated solution details vary by version. Open or regenerate files through Unity and avoid hand-editing generated metadata without a documented reason.

## Challenge: platform-aware settings page

Create a settings screen with a theme selection and a notification preference. Keep the settings model shared. Explain how the app should request notification permission on each target and how it should behave when permission is denied. Add a short test plan covering emulator, device, and restart behavior.

### Challenge solution outline

Store user preference separately from operating-system permission state. On an explicit user action, request permission through the platform API or a maintained cross-platform abstraction. If denied, keep the app usable and provide a route to system settings when appropriate. Persist the preference using the framework's supported storage, but never assume that a saved preference grants OS permission. Test first launch, permission granted, permission denied, app restart, and platform-specific behavior.

## Chapter checklist

- [ ] I checked framework and target-specific prerequisites.
- [ ] I understand the difference between shared and platform-specific code.
- [ ] I know where Visual Studio fits in a Unity workflow.
- [ ] I test each target instead of assuming one platform proves all targets.

## Further reading

- [.NET MAUI documentation](https://learn.microsoft.com/dotnet/maui/)
- [Install .NET MAUI for Visual Studio](https://learn.microsoft.com/dotnet/maui/get-started/installation)
- [Visual Studio Tools for Unity](https://learn.microsoft.com/visualstudio/gamedev/unity/)
- [Visual Studio installation documentation](https://learn.microsoft.com/visualstudio/install/)
