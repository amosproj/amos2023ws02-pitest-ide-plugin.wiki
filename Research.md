## Mutation Testing
**Definition:** 
Mutation testing is a software testing technique where the source code is intentionally modified (mutated) to create faulty versions (mutants) of the program.

**Purpose:** 
To evaluate the effectiveness of test suite by determining if the tests can detect the introduced faults, thereby ensuring high test coverage and identifying weak spots in testing. (Testing the Tests)

**Creation of Mutants:** 
Mutants are the modified versions of the source code. They typically involve small changes, like replacing operators, modifying conditionals, or deleting lines of code.

**Evaluation:** 
When a test case fails on a mutant (i.e., the mutant produces different output or behavior than the original program), it is said to have been "killed." This indicates that the test case has detected the mutation, and it is considered a positive outcome. If a mutant is not detected by any test case, it is considered "surviving." This suggests that there might be an issue with your test suite because it failed to identify a potentially problematic mutation.

**Outcome:** 
The mutation score is the ratio of killed mutants to the total number of mutants. A higher score indicates a more effective test suite, while surviving mutants highlight areas where testing can improve.

**Example:**<br />
 
Code:<br />
`def add(a, b): return a + b`<br />  

Tests:<br />
`def test_add1(): assert add(0, 0) == 0`<br />   

Mutated Code (change + to -):<br /> 
`def add(a, b): return a - b`<br /> 

In this case, the mutant will pass the test and survive. We now need to improve our tests, for example by adding a second test case:
<br /> `assert add(3, 5) == `<br /> 