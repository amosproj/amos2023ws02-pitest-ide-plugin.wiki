# Runtime Components Diagram
![]()

After installing our plugin, the user will have the ability to configure mutation tests.
This can be done by defining values for verbosity, mutators, targeting test, ... in a separate window.
Within the code editor, there will be buttons to initiate, rerun, and halt the execution of the Pitest run.

To implement the plugin, we will utilize the IntelliJ Platform Plugin SDK because it provides all the infrastructure that IDEs need to provide rich language tooling support. The SDK employs Java Swing for frontend development.
The frontend components will communicate with the backend, which is implemented in Java/Kotlin, through Gradle.
We chose Java/Kotlin because the IntelliJ Platform Framework requires this so that Plugins can be added to IDE.

Upon clicking the "start" button, the Gradle-Task 'pitest' will be executed in the background.
Our plugin will extract the necessary information from the generated report and display Line Coverage, Mutation Coverage, and Test Strength. Passed tests will be shown in green, while failed tests will be displayed in red. Additionally, for each line, the results of the mutation test will be presented as inline annotations.

# Code Components Diagram
![]()

The TestConfigurator provides the user in the editor the ability to configure and manage mutation test runs.
Our Plugin will configure the Test runs by editing the corresponding gradle build file.
The GradleConnector class enables us to establish a connection with Gradle, allowing us to execute the Gradle-Task "pitest".
This execution will produce an XML report containing the results of the mutation tests. 
Our XMLParser will extract the essential information and store them for further processing.

The results will be displayed in the ToolsWindow as red/green bars. Additionally, we will print the results on the command line.
When a user hovers over a specific code line in the editor, the results for that line will be shown.