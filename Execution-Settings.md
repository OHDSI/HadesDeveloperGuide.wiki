## Execution settings object

Information about the database that holds the omop data is required in all OHDSI software. Aspects of the execution settings include (but are not limited to): connection details, cdm schema, vocabulary schema, write schema, the cohort table, the cdm version, the study name and the database id. This list can be extended to handle other important details of the execution. Providing a consensus input for the execution settings would provide users clear expectations on how to use a HADES function and provide developers a clear starting point for functions that enables connections using pipes. 

This can be confusing for the user to differentiate between the correct naming convention of the tables. The inconsistent can also cause a problem when attempting to debug. We propose the solution of providing all details required for the execution to be set in one object called the execution_settings. The purpose is to condense the details for the execution into one entry as a formal class that makes function signatures less verbose and consistent across HADES functions. 


```
#Current
result <- hadesFunction(connectionDetails, cdmDatabaseSchema, vocabularyDatabaseSchema, cohortDatabaseSchema,...)

#Proposed
result <- hadesFunction(execution_settings)
```

## Disconnection Convention

many functions requires some sort of connection to the database that holds omop data. Any function that spawns a connection to the database through Database Connector **must** always use on.exit to disconnect at the end of the function. The reason for this is you do not loose open connections to the database and is generally desirable tidiness. 


Example:

```
#example with a connection input
hadesFunction <- function(connection,...) {

  on.exit(DatabaseConnector::disconnect(connection))
  
  # all my fancy code below

}

#example with a connectionDetails input
hadesFunction <- function(connectionDetails,...) {
  
  
  connection <- DatabaseConnector::connect(connectionDetails)
  on.exit(DatabaseConnector::disconnect(connection))
  
  # all my fancy code below

}
```