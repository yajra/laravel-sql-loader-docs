---
title: "Input Files"
description: "Load one or more data files and pass options to SQL*Loader."
---

# Input Files

<a name="single-file"></a>
## Load a File

```php
$loader->inFile(storage_path('app/employees.csv'));
```

Use an absolute path. An `InvalidArgumentException` is thrown if the file does not exist.

<a name="multiple-files"></a>
## Load Several Files

Call `inFile` once for each file:

```php
$loader
    ->inFile(storage_path('app/employees-1.csv'))
    ->inFile(storage_path('app/employees-2.csv'))
    ->into('employees', ['name', 'dept_id']);
```

All files feed the same table definitions. Use separate loaders to load unrelated files into different tables.

<a name="wildcards"></a>
## Wildcard Paths

SQL*Loader expands `*` and `?` in the file name:

```php
$loader
    ->inFile(storage_path('app/employees/*.csv'))
    ->into('employees', ['name', 'dept_id']);
```

Unless you call `withHeaders`, the package does not check whether a wildcard matches any files. See [Headers with Several Files](/docs/{{package}}/{{version}}/csv-headers#several-files) before combining a wildcard with `withHeaders`.

<a name="bad-and-discard-files"></a>
## Bad and Discard Files

SQL*Loader writes rejected rows to a bad file. By default it sits beside the data file and has a `.bad` extension. Rows that match no `when` condition can be saved to a discard file.

```php
$loader->inFile(
    path: storage_path('app/employees.csv'),
    badFile: storage_path('app/employees.bad'),
    discardFile: storage_path('app/employees.dsc'),
    discardMax: '100',
);
```

| Argument | Control file clause | Purpose |
| --- | --- | --- |
| `path` | `INFILE` | Data file or wildcard path |
| `badFile` | `BADFILE` | File for rejected rows |
| `discardFile` | `DISCARDFILE` | File for rows that match no table |
| `discardMax` | `DISCARDMAX` | Number of discards allowed before the load stops |
| `osFileProcClause` | Text after the file name | File processing options, such as a record format |

For example, `osFileProcClause` can set a custom record terminator:

```php
$loader->inFile($path, osFileProcClause: "str '|\\n'");
```

<a name="options"></a>
## SQL*Loader Options

Pass [command options](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/oracle-sql-loader-commands.html) that are allowed in the control file's `OPTIONS` clause:

```php
use Yajra\SQLLoader\SQLLoader;

$loader = SQLLoader::make(['skip=1', 'errors=100']);

// Or on an existing loader
$loader->options(['skip=1', 'errors=100']);
```

Common options are:

| Option | Purpose |
| --- | --- |
| `skip=1` | Skip records at the start of the input |
| `load=1000` | Stop after this many records |
| `errors=100` | Number of rejected rows to allow. The SQL*Loader default is 50 |
| `rows=5000` | Rows in each batch for a conventional load |
| `direct=true` | Use a direct path load |

> [!WARNING]
> `options` replaces the whole list. `withHeaders` also replaces it, with `skip=1`. To combine them, call `options` after `withHeaders` and include `skip=1` yourself.

```php
$loader
    ->inFile($path)
    ->withHeaders()
    ->options(['skip=1', 'errors=100'])
    ->into('employees');
```
