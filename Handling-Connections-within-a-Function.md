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