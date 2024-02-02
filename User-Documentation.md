* [1. Introduction](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#1-introduction)    
* [2. Workflow](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#2-workflow)
    * [2.1. Obtaining the plugin](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#21-obtaining-the-plugin)
    * [2.2. Running the plugin](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#22-running-the-plugin)
    * [2.3. Working with the results](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/User-Documentation#23-working-with-the-results)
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

### 2.1.1 Adding plugin dependencies
To be able to run the PIT MutationMate plugin, the user will have to add dependencies within the receiving project. To do so, follow these steps:
1. Locate the file build.gradle.kts in your project and open it.
2. Within the file look for "plugins" and add the following line: *TODO*

## 2.2 Running the plugin
1. Open Project in IntelliJ IDEA: Launch IntelliJ IDEA with the plugin installed and open the project where you want to run the mutation testing.
2. Locate the Class in Project Explorer: In the Project Explorer or Project tool window, navigate to the package or directory or class you want to test.
3. Select the Class/ Directory/ Package: Select the specific class you want to test by clicking on it in the project tree view.
4. Right-Click to Access Context Menu: Right-click on the selected class/ directory/ package to open the context menu.
5. Run Mutation Testing: In the context menu, look for the  option labeled as "Run Mutation Test".

The plugin can be run in various options.

### 2.2.1 From the Context Menu

To start a PiTest run from the Context menu either right-click within an open file, on a class in the file-tree or a folder in the file-tree. If the right-click was performed somewhere, where a PiTest run can be performed the the option "Run PIT MutationMate" will be presented. Click this to start a PiTest run for the underlying classes. 
![Screenshot 2024-02-02 at 12 12 35](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/9a2558b7-6fec-451f-a7b2-83e3768c831a)

### 2.2.2 From the Gutter

To start a PiTest run from the Gutter, navigate to a class that supports PiTest. In the Gutter, next to the desired class a PIT MutationMate Run icon will appear. Click this to start a PiTest run for the specified class.
![Screenshot 2024-02-02 at 12 20 14](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/34509551/a05e79fc-670c-4384-a286-ea17d3dd1b84)

### 2.2.3 

## 2.3 Working with the results
1. Run Mutation Testing: Follow the previously mentioned workflow to run mutation testing on a specific class using your plugin.
2. View test results window: The plugin will open a new window displaying the test results.
3. Colour-coded code: The plugin annotates the tested code by assigning a color to it.