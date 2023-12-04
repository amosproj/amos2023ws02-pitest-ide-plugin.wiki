* [1. Introduction](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#1-introduction)
* [2. Project Mission](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#2-project-mission)
* [3. Project Vision](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#3-project-vision)
* [4. Software Architecture](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#4-software-architecture)
    * [4.1 Definitions, Acronyms and Abbreviations](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#41-definitions-acronyms-and-abbreviations)
    * [4.2 Architecture Overview](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#42-architecture-overview)
        * [4.2.1 Runtime Components](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#421-runtime-components)
        * [4.2.2 Code Components](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#422-code-components)
* [5. Technology Stack](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#5-technology-stack)
* [6. Team Members](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#6-team-members)
    * [6.1 Roles and Responsibilities](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Technical-Documentation#61-roles-and-responsibilities)


<a name="Introduction"></a>
# 1. Introduction: Enhancing Mutation Testing with the PiTest Plugin for IntelliJ IDE

In the ever-evolving landscape of software development, the pursuit of higher quality code is paramount. Testing methodologies play a pivotal role in achieving this goal, with Mutation Testing standing out as a powerful approach to assess the resilience of test suites. In this context, our project emerges with a mission and vision focused on advancing Mutation Testing capabilities within the popular IntelliJ IDE through a dedicated plugin that seamlessly integrates with PiTest.

<a name="Project_Mission"></a>
# 2. Project Mission
Our mission is to enhance software mutation testing within the IntelliJ IDE by implementing a specifically designed plugin that integrates with PiTest. The approach involves several key steps:

Integration Development: We will develop an plugin that integrates with IntelliJ IDE, ensuring that PiTest's functionalities are easily accessible within the developer's primary workspace.

Dynamic Test Configuration: A core feature of our plugin will be to enable dynamic configuration of test scopes. This will allow developers to selectively fine-tune their testing efforts, focusing on specific classes or modules.

Result Visualization: The plugin will provide visualizations of Mutation Testing results. This will make it more comfortable for developers to interpret PiTest outputs.

User-Centric Design: The interface and functionality of the plugin will be designed with a strong focus on user experience, ensuring that it is both powerful and easy to use.   

By following these steps, we aim to not only enhance PiTest’s functionality within IntelliJ IDE but also empower developers with more efficient, precise, and user-friendly software testing tools, ultimately leading to higher quality software development.

<a name="Project_Vision"></a>
# 3. Project Vision
Software quality hinges on robust testing practices. While code coverage remains a prevalent metric, evaluating the true effectiveness of tests in ensuring expected behavior often gets overlooked. This is where Mutation Testing steps in—a method that generates code variations to evaluate the ability of tests to detect changes.

PiTest, a leading tool in Mutation Testing, falls short due to its limited integration capabilities. It lacks the functionality to display test run results and configure test scope dynamically, creating a gap in assessing test effectiveness within the environment best known to the developer.

Our product vision is to introduce an IntelliJ IDE plugin that not only presents PITest results but also empowers users to seamlessly fine-tune test scopes, even down to specific classes. By integrating these features, we aim to bridge the existing gap, providing enhanced visibility and control within the familiar IntelliJ environment, thereby ensuring higher-quality test outcomes.

<a name="Software_Architecture"></a>
# 4. Software Architecture

<a name="Definitions_Acronyms_and_Abbreviations"></a>
## 4.1 Definitions, Acronyms and Abbreviations
PITest: [PIT mutation testing](https://pitest.org/)


<a name="Architecture_Overview"></a>
## 4.2 Architecture Overview

<a name="Runtime_Components"></a>
### 4.2.1 Runtime Components
![runtime-diagram_final drawio](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/62472091/cf7937c5-211a-4705-a5ad-3a18bbeed59f)

After installing our plugin, users gain the capability to configure mutation tests.
This can be achieved by specifying values for verbosity, mutators, targeting tests, and more in a separate window.
Additionally, within the code editor, buttons are provided for initiating, rerunning, and stopping the execution of the Pitest runs.

For the plugin implementation, we've opted the IntelliJ Platform Plugin SDK, which offers all the infrastructure that IDEs need to provide rich language tooling support. The SDK utilizes Java Swing for frontend development.
The frontend components establish communication with the backend, which is implemented in Java/Kotlin, through Gradle.
The choice of Java/Kotlin aligns with the directory structure that is generated by the IntelliJ IDE Plugin generator.

Upon clicking the "start" button, the Gradle-Task "pitest" is executed in the background.
Our plugin parses the generated report to present Line Coverage, Mutation Coverage, and Test Strength. Passed tests are depicted in green, while failed tests are highlighted in red. Furthermore, mutation test results for each code line are presented as inline annotations.



<a name="Code_Components"></a>
### 4.2.2 Code Components
![code-diagram_final](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/assets/62472091/9325b43f-11b0-410f-ace9-354238a42685)

The TestConfigurator provides users in the editor with the ability to configure and manage mutation test runs. 
Our plugin will configure the test runs by editing the corresponding Gradle build file.
The GradleConnector class enables us to establish a connection with Gradle, allowing us to execute the Gradle-Task "pitest".
This execution will generate an XML report containing the results of the mutation tests.
Our XMLParser will extract the necessary information and store it for further processing.

The results will be presented in the ToolsWindow as red and green bars.
Additionally, we will print the results on the command line.
When a user hovers over a specific code line in the editor, the results for that line will be displayed.

<a name="Technology_Stack"></a>
# 5. Technology Stack
Programming Language: Kotlin. Java can be used if strictly necessary for certain tasks and no statisfying kotlin solution is avaliable.

Intellij IDE: The user will interface with the plugin through the Intellij IDEA IDE or Android Studio.
[Intellij Plugin SDK](https://plugins.jetbrains.com/docs/intellij/welcome.html): main framework for development of the actual plugin
PITest: The targeted tool is the [PIT Mutation Testing](https://pitest.org/) system.
Gradle: as the build system
Pitest-Gradle/Maven-Plugin: Setup by the user to integrate running their mutation tests into the build environment
Git/Github: for source code management & collaboration
JUnit: as a test framework
Frontend: The UI for the plugin will be developed using Swing or JavaFX
Plugin dependencies: The developed plugin will have the following dependencies:
[GradleConnector](https://docs.gradle.org/current/javadoc/org/gradle/tooling/GradleConnector.html): Allows the plugin to run a gradle task, which in turn will execute the pitest mutation testing. Alternatively [Maven Invoker API](https://maven.apache.org/shared/maven-invoker/usage.html) if maven is used as a build system.

<a name="Team_Members"></a>
# 6. Team Members

Erben Emanuel
Nützel Felix
Heimbs Lennart
Böhm Luca
Malliaros Nikolaos
Herzig Tim Niklas
Fogarty Liam
Oberson Brianne
Dargel Olivia

<a name="Roles_and_Responsibilities"></a>
## 6.1 Roles and Responsibilities
Product owners: Erben Emanuel, Nützel Felix
Software Developers: Heimbs Lennart, Böhm Luca, Malliaros Nikolaos, Herzig Tim Niklas, Fogarty Liam, Oberson Brianne
Scrum Master: Dargel Olivia
