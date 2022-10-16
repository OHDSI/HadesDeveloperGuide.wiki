## What makes a good unit test?
As a rule, every function that is exported by the package should have unit tests that cover all permutations of inputs.
Any complex functions within a package that are private should also be extensively tested.

An example of bad practice is writing a function that calls dozens of other functions, but not testing the internal calls.
This makes it very difficult to change a project and debug it because one side benefit of automated testing is that tests themselves define the behaviour of a package.

## Different database platforms
When testing queries testing on as many database platforms as possible is highly reccomended. It is unlikely that you have the capability to do this internally. For OHDSI, at the time of writing, we have github actions tests enabled for:

* Redshift
* Oracle
* Postgres
* sql server
* sqlite

If you are reading this, and use another platform from a major vendor (or work for said major vendor) please consider helping us improve this list.