## Mutation Testing
**Definition:** 
Mutation testing is a software testing technique where the source code is intentionally modified (mutated) to create faulty versions (mutants) of the program.

**Purpose:** 
To evaluate the effectiveness of test suites by determining if they can detect the introduced faults, thereby ensuring high test coverage and identifying weak spots in testing. (Testing the Tests)

**Creation of Mutants:** 
Common mutations include changing arithmetic operators, negating conditions, or deleting lines of code.

**Evaluation:** 
If a test suite detects a mutation (i.e., the mutant produces different output or behavior than the original program), the mutant is considered "killed." If not, the mutant "survives."

**Outcome:** 
The mutation score is the ratio of killed mutants to the total number of mutants. A higher score indicates a more effective test suite, while surviving mutants highlight areas where testing can improve.

**Example:**<br />
 
Code:<br />
`def add(a, b): return a + b`<br />  

Tests:<br />
`def test_add1(): assert add(0, 0) == 0`<br />   

Mutated Code (change + to -):<br /> 
`def add(a, b): return a - b`<br /> 

Now in this case the Mutant will pass the test and thus survives. We than now we have to improove our tests, for example by adding and econd test case.
