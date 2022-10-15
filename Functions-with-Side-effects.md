As a general rule, across the OHDSI space, we would generally like to know what side effects are.
Currently, we have not adopted any standards across our packages for how this happens.
Though not easy to generalise through an API it is possible to require that functions that act primarily for their side effects should do so in a way that actually provides meaningful information.
This will significantly improve interoperability between packages.

For example, `CohortGenerator`, which most utility functions are called for their side effects (`createCohortTables`, `generateCohortDefinition` etc).
create cohort tables takes the cohort tables object and, as a side effect, creates these tables. 
It then just returns null - to track changes it would be desirable for the function to return that these side effects have been completed.
(This may seem trivial but there could be a failure caused by a table name collison or network failure that means this function creates some tables but not others).

Running `generateCohortDefinitionSet` is more severe in its side effect because it may or may not create and populate certain tables and may or may not stop when generation fails (`stopOnError` is a parameter). The calling function may or may not be using incremental mode,  and the incremental operation is itself a side effect of the function.

For the calling function or package it would be desirable to return an object that is not `NULL` that specifies the operations that have completed.

As a convention, this should be returned as `invisible` by R as it is rare that this object is cared about by a user and it should not print to the session if called directly.


An example function with unknown side-effects is as follows:

```
#' Creates temporary tables for use elsewhere
# BAD EXAMPLE
createMyTempTables <- function(connection, tablesToCreate) {
    if ("table1" %in% tablesToCreate) {
    # Create table 1
    ...
    } 

    if ("table2" %in% tablesToCreate) {
    # Create table 2
    ...
    }
    NULL 
}

#' Creates temporary tables for use elsewhere
# GOOD EXAMPLE
createMyTempTables <- function(connection, "table1" %in% tablesToCreate) {
    if ("table1" %in% tablesToCreate) {
    # Create table 1
    ...
      tablesToCreate$table1$created <- TRUE
    } 

    if ("table2" %in% tablesToCreate) {
    # Create table 2
    ...
      tablesToCreate$table1$created <- TRUE
    }
    invisible(tablesToCreate)
}

```
Now we know what the side-effects of our intervention was.
