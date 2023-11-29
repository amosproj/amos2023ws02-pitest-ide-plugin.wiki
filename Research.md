# Mutation Testing
**Definition:** 
Mutation testing is a software testing technique where the source code is intentionally modified (mutated) to create faulty versions (mutants) of the tests of a program.

**Purpose:** 
To evaluate the effectiveness of test suite by determining if the tests can detect the introduced faults, thereby ensuring high test coverage and identifying weak spots in testing. (Testing the Tests)

**Creation of Mutants:** 
Mutants are the modified versions of the source code. They typically involve small changes, like replacing operators, modifying conditionals, or deleting lines of code.

**Evaluation:** 
When a test case fails on a mutant (i.e., the mutant produces different output or behavior than the original program), it is said to have been "killed." This indicates that the test case has detected the mutation, and it is considered a positive outcome. If a mutant is not detected by any test case, it is considered "surviving." This suggests that there might be an issue with the test suite because it failed to identify a potentially problematic mutation.

**Outcome:** 
The mutation score is the ratio of killed mutants to the total number of mutants. A higher score indicates a more effective test suite, while surviving mutants highlight areas where testing can improve.

**Example:**<br />
 
Code:<br />
`def add(a, b): return a + b`<br />  

Tests:<br />
`def test_add1(): assert add(0, 0) == 0`<br />   

Mutated Code (change + to -):<br /> 
`def add(a, b): return a - b`<br /> 

In this case, the mutant will pass the test and survive.<br />
We therby know that we need to improve our tests, for example by adding a second test case:<br />
`assert add(3, 5) == 8`<br />

**Challenges**
- For projects with a large code basis mutation testing can take a lot of time and computational resources. In such cases, one might schedule regular mutation testing runs, such as nightly or weekly. Some projects may choose to run mutation tests more frequently on the most critical or frequently changing parts of the codebase. This selective approach ensures that the most important areas are well-covered.
- Stubborn Mutation: The mutants in this set can be killed. Each stubborn mutant does have a test input that distinguishes its behaviour from that of the original program. However, none of these distinguishing test inputs has yet been found.
- Equivalent Mutation: The mutants in this set cannot be killed because they are equivalent to the original program. No possible test input exists that can distinguish their behaviour from that of the original program.
- Further information on stubborn and equivalent mutations can be found in this paper: Xiangjuan Yao, Mark Harman, and Yue Jia. 2014. A study of equivalent and stubborn mutation operators using human analysis of equivalence. In Proceedings of the 36th International Conference on Software Engineering (ICSE 2014). Association for Computing Machinery, New York, NY, USA, 919–930. https://doi.org/10.1145/2568225.2568265

# The Pitest Framework
Pitest (formerly known as "PIT") is a widely used open-source mutation testing tool for Java applications. It is highly configurable and provides detailed reports on mutation testing results.

## Features of Pitest:
1. Easy Integration: Pitest can be easily integrated into the Java project using build tools like Maven or Gradle.
2. Mutation Strategies: Pitest supports various mutation strategies, including replacing method calls with no-ops, changing mathematical operations, and more. This is done by bytecode manipulation which makes it one of the fastest mutation testing frameworks.
3. Parallel Execution: Pitest can run mutations in parallel, which can significantly speed up the testing process.
4. Detailed Reports: Pitest generates comprehensive HTML and XML reports that provide insights into the mutation testing results, including mutation score, killed/surviving mutants, and test case information.
5. Mutation Analysis Thresholds: One can configure Pitest to set mutation analysis thresholds, helping to define what level of mutation score is acceptable for the project.

## Installation guide (PIT Gradle plugin) ##

There are several ways to install Pitest, including as a command line tool line or as a plugin. Since it is generally recommended against installing the command line tool and given that our project uses Gradle as its build system, please refer to the installation guide for the Gradle plugin for PIT by Marcin Zajączkowski: https://gradle-pitest-plugin.solidsoft.info/

## How to configure PITest ##
```
pitest {
    targetClasses = ['our.base.package.*']  //by default "${project.group}.*"
    pitestVersion = '1.15.0' //not needed when a default PIT version should be used
    threads = 4
    outputFormats = ["XML", "HTML"]
    timestampedReports = false
    //etc.
}
```
## Configurations and parameters available in PITest ##
See List of PITest parameters [here](https://github.com/szpak/gradle-pitest-plugin/blob/master/src/main/groovy/info/solidsoft/gradle/pitest/PitestPluginExtension.groovy) and [here](https://pitest.org/quickstart/commandline/)

taskClasspath, mutableCodePaths, sourceDirs, reportDir, verbosity and pitestVersion are automatically set by the plugin. 
sourceDirs, reportDir, verbosity and pitestVersion can be overridden.

# JetBrains IntelliJ Plugin

JetBrains offers a guide on how to develop plugins: [JetBrains Plugin Development guide](https://plugins.jetbrains.com/docs/intellij/developing-plugins.html). It suggests to use either IntelliJ IDEA Community Edition or IntelliJ IDEA Ultimate for developing plugins which can be found [here](https://www.jetbrains.com/idea/download/) using the [Gradle platform](https://plugins.jetbrains.com/docs/intellij/tools-gradle-intellij-plugin.html). The main ways to start creating a Gradle Plugin are:

- The dedicated generator in IntelliJs New Wizard which creates a minimal plugin: [guide](https://plugins.jetbrains.com/docs/intellij/creating-plugin-project.html#creating-a-plugin-with-new-project-wizard)
- The IntelliJ Plugin Platform Template found on GitHub which includes the required project files in addition to a configuration for the GitHub Actions CI workflows: [guide](https://plugins.jetbrains.com/docs/intellij/plugin-github-template.html)

## Gradle-based Plugin: structure and requirements

### Structure

```
my_plugin
├── .run
│   └── Run IDE with Plugin.run.xml
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── src
│   └── main
│       ├── kotlin
│       └── resources
│           └── META-INF
│               ├── plugin.xml
│               └── pluginIcon.svg
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle.kts
```

[Elements of a plugin](https://plugins.jetbrains.com/docs/intellij/plugin-structure.html)

### Requirements (Plugin User Experience)

- Ease of use
- Stability
  - Functional tests are required
  - An issue tracker for users to report bugs
- Performance (well optimized)
- Small plugin size (including dependencies)
- Consistent in terms of behavior and design (UI)
- High quality UI texts
- Clear description of the plugin

### Things we need to discuss

- group-name: e.g. com.amos.mutationmate
- artifact: e.g. PIT mutationmate
- default is kotlin, but we may add java support (JDK 11 or 17)

## How to Upload a Plugin and Get It Approved on JetBrains Marketplace (Webinar)

### How to upload the Plugin
- Sign in to JetBrains Marketplace.
- Build the plugin. Then in the user account, it can be uploaded as a .zip or .jar file.
- A custom page can be created to add steps on how to download and use the plugin.

### How to get it approved
The following 4 steps are done by the JetBrains Team to check if a plugin can be approved or not.
- Auto-checks: Verify the archive file for criteria such as invalid parameters, incorrect archive structure, and dependency issues.
- Plugin Verifier: Checks binary compatibility, API usages, parameter validity, and dynamic loadability between IntelliJ IDEA and the plugin. One should run the plugin against the verifier locally before uploading.
- Manual Review: Essential to manually check the plugin during the moderation process.
- Auto-Test: Installs the plugin and checks for exceptions during regular workflow. This auto-test can be set up locally by reaching out to the support team.

### Common Rejection Reasons
- The Plugin's functionality is not clearly shown in the screenshots.
- Plugin description lacking clarity. The description should be in English, with the option for other languages in subsequent chapters.
- Compatibility issues reported by Plugin Verifier (run it locally before uploading the plugin).
- The tags used are not suitable for the plugin.
- Use of a default logo.
- Source code is not publicly available.
- Inappropriate plugin name (the name should be unique, short and relevant).
- Incorrect use of change notes (dont't use notes from the plugin template).

[Here](https://www.youtube.com/watch?v=4nCpkhVZsxM) is the recording of the webinar.

## Pitest Outputfile Formats
- Pitest can output the Mutation test information by default in HTML, XML and CSV. XML is the easiest to work with since there are numerous Java libraries available for parsing XML files. 
- Furthermore, Pitest exposes numerous extension points that allow user-defined [plugins](https://pitest.org/quickstart/advanced/), one of which is the interface [MutationResultListener](https://github.com/hcoles/pitest/blob/master/pitest-entry/src/main/java/org/pitest/mutationtest/MutationResultListener.java#L3). This interface can be used to write the Mutation Results in any file format. Thus, the developers are able to write their custom listener. An example of a JSON Listener can be found [here](https://github.com/STAMP-project/pitest-descartes/blob/master/src/main/java/eu/stamp_project/descartes/reporting/JsonReportListener.java).
- [Arcumate](https://docs.arcmutate.com/docs/git-integration.html) offers a Github Integration plugin to run pitest against pull requests. In order for this to work the mutation results are stored in a JSON File. But our Plugin shouldn't rely on another Plugin, it should be possible to use it independently. (Unfortutnatly this software is not open source so we cannot take a look at the source code)

# Testing
## Example test class
```kotlin
import org.junit.jupiter.api.Assertions.*
import org.junit.jupiter.api.Test

class nameOfClassThatsToTestTests{

    @Test
    fun nameOfFunctionThatsToTest_nameOfTestDataSetThatsUsed() {
        // Arrange
        val a = 3
        val b = 5

        // Act
        val result = a + b

        // Assert
        assertEquals(8, result, "Addition failed: $a + $b should be 8")
    }
}
```
## How to acces Test Data
There are several ways to access test data:
* Using Hardcoded Data:
```kotlin
@Test
fun testAddition() {
    val a = 3
    val b = 5
    val result = a + b
    assertEquals(8, result, "Addition failed: $a + $b should be 8")
}
```
* Using External Configuration Files:
```kotlin
@Test
fun testAddition() {
    val testData = loadTestData("testdata.json")
    val result = testData.a + testData.b
    assertEquals(testData.expectedResult, result, "Addition failed")
}

```
* Using Test Fixtures and Factories
```kotlin
@Test
fun testAddition() {
    val testData = TestDataFactory.createTestData()
    val result = testData.a + testData.b
    assertEquals(testData.expectedResult, result, "Addition failed")
}
```
## Further Information
For further information concerning testing see: [IntelliJ - Testing](https://plugins.jetbrains.com/docs/intellij/testing-plugins.html)

# Running PITest and overwriting configuration

## Gradle

Most common is the [gradle-pitest-plugin](https://gradle-pitest-plugin.solidsoft.info/).
Running the gradle task `pitest` is already implemented in the `GradleTaskExecutor.kt`.
Pitest is configured within the `pitest` plugin configuration block.

The drawback is that we have no direct way of overwriting the configurations inside that block except for `additionalFeatures` and `targetTests` for which the gradle-pitest-plugin has implemented the `@Option()` property, making them overwritable.
To overwrite all the other settings, we need to provide a separate gradle plugin.
The gradle-pitest-plugin itself mentions the [gradle-override-plugin](https://github.com/nebula-plugins/gradle-override-plugin) to override settings via the command line, but it does not support complex datatypes like lists/sets/directories/...
Thus as a proof-of-concept plugin was added [here](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/tree/Experimental/41-research-pitest-running) to demonstrate how to override the gradle-pitest-plugin's configuration.

As of now it is able to overwrite
- reportDir as Directory
- targetClasses as a Set
- targetTests as a Set
- timestampedReports as a Boolean
- verbose as bool
- outputFormats as a Set
- threads as an Integer

Another benefit of providing a dedicated gradle-plugin is that it can handle extracting the current pitest configuration from gradle by providing a task.

### Drawbacks

- Need to maintain an additional plugin
- Users of PITmutationmate plugin need to include another plugin in their build.gradle[.kts]

### Advantages

- No need to parse pitest configuration
- No need to deal with classpaths etc (as opposed to running directly from the command line)
- Dedicated gradle-plugin can handle extracting the current pitest configuration from gradle

## Command line

Running PITest directly from the cli can be done like this:

```
java -cp <your classpath including pit jar and dependencies> \
    org.pitest.mutationtest.commandline.MutationCoverageReport \
    --reportDir <outputdir> \
    --targetClasses com.your.package.tobemutated* \
    --targetTests com.your.package.*
    --sourceDirs <pathtosource>
```

As noted by the PITest documentation though:
```
The command line jar, core pitest jar and either JUnit or TestNG will need to be on the classpath.
```

and
```
It recommended that you use one of the provided build system plugins instead of the command-line tool. The build plugins are easier to use and you are much less likely to encounter configuration problems.

Please only use the command-line tool if you have a really good reason to do so.
```

The issue with this approach is getting PITest's jars and its dependencies for the classpath.
Typically when using the gradle/maven plugins they take care of all the dependencies and where all those jars are located.
The issue for us is that there is no easy programmatic way to query gradle for a task's or a plugin's dependencies AND get their jar's locations (i haven't looked at maven for this matter).

For the projects classes and even tests, intellij provides an api to assemble classpaths but gradle just does not provide the same capabilities.

To get around this we need to either
- search the filesystem for the **correct** pitest dependency files (and we dont really know which versions are needed),
- have the user provide the paths to pitest and the dependencies (for example by manually adding a custom task we provide to their build.gradle),
- or provide a custom gradle plugin which can register those tasks we could use to get those dependencies.

TLDR on classpath:
We dont know where the pitest jar is and there is straight forward way to get this information.

### Drawbacks

- How to get a proper classpath for the testes classes and used tests?
- How to get the **complete** pitest configuration?
    - -> We would have to read and convert existing settings from - say gradle-pitest-plugin - to a valid commandline call.

### Advantages

- ~~**No need for extra plugin**~~ at least one option does require an extra plugin
- Might be easier to adapt to other build tools
- Easier way to give the user the ability to change detailed pitest run configuration options

## Recommendation

Given the classpath issues i would recommend using a gradle-plugin for overwriting the command line arguments to gradle-pitest-plugin.

## Maven

Maven might require changes to the POM to allow overwriting the configuration as it is mentioned [here](https://issues.apache.org/jira/browse/MNG-4979) that it does not support overwriting a set configuration in the POM.
It does provide an API but that has not yet been looked at in detail.
