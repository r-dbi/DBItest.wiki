An R package that provides testing infrastructure for DBI backends like `RSQLite`, `RPostgres` and `RMySQL`.

# Intended usage

DBI backends add this package to their `Suggests` list, and call its functions from their `testthat` tests.

# Design goals

- Simplicity: Easy to use for authors of DBI backends
- Completeness: The entire feature set of DBI should be testable only through calls to this package
- Opt-out: There should be a way to opt out of certain tests (e.g., if a part of the DBI is not implemented)

# Interface

## Functions

It should be possible to run the entire test suite with one single function call. Example file (in `tests/testthat`):

```
DBItest::test_all(Driver(), connect_args = list(...))
```

Testing is tightly coupled with `testthat` -- the `test_all` function will call `testthat::context()` and `testthat::test_that()` as appropriate. Support for `RUnit` can be added later if necessary.

Running only parts of the test suite will be supported, via helper functions (`DBItest::test_xxx(drv, connect_args)`) and a function that takes an argument (`DBItest::test_some(drv, what, connect_args)`). In `test_some`, `what` can be a vector. This makes it easy to run the tests from a console when working on a backend.

The `connect_args` are queried from a global option by default.


## Opt-out

Opt-out is implemented using [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control). The DBI backends state which parts of DBI they support to what extent (and therefore can be tested). With this approach, the test logic is not coded explicitly into each backend, but queried as necessary. OLE DB and ODBC have similar facilities. For querying the information, a new function should be part of the DBI interface: `dbGetFeature`, signature: `DBIDriver, character` and, if necessary, `DBIConnection, character`. This function accepts a property name and returns a value, which can theoretically depend on the connection. Unknown properties should return a default value (NULL or NA) to allow further extensions. The list of valid properties is part of the DBI specification.


# What is tested

## Interface compliance

As in `DBI::dbiCheckCompliance`.

## Driver

- `dbConnect`: Implicitly
- `dbUnloadDriver`: Not tested
- `dbGetInfo`
    - Are necessary elements present?
- `dbListConnections`
    - Is list of connections changed when connection is made?
- `dbDataType`
    - Is there an equivalent for each R data type (logical, integer, numeric, date, character, ...)

## Connection

- `dbDisconnect`: When testing `dbListConnections`
- `dbGetInfo`
    - Are necessary elements present?
- `dbSendQuery`
- `dbGetException`
- `dbListResults`
- `dbListFields`
- `dbListTables`
- `dbReadTable`
- `dbWriteTable`
- `dbExistsTable`
- `dbRemoveTable`
- `dbBegin`
- `dbCommit`
- `dbRollback`
- `dbIsValid`
- `dbQuoteString`
- `dbQuoteIdentifier`

## Result
- `dbIsValid`
- `dbFetch`
- `dbClearResult`
- `dbColumnInfo`

# Other features

- Character encoding

# Not tested

- `dbConnect` and `dbDisconnect`

# Open questions

- `test_all()` and `test_some()`, or `test()` with optional argument?
- 
- Licensing? Copyright holder?
