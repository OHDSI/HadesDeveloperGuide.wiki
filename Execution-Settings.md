# Execution Settings

Information about the database that holds the omop data is required in all OHDSI software. Aspects of the execution settings include (but are not limited to): connection details, cdm schema, vocabulary schema, write schema, the cohort table, the cdm version, the study name and the database id. This list can be extended to handle other important details of the execution. Providing a consensus input for the execution settings would provide users clear expectations on how to use a HADES function and provide developers a clear starting point for functions that enables connections using pipes. 

This can be confusing for the user to differentiate between the correct naming convention of the tables. The inconsistent can also cause a problem when attempting to debug. We propose the solution of providing all details required for the execution to be set in one object called the execution_settings. The purpose is to condense the details for the execution into one entry as a formal class that makes function signatures less verbose and consistent across HADES functions. 


`
#Current
result <- hadesFunction(connectionDetails, cdmDatabaseSchema, vocabularyDatabaseSchema, cohortDatabaseSchema,...)

#Proposed
result <- hadesFunction(execution_settings)
`