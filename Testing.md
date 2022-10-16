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

### Using mulitple DB platforms

The following environment variables are exposed by HADES github actions configuration.

```
      CDM5_ORACLE_CDM_SCHEMA
      CDM5_ORACLE_OHDSI_SCHEMA
      CDM5_ORACLE_PASSWORD
      CDM5_ORACLE_SERVER
      CDM5_ORACLE_USER

      CDM5_POSTGRESQL_CDM_SCHEMA
      CDM5_POSTGRESQL_OHDSI_SCHEMA
      CDM5_POSTGRESQL_PASSWORD
      CDM5_POSTGRESQL_SERVER
      CDM5_POSTGRESQL_USER

      CDM5_SQL_SERVER_CDM_SCHEMA
      CDM5_SQL_SERVER_OHDSI_SCHEMA
      CDM5_SQL_SERVER_PASSWORD
      CDM5_SQL_SERVER_SERVER
      CDM5_SQL_SERVER_USER

      CDM5_REDSHIFT_CDM_SCHEMA
      CDM5_REDSHIFT_OHDSI_SCHEMA
      CDM5_REDSHIFT_PASSWORD
      CDM5_REDSHIFT_SERVER
      CDM5_REDSHIFT_USER

      CDM5_SPARK_USER
      CDM5_SPARK_PASSWORD
      CDM5_SPARK_CONNECTION_STRING
```

Using R options to set these will go a long way to allowing isolated testing.

### Designing tests for different platforms
Tests can take long periods to run on full cdms - using small, Eunomia style CDMS is great, in most cases, for testing SQL syntax errors. The objective should be for tests to fail as fast as possible, long running jobs slows progress and hogs resources.
However, testing on large synpuf datasets will give better coverage for more covariates and larger data frames.
Depending on the package, it may be desirable to perform longer running tests prior to release.

## Test fixtures
Using test fixtures (files you use for testing) within your testing framework should be stored in the `tests/testthat` directory rather than the `inst` folder of the package.
The exception to this rule is if these files are used in other packages as utilities.

## Using `devtools` for testing
`devtools::test()` probably won't work with your package if you are using `SqlRender` to load your SQL files in the `inst/sql_server/` folder.
You can fix this by adding a symbolic link to your base package (finding out why this is the case involves going into a long winded understanding of how shims work with `devtools::load_all()` - if you figure out a solution for `SqlRender::loadRenderTranslateSql` please make a PR - you will receive a beer for your troubles).
Creating this shortcut may make your life a little easier, but you will want to add it to your `.gitignore` file.