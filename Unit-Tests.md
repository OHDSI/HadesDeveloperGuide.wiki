## What makes a good unit test?
As a rule, every function that is exported by the package should have unit tests that cover all permutations of inputs.
Any complex functions within a package that are private should also be extensively tested.

An example of bad practice is writing a function that calls dozens of other functions, but not testing the internal calls.
This makes it very difficult to change a project and debug it because one side benefit of automated testing is that tests themselves define the behaviour of a package.