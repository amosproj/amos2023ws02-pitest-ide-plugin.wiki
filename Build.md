# Requirements
Java Version: >= 17.0.1 and < 21.0.0

# Build
To build the plugin, run the following from the `pitmutationmate` directory:

```
./gradlew build
```

# Test
To test the plugin, run the following from the `pitmutationmate` directory:


```
./gradlew runIDE
```
This will open a Java Application simulating the IntelliJ IDE. From there, open a Pitest project (a simple example Pitest project can be found [here](https://github.com/e-solutions-GmbH/pitest-gradle-sample)). The pitmutationmate plugin features should now be able to be tested.