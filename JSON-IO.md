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

Resolving this issue is actually non-trivial without json schema usage. 
For that reason the `jsonvalidate` package is desired which will resolve any ambiguity by formally using json schemas.

## Reading JSON IO

Tables and data.frames should be serialised consistently across all packages.
This is handled in ParallellLogger:

```
#' Converts a JSON string to a settings object
#'
#' @details
#' Converts a JSON string generated using the \code{\link{convertSettingsToJson}} function to a
#' settings object, restoring object classes and attributes.
#'
#' @param json   A JSON string.
#'
#' @return
#' An R object as specified by the JSON.
#'
#' @export
convertJsonToSettings <- function(json) {
  object <- jsonlite::fromJSON(json, simplifyVector = TRUE, simplifyDataFrame = FALSE)
  object <- convertMemberToAttr(object)
  object <- restoreDataFrames(object)
  return(object)
}

#' Load a settings object from a JSON file
#'
#' @details
#' Load a settings object from a JSON file, restoring object classes and attributes.
#'
#' @param fileName   Name of the JSON file to load.
#'
#' @return
#' An R object as specified by the JSON.
#'
#' @export
loadSettingsFromJson <- function(fileName) {
  fileName <- normalizePath(fileName)
  if (!file.exists(fileName))
    stop(sprintf("File '%s' not found", fileName))
  json <- readChar(fileName, file.info(fileName)$size)
  object <- convertJsonToSettings(json)
  return(object)
}

restoreDataFrames <- function(object) {
  if (is.list(object)) {
    if (length(object) > 0) {
      if (is(object[[1]], "data.frame")) {
        object <- do.call("rbind", object)
      } else {
        for (i in 1:length(object)) {
          if (!is.null(object[[i]])) {
            object[[i]] <- restoreDataFrames(object[[i]])
          }
        }
      }
    }
  }
  return(object)
}
```

Proposal: rename these function to `loadJson` and `fromJson`.

