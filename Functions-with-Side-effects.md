As a general rule, across the OHDSI space, we would generally like to know what side effects are.
In the programming space, a side-effect is some operation that is done by a function that is not returned.
Currently, we have not adopted any best practices across our packages for how this happens (and for most of our packages this happens a lot).

Though not easy to generalise through an API it is possible to require that functions that act primarily for their side effects should do so in a way that actually provides meaningful information.
This will significantly improve interoperability between packages as an input can be modified and piped in to other function calls in a manner that is understandable and consistent.

For example, `CohortGenerator`, which most utility functions are called for their side effects (`createCohortTables`, `generateCohortDefinition` etc).
create cohort tables takes the cohort tables object and, as a side effect, creates these tables. 
It then just returns null - to track changes it would be desirable for the function to return that these side effects have been completed.
(This may seem trivial but there could be a failure caused by a table name collison or network failure that means this function creates some tables but not others).

Running `generateCohortDefinitionSet` is more severe in its side effect because it may or may not create and populate certain tables and may or may not stop when generation fails (`stopOnError` is a parameter). The calling function may or may not be using incremental mode,  and the incremental operation is itself a side effect of the function.
In this case, modifying the calling object "cohortDefinitionSet" to include the steps that have been computed would be passable to the calling function.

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
# BETTER EXAMPLE
createMyTempTables <- function(connection, tablesToCreate) {
    checkmate::assert_data_frame(tablesToCreate, ...)
    tablesToCreate$created <- FALSE

    if ("table1" %in% tablesToCreate$tables) {
    # Create table 1
    ...
      tablesToCreate[tablesToCreate$table == "table1", ]$created <- TRUE
    } 

    if ("table2" %in% tablesToCreate$tables) {
    # Create table 2
    ...
      tablesToCreate[tablesToCreate$table == "table2", ]$created <- TRUE
    }
    invisible(tablesToCreate)
}

```
Now we can easily find out what the side-effects of our intervention was by inspecting the returned value.
This can also be passed to another function (perhaps in a different package) that now only needs to verify its input - (e.g.)

```
tablesToCreate <- data.frame(table=c("t_1", "t_2"))
createdTables <- createMyTempTables(connection, tablesToCreate)
doThingsWithCreatedTables(createdTables)
```

# Proposal:
Exposed functions that produce side effects should return an invisible object (list, data.frame, string) that describes what they actually did.