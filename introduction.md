---
title: "Introduction"
description: "Bulk load CSV files and arrays into Oracle from Laravel with SQL*Loader."
---

# Introduction

Laravel SQL Loader is a fluent wrapper around Oracle's `sqlldr` command. It writes the SQL*Loader control file, runs the command with the credentials of a Laravel database connection, and gives you the result and the log.

Use it when a file has too many rows to insert comfortably through Eloquent or the query builder.

<a name="features"></a>
## Features

- Load one file, several files or a wildcard path
- Map CSV headers to table columns, including dates and booleans
- Load a PHP array without creating a data file
- Load several tables in one run, with a condition for each table
- Add constants and SQL expressions to every row
- Build CSV files from arrays and Eloquent collections

<a name="how-it-works"></a>
## How It Works

1. You describe the input, the target table and the loading mode.
2. The package writes a control file to a Laravel filesystem disk.
3. It runs `sqlldr` on the machine where your PHP code is running.
4. SQL*Loader connects to Oracle, loads the rows and writes a log. Rejected rows go to a bad file.

The data file is read by the machine running PHP. It does not need to exist on the database server.

> [!IMPORTANT]
> SQL*Loader opens its own database session. It does not take part in a Laravel database transaction, and Eloquent events do not fire for loaded rows.

<a name="next-steps"></a>
## Next Steps

[Install the package](/docs/{{package}}/{{version}}/installation), then follow the [Quick Start](/docs/{{package}}/{{version}}/quick-start). Oracle's [SQL*Loader documentation](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/oracle-sql-loader.html) covers the control file syntax in full.

<a name="go-and-rust"></a>
## Go and Rust

These guides describe the PHP package. Separate packages are available for [Laravel for Go](/docs/{{package}}/{{version}}/go) and [Laravel for Rust](/docs/{{package}}/{{version}}/rust).

<a name="credits"></a>
## Credits

- [Arjay Angeles](https://github.com/yajra)
- [All Contributors](https://github.com/yajra/laravel-sql-loader/graphs/contributors)
