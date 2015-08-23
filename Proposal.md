An R package that provides testing infrastructure for DBI backends like `RSQLite`, `RPostgres` and `RMySQL`.

# Intended usage

DBI backends add this package to their `Suggests` list, and call its functions from their `testthat` tests.

# Design goals

- Simplicity: Simple to use for authors of DBI backends
- Completeness: The entire feature set of DBI should be testable only through calls to this package
- Opt-out: There should be a way to opt out of certain tests (e.g., if a part of the DBI is not implemented)

# Interface

The connection to the database should be established by the caller -- there is no need to replicate `dbConnect()` functionality. 

It should be possible to run the entire test suite with one single function call. This makes using the `DBItest` package for testing as simple as adding a file with the following contents to `tests/testthat`:

```
DBItest::test_all()
```


# Other features

- Character encoding

# Open questions

- Licensing? Copyright holder?
