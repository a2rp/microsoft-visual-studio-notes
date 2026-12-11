# Chapter 02: Installation, Workloads, and Updates

## Why installation is workload-based

Visual Studio can support many languages and app types, but installing every tool would use more storage and make setup harder to manage. The Visual Studio Installer lets you choose **workloads**, which are groups of tools for a type of development. Examples include .NET desktop, ASP.NET and web, and C++ development.

A workload may include compilers, SDKs, templates, debuggers, and related tools. Exact names and included components can change between product releases. Check the workload summary in the installer and the current Microsoft documentation.

## Before installing

1. Check the current Visual Studio system requirements for your Windows version, CPU, memory, and disk space.
2. Choose the edition and release channel that match your license and team requirements.
3. Decide which languages and app types you plan to build first.
4. Make sure you have permission to install software. The installer may require administrator approval.
5. Keep enough disk space for the IDE, shared components, SDKs, and future updates.

If you are following a course, install only the workloads needed for its first project. You can add workloads later.

## Install with the Visual Studio Installer

The general process is:

1. Download the official Visual Studio bootstrapper from Microsoft's Visual Studio site.
2. Run the bootstrapper to install or open the Visual Studio Installer.
3. Choose an edition and installation location.
4. Select the workload for the kind of project you want to create.
5. Review optional components and language packs.
6. Start installation and wait for the installer to report completion.
7. Launch Visual Studio and create a small project using a template from the selected workload.

The template list depends on installed workloads. If a tutorial tells you to choose a template that you cannot find, check whether the relevant workload is installed before assuming the IDE is broken.

## Choosing a workload

Examples of common workload decisions:

| Goal | Workload to investigate |
| --- | --- |
| C# console, Windows desktop, or .NET desktop app | .NET desktop development |
| ASP.NET Core web app or web service | ASP.NET and web development |
| Native C++ application | Desktop development with C++ |
| Python development | Python development, if offered for your release |
| Cross-platform .NET app | The current .NET MAUI or related workload, subject to platform requirements |

These are starting points, not a complete compatibility matrix. A single project may need extra SDKs or components. Verify the project's target framework and platform.

## Individual components

Use the **Individual components** tab when you need a specific SDK, compiler, tool, or language feature that is not included in the chosen workload. Avoid installing random components to solve an error without first reading the error and checking the project requirements.

A team can export an installation configuration and share a .vsconfig file so that teammates install a similar set of components. Keep that configuration in source control when it is part of the team's setup documentation.

## Modify or repair an installation

You can change workloads and components after the first install:

1. Close Visual Studio if the installer requests it.
2. Open Visual Studio Installer from the Start menu, or use **Tools > Get Tools and Features** in the IDE.
3. Choose **Modify** beside the installation.
4. Add or remove workloads and components.
5. Apply the change and reopen Visual Studio.

Repair is for correcting a damaged installation. It is not the first response to every project error. First confirm the project target, workload, SDK, and error message.

## Updates and channels

Visual Studio receives updates that can include fixes, security updates, new features, and supported SDK changes. The installer manages installed versions and update channels. Organizations may control when updates are applied.

Before updating a work environment, read the release notes and follow team policy. For a critical project, make sure its code is committed or backed up, confirm SDK compatibility, and test the build after the update. Avoid updating in the middle of a release without coordination.

## Installation locations and storage

The installer offers options for some installation paths. Certain shared components and SDK locations may be fixed after the first installation. Review the installation-location guidance before choosing a drive. If the IDE is installed on a small system drive, SDKs, workloads, caches, and project build output can still consume space elsewhere.

Uninstalling or changing a shared component can affect other Visual Studio installations. Use the installer to modify or remove the product instead of deleting its folders by hand.

## Troubleshooting installation problems

- **Installer will not start**: verify the downloaded bootstrapper came from Microsoft and that Windows allows it to run.
- **Workload is missing**: open Installer > Modify and check the workload and individual components.
- **Template is missing**: confirm the correct language, platform, and project-type filters, then check installed workloads.
- **Update fails**: note the exact error, review installer logs and Microsoft troubleshooting guidance, then retry using the supported installer workflow.
- **Low disk space**: inspect installation and project-output locations before removing anything.
- **Project targets an unavailable SDK**: install the required SDK or retarget only after checking project requirements.

Do not disable security protections or download installers from unofficial sites to get past an installation error.

## Hands-on exercise

Install or inspect a Visual Studio installation without changing an existing work machine unexpectedly:

1. Open Visual Studio Installer.
2. Record the installed edition and version.
3. Open **Modify** and list the installed workloads.
4. Find the workload that provides templates for your chosen language.
5. Close without applying changes if you are only inspecting.
6. If you add a workload, create a small sample project and build it.

### Exercise answers

1. The edition and version appear in the Visual Studio Installer and often in the IDE's About dialog.
2. Installed workloads are shown in the Installer's Modify view.
3. The correct workload is the one whose description matches the language and app platform you need.
4. You can leave the installation unchanged by closing the installer without applying modifications.
5. A sample project proves the selected tools and SDK can create and build a basic project.

## Challenge: plan a minimal installation

You want to learn C# console apps first, then build an ASP.NET Core web app later. Write a minimal installation plan that avoids selecting every workload at once.

### Example answer

Install the current Visual Studio edition appropriate for my use and choose the .NET desktop or .NET development workload needed for the first C# console project. Confirm the console template builds. Later, open Visual Studio Installer, add the ASP.NET and web development workload, and verify an ASP.NET template appears. Record the installed version and workload choices so I can reproduce the environment.

## Chapter checklist

You are ready to continue when you can explain workloads, choose a workload based on a project type, add a component later, and find the supported update and troubleshooting path.

## Official references

- [Install Visual Studio and choose workloads](https://learn.microsoft.com/en-us/visualstudio/install/install-visual-studio)
- [Visual Studio system requirements](https://learn.microsoft.com/en-us/visualstudio/releases/2022/system-requirements)
- [Visual Studio release notes](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-notes)
- [Troubleshoot installation and upgrade issues](https://learn.microsoft.com/en-us/visualstudio/install/troubleshooting-installation-issues)
- [Export installation configurations](https://learn.microsoft.com/en-us/visualstudio/install/import-export-installation-configurations)
