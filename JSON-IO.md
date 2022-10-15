## Saving an object to JSON

Because everything R is a vector, serializing to JSON has no immediate solution.
This can create inconsistency when reading and writing.
All Hades packages should agree on the standard to use a common library (jsonlite) with consistent parameters that are used across packages to allow interoperability outside of R and between different packages:

```
 pretty = TRUE, force = TRUE, null = "null", auto_unbox = TRUE
```


`ParrallelLogger` already exposes this functionality:
```
#' Convert a settings object to a JSON string
#'
#' @details
#' Convert a settings object to a JSON string, using pretty formatting and preserving object classes
#' and attributes.
#'
#' @param object   R object to be converted.
#'
#' @return
#' A JSON string representing the R object.
#'
#' @export
convertSettingsToJson <- function(object) {
  object <- convertAttrToMember(object)
  json <- jsonlite::toJSON(object, pretty = TRUE, force = TRUE, null = "null", auto_unbox = TRUE)
  return(json)
}

```

Proposal: adopt this usage in all packages as a common function:

```
#' Save a settings object as JSON file
#'
#' @details
#' Save an object as a JSON file, using pretty formatting and preserving object classes and
#' attributes.
#'
#' @param object     R object to be saved.
#' @param fileName   File name where the object should be saved.
#'
#' @export
saveJson <- function(object, fileName) {
  fileName <- normalizePath(fileName, mustWork = FALSE)
  json <- convertSettingsToJson(object)
  write(json, fileName)
}
```

Where creating classes that are intended to be serialized (e.g. S3, S4) consideration of this should be well defined.
There should be no ambiguity as to where an item is interpreted as a javascript array or variable. 
This is not interoperable outside of R.

Furthermore, tables and data.frames should be serialised consistently across all packages.
