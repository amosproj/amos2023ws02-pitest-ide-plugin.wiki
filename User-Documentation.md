* [1. Introduction](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#1-introduction)    
* [2. Workflow](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#2-workflow)
    * [2.1. Obtaining the plugin](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#21-obtaining-the-plugin)
        * [2.1.1. Adding plugin dependencies](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#211-adding-plugin-dependencies)
    * [2.2. Running the plugin](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#22-running-the-plugin)
        * [2.2.1. From the Context Menu](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#221-from-the-context-menu)
        * [2.2.2. From the Gutter](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#221-from-the-gutter)
    * [2.3. Working with the results](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#23-working-with-the-results)
        * [2.3.1. Editor](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#231-editor)
        * [2.3.2. Results Window](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#232-results-window)
# 1 Introduction

What's Mutation Testing?
Mutation testing is a software testing technique where the source code is intentionally modified (mutated) to create faulty versions (mutants) of the tests of a program. Doing this enables the user to evaluate the effectiveness of their test suite by determining if the tests can detect the introduced faults, thereby ensuring high test coverage and identifying weak spots in testing. (Testing the Tests)

The default implementation provided by PiTest requires multiple steps to see the desired results and runs on a complete project by default. This makes the progress of using PiTest tedious and slows down developers. To ease the workflow and to increase the productivity of developers, the PIT MutationMate plugin was developed.

# 2 Workflow

## 2.1 Obtaining the plugin
The plugin can be downloaded from the [JetBrains Marketplace](https://plugins.jetbrains.com) by following these steps:
1. Open IntelliJ IDEA: Launch IntelliJ IDEA on your computer.
2. Navigate to the Marketplace: In the IntelliJ IDEA menu, go to "File" -> "Settings" (or "IntelliJ IDEA" -> "Preferences" on macOS). In the Settings/Preferences dialog, select "Plugins" from the left-hand menu.
3. Access the JetBrains Marketplace: In the Plugins settings, click on the "Marketplace" tab. Click on the "Browse repositories" button to access the JetBrains Marketplace.
4. Search for the Plugin: Use the search bar to find your specific plugin by name or keywords related to its functionality, search for "pitmutationmate".
5. Install the Plugin: Once you locate your plugin in the search results, click on it to view details. Click the "Install" button to initiate the installation process.
6. Review Permissions (if any): If the plugin requires certain permissions, carefully review them and click "Accept" if you agree.
7. Restart IntelliJ IDEA: After the installation is complete, you'll likely be prompted to restart IntelliJ IDEA. Save any open work and restart the IDE.

### 2.1.1 Adding the companion plugin
To be able to use the PIT MutationMate plugin effectively, the user will have to add a separate Gradle plugin within the receiving project.
To do so, follow these steps:
1. Locate the projects build file (typically `build.gradle` or `build.gradle.kts`) in your project and open it.
2. Within the file look for the "plugins" section and add the following line:

```groovy
id "io.github.amos-pitmutationmate.pitmutationmate.override" version "1.3"  // for a `build.gradle` file
id("io.github.amos-pitmutationmate.pitmutationmate.override") version "1.3" // for a `build.gradle.kts` file
```

You can find more information on how to add it to your project [on it's gradle repository page](https://plugins.gradle.org/plugin/io.github.amos-pitmutationmate.pitmutationmate.override)

## 2.2 Running the plugin
The plugin can be run in various options.

### 2.2.1 From the Context Menu

To start a PiTest run from the Context menu either right-click within an open file, on a class in the file-tree or a folder in the file-tree. If the right-click was performed somewhere, where a PiTest run can be performed the the option "Run PIT MutationMate" will be presented. Click this to start a PiTest run for the underlying classes.

![Screenshot 2024-02-02 at 12 12 35](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/9a2558b7-6fec-451f-a7b2-83e3768c831a)

### 2.2.2 From the Gutter

To start a PiTest run from the Gutter, navigate to a class that supports PiTest. In the Gutter, next to the desired class a PIT MutationMate Run icon will appear. Click this to start a PiTest run for the specified class.

![Screenshot 2024-02-02 at 12 20 14](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/a05e79fc-670c-4384-a286-ea17d3dd1b84)

## 2.3 Working with the results
Run Mutation Testing: Follow the previously mentioned workflow to run mutation testing on a specific class using your plugin. The results will be viewable in the following ways.

### 2.3.1 Editor

Within the file-editor PITMutationMate results will be shown in the gutter as color-bars. The possible colors correspond with the PiTest colors found in a standard PiTest run, and give the user information about the coverage on a line-specific level. These annotations can be removed through the context menu in the editor or by clicking on the gutter.

![Screenshot 2024-02-05 at 14 15 05](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/f0ef6281-48d0-47b0-a56c-9ed3e985b14b)

### 2.3.2 Results Window

To get a more detailed view of the results, users can inspect the results in a dedicated results-window containing the panels "Reports", "Package Breakdown" and "Historical Data".

The panel "Reports" contains a breakdown of the 5 most recent PiTest class results followed by a summary of the complete PiTest run for the whole project. Here the user can view the line and mutation coverage as well as the overall test strength for each of the 5 classes and for the project as a whole.

![Screenshot 2024-02-05 at 14 16 43](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/141df758-a0cc-4503-b8a9-aa20a58ec794)

The panel "Package Breakdown" presents the same information in the same tree structure found in the file-tree in the IDE.

![Screenshot 2024-02-05 at 14 17 02](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/46de2960-25ca-4320-bf23-0264e563334a)

The panel "Historical Data" shows information about all executed runs.

![Screenshot 2024-02-05 at 14 17 31](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/01a6194d-c44c-4706-96ff-70e989414bd5)



