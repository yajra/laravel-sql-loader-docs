---
title: "Laravel for Go"
description: "Load CSV files and rows into Oracle with SQL*Loader from Laravel for Go."
---

# Laravel for Go

`go.yajrabox.com/sqlloader` brings SQL*Loader to [Laravel for Go](https://github.com/laravel/go-framework). It generates the same control files as the PHP package.

This page covers version 0.1. See [pkg.go.dev](https://pkg.go.dev/go.yajrabox.com/sqlloader) for the full API and [GitHub](https://github.com/yajra/laravel-sql-loader-go) for the source.

<a name="requirements"></a>
## Requirements

- Go 1.27 or higher
- Laravel for Go 0.5 or higher
- [Oracle for Go](https://github.com/yajra/laravel-oracle-go), which supplies the database connection
- Oracle Instant Client with the Tools package, which contains `sqlldr`. See [Install SQL*Loader](/docs/{{package}}/{{version}}/installation#install-sqlldr)

<a name="installation"></a>
## Installation

```bash
go get go.yajrabox.com/sqlloader go.yajrabox.com/oracle/oci
```

Register the Oracle and SQL Loader packages in `bootstrap/app.go`:

```go
import (
    laravel "go.laravel.com"
    "go.laravel.com/db"
    "go.yajrabox.com/oracle"
    "go.yajrabox.com/oracle/oci"
    "go.yajrabox.com/sqlloader"
)

func Options() laravel.Options {
    return laravel.Options{
        Drivers:   []db.Driver{oci.Driver},
        Packages:  []laravel.Package{oracle.New(), sqlloader.New()},
        Configure: oracle.Configure,
    }
}
```

<a name="configuration"></a>
## Configuration

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `SQL_LOADER_CONNECTION` | `oracle` | Oracle connection |
| `SQL_LOADER_PATH` | `/usr/local/bin/sqlldr` | Path to the SQL*Loader command |
| `SQL_LOADER_DISK` | `local` | Local disk for control files and logs |
| `SQL_LOADER_CHARACTERSET` | `AL32UTF8` | Character set of the input data |

An empty environment variable counts as unset. To leave out the `CHARACTERSET` clause, change the setting in code:

```go
sqlloader.New(func(c *sqlloader.Config) {
    c.Characterset = ""
})
```

<a name="quick-start"></a>
## Quick Start

This handler writes a CSV file and loads it into an existing `employees` table:

```go
import (
    "time"

    "go.laravel.com/storage"
    "go.laravel.com/web"
    "go.yajrabox.com/sqlloader"
)

func importEmployees(r *web.Request) *web.Response {
    path, err := storage.Use("local").Path(r, "employees.csv")
    if err != nil {
        return web.Fail(err)
    }

    err = sqlloader.CreateCSV(path).
        Headers("name", "dept_id", "created_at").
        Insert([][]any{
            {"John Doe", 1, time.Now()},
            {"Jane Doe", 2, time.Now()},
        }).
        Close()
    if err != nil {
        return web.Fail(err)
    }

    loader := sqlloader.Make().
        InFile(path).
        DateFormat("YYYY-MM-DD HH24:MI:SS").
        WithHeaders().
        Into("employees")
    if _, err := loader.Execute(r); err != nil {
        return web.Fail(err)
    }
    if !loader.Successful() {
        return web.Text("Some rows were not loaded").WithStatus(422)
    }

    return web.Text("Loaded")
}
```

The repository has a [complete example application](https://github.com/yajra/laravel-sql-loader-go/tree/main/examples/laravel).

<a name="errors-and-results"></a>
## Errors and Results

Chained methods keep the first error and return it from `Execute`. An error means that the load was invalid, `sqlldr` could not start or the run timed out.

A nonzero exit code is a result, not an error. SQL*Loader exits with `2` when it rejects some rows and keeps the others, so always check `Successful`. See [Exit Codes](/docs/{{package}}/{{version}}/execution#exit-codes).

```go
if _, err := loader.Execute(ctx); err != nil {
    return err
}
if !loader.Successful() {
    slog.WarnContext(ctx, "Rows were not loaded", "logs", loader.Logs())
}
```

> [!NOTE]
> Logs can contain values from rejected rows. Take care where you store or display them.

`Debug` and the errors from `Execute` hide the database password. It is still visible in the process list while a load runs.

> [!WARNING]
> The process result from `Execute` and `Result` does not hide the password. Do not log the result, its `Command` or the error from `EnsureSuccessful`.

<a name="input-files"></a>
## Input Files

Call `InFile` once for each file. Paths may contain `*` and `?`. Use `InFileWith` to choose the bad and discard files:

```go
loader := sqlloader.Make("errors=100").
    InFileWith(sqlloader.InputFile{
        Path:        path,
        BadFile:     "/data/employees.bad",
        DiscardFile: "/data/employees.dsc",
    }).
    Into("employees", "name", "dept_id")
```

`WithHeaders` replaces the options with `skip=1`. To combine them, call `Options` afterward and include `skip=1`:

```go
loader := sqlloader.Make().
    InFile(path).
    WithHeaders().
    Options("skip=1", "errors=100").
    Into("employees")
```

Headers are [mapped to columns](/docs/{{package}}/{{version}}/csv-headers#column-mapping) as they are in PHP.

<a name="rows"></a>
## Load Rows from Memory

```go
loader := sqlloader.Make().
    BeginData([][]any{
        {"John", 1},
        {"Jim, K", 2},
    }).
    Mode(sqlloader.Truncate).
    Into("employees", "name", "dept_id")
```

> [!WARNING]
> `Append` is the default mode. `Replace` and `Truncate` remove the existing rows first. `Insert` fails if the table has rows.

<a name="tables"></a>
## Tables and Columns

Column names can be followed by any SQL*Loader [field definition](/docs/{{package}}/{{version}}/tables#column-definitions). Use `IntoWith` to change the separator, condition or format:

```go
loader := sqlloader.Make().
    InFile(path).
    Constants("file_id CONSTANT 1").
    IntoWith("employees", func(t *sqlloader.Table) {
        t.TerminatedBy = "|"
        t.When = "dept_id = '1'"
    }, "name", "dept_id")
```

Call `Connection`, `DateFormat`, `Constants` and `WithHeaders` before the `Into` calls they should affect.

<a name="methods"></a>
## Available Methods

| Method | Purpose |
| --- | --- |
| `Make(options...)`, `Options(options...)` | Set the SQL*Loader options |
| `InFile(path)`, `InFileWith(file)` | Add an input file |
| `BeginData(rows)` | Load rows from memory |
| `WithHeaders()` | Read columns from the CSV header |
| `Into(table, columns...)`, `IntoWith(table, configure, columns...)` | Add a target table |
| `Mode(mode)` | `Append`, `Replace`, `Truncate` or `Insert` |
| `Constants(fields...)` | Add constants and expressions |
| `DateFormat(format)` | Set the date format |
| `Characterset(name)`, `Connection(name)`, `Disk(name)` | Override a setting for one load |
| `As(name)` | Name the control file |
| `LogsTo(path)` | Choose where the log is written. The directory must exist |
| `Timeout(duration)` | Limit the run. The default is one hour and `0` removes the limit |
| `DeleteFilesAfterRun()` | Delete the control file and log and, **if the load was successful, the input, bad and discard files** |
| `Execute(ctx)` | Run the load |
| `Result()`, `Successful()`, `Output()`, `ErrorOutput()`, `Logs()` | Inspect a finished load |
| `ControlFile(ctx)`, `Debug(ctx)` | Inspect a load without running it |

Use `CreateCSV` to start a new file, `AppendCSV` to add rows to an existing one and `CSVHeaders` to read the first row.

<a name="differences"></a>
## Differences from PHP

- A missing `sqlldr` is always an error. In PHP it can be an exit code.
- The connection's TNS alias or service name is used when it has one.
- The process result contains the database password. PHP hides it in `command()` and in the exception from `throw()`.
