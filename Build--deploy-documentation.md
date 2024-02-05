* [1. Introduction](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#1-introduction)
    * [1.1. Purpose](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#11-purpose)  
    * [1.2. Scope](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#12-scope)
* [2. Prerequisites](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#2-prerequisites)
    * [2.1. Software Dependencies](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#21-software-dependencies)  
    * [2.2. GitHub Repository](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#22-github-repository)
* [3. Build Process](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#3-build-process)
    * [3.1. Clone Repository](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#31-clone-repository)  
    * [3.2. Gradle Build](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#32-gradle-build)  
    * [3.3. Run Tests](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#33-run-tests)  
    * [3.4. Create JAR File](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#34-create-jar-file)
* [4. Deploy/Publish](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#4-Deploy/Publish)
    * [4.1. GitHub Actions](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#41-github-actions)  
    * [4.2. Workflow Configuration](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#42-workflow-configuration)  
    * [4.3. Deployment Triggers](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#43-deployment-triggers)
* [5. Troubleshooting](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#5-troubleshooting)
    * [5.1. Build Issues](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#51-build-issues)  
    * [5.2. Deployment Issues](https://github.com/amosproj/amos2023ws02-pitest-ide-plugin/wiki/Build--deploy-documentation#52-deployment-issues)

# 1. Introduction

## 1.1 Purpose
This document provides step-by-step instructions for building and deploying/publishing our Kotlin based IntelliJ plugin using Gradle as a build tool.

## 1.2 Scope
The scope of this document covers the entire process from cloning the repository to publishing the plugin to the marketplace.

# 2. Prerequisites

## 2.1 Software Dependencies
Ensure the following software is installed on your machine:

- [Java JDK](https://www.oracle.com/java/technologies/javase-downloads.html)
- [Gradle](https://gradle.org/install/)

# 3. Build Process

## 3.1 Clone Repository
```bash
git clone <repository-url>
cd amos2023ws02-pitest-ide-plugin/pitmutationmate
```

## 3.2 Gradle Build
```bash
./gradlew build
```

## 3.3 Run Tests
```bash
./gradlew test
```

# 4. Deploy/Publish

## 4.1 Publishing the PIT MutationMate plugin to the JetBrains Marketplace
To deploy the plugin to the JetBrains Marketplace, you need to supply the Personal Access Token, which you can find on this project's JetBrains account. The account details can be requested from the members of the project. Once you have the token, set the following environment variable:
```bash
export PUBLISH_TOKEN=<your_token>
```
and publish the plugin via the gradle task:
```bash
cd amos2023ws02-pitest-ide-plugin/pitmutationmate
./gradlew publishPlugin
```

Please check JetBrains [Publishing a Plugin﻿](https://plugins.jetbrains.com/docs/intellij/publishing-plugin.html) documentation for more information and other ways of publishing the plugin. 

## 4.2 Publishing the companion Gradle plugin
Our IntelliJ plugin relies on a Gradle plugin which is also part of this project and can be found in `amos2023ws02-pitest-ide-plugin/pitmutationmate-override-plugin`. To publish this Gradle plugin, you will need a key and secret, which can be found in the this project's Gradle account. Account information can be requested from the members of the team. Once these have been retrieved, the Gradle plugin can be published via the gradle task:

```bash
cd amos2023ws02-pitest-ide-plugin/pitmutationmate-override-plugin
./gradlew publishPlugins -Pgradle.publish.key=<key> -Pgradle.publish.secret=<secret>
```

Please check Gradle's [Publishing Plugins](https://docs.gradle.org/current/userguide/publishing_gradle_plugins.html) documentation for more informations.

# 5. Troubleshooting
## 5.1 Build Issues
If the build fails, check the error messages and resolve any missing dependencies or configuration issues.

## 5.2 IDE Errors
1. If the override or the coverage-reporter plugin were changed run the gradle task `publishToMavenLocal`.
2. File/Repair IDE (you can do this for the sandbox-ide and the one you have installed locally)
3. File/Invalidate Caches (you can do this for the sandbox-ide and the one you have installed locally)
4. Delete all build, .gradle and .idea folders. (Also in the projects that you open with the sandbox-ide)
5. Delete the ~/.gradle/caches folder.
5. Check for updates in your IDEA and install them
6. Install the Android plugin in the sandbox-ide (for testing android projects)
