---
title: "Laravel for Rust"
description: "Load CSV files and rows into Oracle with SQL*Loader from Laravel for Rust."
---

# Laravel for Rust

The `laravel-sql-loader` crate brings SQL*Loader to [Laravel for Rust](https://github.com/laravel/rust-framework). It generates the same control files as the PHP package.

This page covers version 0.1. See [docs.rs](https://docs.rs/laravel-sql-loader/latest/laravel_sql_loader/) for the full API and [GitHub](https://github.com/yajra/laravel-sql-loader-rust) for the source.

<a name="requirements"></a>
## Requirements

- Rust 1.99 or higher
- Laravel for Rust 0.5
- [Oracle for Rust](https://github.com/yajra/laravel-oracle-rust) 0.3, which supplies the database connection
- Oracle Instant Client with the Tools package, which contains `sqlldr`. See [Install SQL*Loader](/docs/{{package}}/{{version}}/installation#install-sqlldr)

<a name="installation"></a>
## Installation

```bash
cargo add laravel-sql-loader laravel-oracle-rust
```

Register both providers:

```rust
use laravel::{Application, foundation::ApplicationBuilder};
use laravel_oracle::OracleServiceProvider;
use laravel_sql_loader::SqlLoaderServiceProvider;

fn configure() -> ApplicationBuilder {
    Application::configure().with_providers(|providers| {
        providers.add(OracleServiceProvider);
        providers.add(SqlLoaderServiceProvider);
    })
}
```

<a name="configuration"></a>
## Configuration

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `SQL_LOADER_CONNECTION` | `oracle` | Name of the default connection |
| `SQL_LOADER_PATH` | `/usr/local/bin/sqlldr` | Path to the SQL*Loader command |
| `SQL_LOADER_DISK` | `local` | Local disk for control files and logs |
| `SQL_LOADER_CHARACTERSET` | `AL32UTF8` | Character set of the input data |

The default connection uses the Oracle provider's `DB_*` settings. Use `with_config` to add another connection or leave out the `CHARACTERSET` clause:

```rust
use laravel::foundation::ApplicationBuilder;
use laravel_oracle::OracleConfig;
use laravel_sql_loader::SqlLoaderConfig;

fn configure_loader(app: ApplicationBuilder) -> ApplicationBuilder {
    app.with_config(|config, _| {
        let backup = OracleConfig {
            host: "backup.example.com".into(),
            ..config.section::<OracleConfig>().clone()
        };

        let loader = config.section_mut::<SqlLoaderConfig>();
        loader.connections.insert("backup".into(), backup);
        loader.characterset = None;
    })
}
```

<a name="quick-start"></a>
## Quick Start

Inject `SqlLoader` into a handler, job or command. This handler writes a CSV file and loads it into an existing `employees` table:

```rust
use laravel::{container::Inject, now, storage};
use laravel_sql_loader::{CsvFile, SqlLoader, row};

async fn import(loader: Inject<SqlLoader>) -> laravel::Result<String> {
    let path = storage::disk("local")?
        .path("employees.csv")?
        .expect("the local disk has paths");

    CsvFile::create(&path)?
        .headers(["name", "dept_id", "created_at"])?
        .insert([
            row!["John Doe", 1, now()],
            row!["Jane Doe", 2, now()],
        ])?;

    let mut load = loader
        .make()
        .in_file(path.to_string_lossy())
        .date_format("YYYY-MM-DD HH24:MI:SS")
        .with_headers()
        .into_table("employees", []);
    load.execute().await?;

    if !load.successful() {
        return Err(laravel::abort(422));
    }

    Ok("Loaded".into())
}
```

The repository has a [complete example application](https://github.com/yajra/laravel-sql-loader-rust/tree/main/examples/employees).

<a name="errors-and-results"></a>
## Errors and Results

Chained methods keep the first error and return it from `execute`. An error means that the load was invalid, `sqlldr` could not start or the run timed out.

A nonzero exit code is a result, not an error. SQL*Loader exits with `2` when it rejects some rows and keeps the others, so always check `successful`. See [Exit Codes](/docs/{{package}}/{{version}}/execution#exit-codes).

```rust
load.execute().await?;

if !load.successful() {
    tracing::warn!(logs = load.logs(), "Rows were not loaded");
}
```

> [!NOTE]
> Logs can contain values from rejected rows. Take care where you store or display them.

`debug` and the errors from `execute` hide the database password. It is still visible in the process list while a load runs.

> [!WARNING]
> The process result from `execute` and `result` does not hide the password. Do not log the result, its `command()` or the error from `ensure_successful`.

<a name="input-files"></a>
## Input Files

Call `in_file` once for each file. Paths may contain `*` and `?`. Use `in_file_with` to choose the bad and discard files:

```rust
let mut load = loader
    .make()
    .options(["errors=100"])
    .in_file_with(InputFile {
        bad_file: Some("/data/employees.bad".into()),
        discard_file: Some("/data/employees.dsc".into()),
        ..InputFile::new("/data/employees.csv")
    })
    .into_table("employees", ["name", "dept_id"]);
```

`with_headers` replaces the options with `skip=1`. To combine them, call `options` afterward and include `skip=1`:

```rust
let mut load = loader
    .make()
    .in_file("/data/employees.csv")
    .with_headers()
    .options(["skip=1", "errors=100"])
    .into_table("employees", []);
```

Headers are [mapped to columns](/docs/{{package}}/{{version}}/csv-headers#column-mapping) as they are in PHP.

<a name="rows"></a>
## Load Rows from Memory

The `row!` macro lets a row contain values of different types:

```rust
let mut load = loader
    .make()
    .begin_data([row!["John", 1], row!["Jim, K", 2]])
    .mode(Mode::Truncate)
    .into_table("employees", ["name", "dept_id"]);
```

> [!WARNING]
> `Mode::Append` is the default. `Replace` and `Truncate` remove the existing rows first. `Insert` fails if the table has rows.

<a name="tables"></a>
## Tables and Columns

Column names can be followed by any SQL*Loader [field definition](/docs/{{package}}/{{version}}/tables#column-definitions). Use `into_table_with` to change the separator, condition or format:

```rust
let mut load = loader
    .make()
    .in_file("/data/employees.csv")
    .constants(["file_id CONSTANT 1"])
    .into_table_with("employees", ["name", "dept_id"], |table| {
        table.terminated_by = Some("|".into());
        table.when = Some("dept_id = '1'".into());
    });
```

Call `connection`, `date_format`, `constants` and `with_headers` before the `into_table` calls they should affect.

<a name="methods"></a>
## Available Methods

| Method | Purpose |
| --- | --- |
| `options(options)` | Set the SQL*Loader options |
| `in_file(path)`, `in_file_with(file)` | Add an input file |
| `begin_data(rows)` | Load rows from memory |
| `with_headers()` | Read columns from the CSV header |
| `into_table(table, columns)`, `into_table_with(table, columns, configure)` | Add a target table |
| `mode(mode)` | `Append`, `Replace`, `Truncate` or `Insert` |
| `constants(fields)` | Add constants and expressions |
| `date_format(format)` | Set the date format |
| `characterset(name)`, `connection(name)`, `disk(name)` | Override a setting for one load |
| `control_file_name(name)` | Name the control file |
| `logs_to(path)` | Choose where the log is written. The directory must exist |
| `timeout(duration)`, `forever()` | Limit the run. The default is one hour |
| `delete_files_after_run()` | Delete the control file and log and, **if the load was successful, the input, bad and discard files** |
| `execute()` | Run the load |
| `result()`, `successful()`, `output()`, `error_output()`, `logs()` | Inspect a finished load |
| `control_file()`, `debug()` | Inspect a load without running it |

Use `CsvFile::create` to start a new file, `CsvFile::append_to` to add rows to an existing one and `csv_headers` to read the first row.

<a name="differences"></a>
## Differences from PHP

- A missing `sqlldr` is always an error. In PHP it can be an exit code.
- The connection's TNS alias or service name is used when it has one.
- The process result contains the database password. PHP hides it in `command()` and in the exception from `throw()`.
