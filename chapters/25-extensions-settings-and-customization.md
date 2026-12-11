# Chapter 25: Extensions, Settings, and Customization

Visual Studio can be adapted to a team's languages and workflow through workloads, optional components, extensions, editor settings, and keyboard mappings. Customization is useful when it removes friction, but too many extensions can slow startup, conflict with one another, or make a workstation difficult to reproduce.

## Learning goals

- Distinguish workloads, components, and extensions.
- Change a few safe IDE settings and export or sync preferences where supported.
- Install extensions from a trusted source and check compatibility.
- Troubleshoot a problematic extension.

## Three kinds of additions

A workload is a curated set of tools for a development area, such as web or desktop development. Individual components add specific SDKs or tools. Extensions add features to the IDE and may come from Microsoft or third-party publishers. These are managed in different places: workloads/components through Visual Studio Installer, extensions through Visual Studio's extension management, and preferences through the IDE settings.

Before installing an extension, read its publisher, supported Visual Studio versions, permissions or data behavior, release history, and required restart. For work machines, follow your organization's software policy.

## Personalize the editor

Open Visual Studio's options to adjust font size, theme, line numbers, formatting, and keyboard shortcuts. Prefer repository-level `.editorconfig` for code style that a team should share. Personal IDE settings should not silently change source files for every contributor.

An export/import or settings synchronization feature can help move preferences, but settings are not a substitute for documenting required SDKs and extensions. Keep a short onboarding list for project-specific tooling.

## Troubleshoot extensions

If Visual Studio becomes unstable after installing an extension, disable or uninstall the most recent extension and restart. For persistent issues, launch Visual Studio in Safe Mode if available for your release, which helps isolate extension behavior. Repairing the IDE should be a later step after checking extension conflicts, updates, and logs.

## Exercises

1. Identify one workload, one optional component, and one extension installed on your machine.
2. Change editor font size and turn on line numbers. Restore your preferred settings afterward.
3. Review one extension's publisher, supported versions, update history, and documentation.
4. Explain how `.editorconfig` differs from a personal theme preference.
5. Write a small project onboarding note listing required tools without including personal machine details.

### Exercise answers

1. Workloads/components are managed through Visual Studio Installer; extensions are managed from the IDE's extension tooling.
2. Settings are commonly under Tools > Options, though exact navigation may vary by release.
3. Install only if the publisher and compatibility information meet your trust and project requirements.
4. `.editorconfig` can make code formatting consistent in a repository; a theme changes how your own editor looks.
5. A useful note lists supported IDE/SDK requirements and required project extensions, not private paths or credentials.

## Challenge: keep a clean team setup

Create a one-page setup checklist for a small project. Include the required Visual Studio workload, SDK, optional extension if essential, code style settings, and how to verify a working build. Separate mandatory tools from personal preferences.

### Challenge solution outline

Document only tools required to build, test, or debug the repository. Link official installers or docs, specify supported version ranges where known, and include a verification command or test. Mark themes, keybindings, and nonessential extensions as personal choices. Review the checklist whenever project targets change.

## Chapter checklist

- [ ] I know where workloads and extensions are managed.
- [ ] I check extension publisher and compatibility before installation.
- [ ] I use repository settings for shared code style.
- [ ] I can isolate an extension problem without immediately reinstalling everything.

## Further reading

- [Modify Visual Studio workloads and components](https://learn.microsoft.com/visualstudio/install/modify-visual-studio)
- [Manage Visual Studio extensions](https://learn.microsoft.com/visualstudio/ide/finding-and-using-visual-studio-extensions)
- [Visual Studio settings](https://learn.microsoft.com/visualstudio/ide/environment-settings)
