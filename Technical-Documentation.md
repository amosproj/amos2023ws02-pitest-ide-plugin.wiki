* [1. Introduction](Introduction)
* [2. Project Mission](Project_Mission)
* [3. Project Vision](Project_Vision)
* [4. Software Architecture](Software_Architecture)
    * [4.1 Definitions, Acronyms and Abbreviations](Definitions_Acronyms_and_Abbreviations)
    * [4.2 Architecture Overview](Architecture_Overview)
        * [4.2.1 Runtime Components](Runtime_Components)
        * [4.2.2 Code Components](Code_Components)
* [5. Technology Stack](Technology_Stack)
* [6. TeamMember](Team_Member)
    * [6.1 Roles and Responsibilities](Roles_and_Responsibilities)
* [7. Significant milestones](Significant_milestones)
* [8. Conclusion](Conclusion)


<a name="Introduction"></a>
# Introduction

<a name="Project_Mission"></a>
# Project Mission
Our mission is to enhance software mutation testing within the IntelliJ IDE by implementing a specifically designed plugin that integrates with PiTest. The approach involves several key steps:

Integration Development: We will develop an plugin that integrates with IntelliJ IDE, ensuring that PiTest's functionalities are easily accessible within the developer's primary workspace.

Dynamic Test Configuration: A core feature of our plugin will be to enable dynamic configuration of test scopes. This will allow developers to selectively fine-tune their testing efforts, focusing on specific classes or modules.

Result Visualization: The plugin will provide visualizations of Mutation Testing results. This will make it more comfortable for developers to interpret PiTest outputs.

User-Centric Design: The interface and functionality of the plugin will be designed with a strong focus on user experience, ensuring that it is both powerful and easy to use.   

By following these steps, we aim to not only enhance PiTest’s functionality within IntelliJ IDE but also empower developers with more efficient, precise, and user-friendly software testing tools, ultimately leading to higher quality software development.

<a name="Project_Vision"></a>
# Project Vision
Software quality hinges on robust testing practices. While code coverage remains a prevalent metric, evaluating the true effectiveness of tests in ensuring expected behavior often gets overlooked. This is where Mutation Testing steps in—a method that generates code variations to evaluate the ability of tests to detect changes.

PiTest, a leading tool in Mutation Testing, falls short due to its limited integration capabilities. It lacks the functionality to display test run results and configure test scope dynamically, creating a gap in assessing test effectiveness within the environment best known to the developer.

Our product vision is to introduce an IntelliJ IDE plugin that not only presents PiTest results but also empowers users to seamlessly fine-tune test scopes, even down to specific classes. By integrating these features, we aim to bridge the existing gap, providing enhanced visibility and control within the familiar IntelliJ environment, thereby ensuring higher-quality test outcomes.

<a name="Software_Architecture"></a>
# Software Architecture

<a name="Definitions_Acronyms_and_Abbreviations"></a>
## Definitions, Acronyms and Abbreviations

<a name="Architecture_Overview"></a>
## Architecture Overview

<a name="Runtime_Components"></a>
### Runtime Components

<a name="Code_Components"></a>
### Code Components

<a name="Technology_Stack"></a>
# Technology Stack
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

<a name="Team_Member"></a>
# Team Members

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
## Roles and Responsibilities
Product owners: Erben Emanuel, Nützel Felix
Software Developers: Heimbs Lennart, Böhm Luca, Malliaros Nikolaos, Herzig Tim Niklas, Fogarty Liam, Oberson Brianne
Scrum Master: Dargel Olivia
