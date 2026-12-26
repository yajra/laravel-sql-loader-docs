---
title: "CSV Headers"
description: "Map CSV headers to Oracle columns with date and boolean detection."
---

# CSV Headers

`withHeaders` reads the first row of the CSV file and uses it as the column list.

```php
$loader
    ->inFile(storage_path('app/employees.csv'))
    ->withHeaders()
    ->into('employees')
    ->execute();
```

Call it after `inFile` and before `into`. It also sets the SQL*Loader options to `skip=1` so the header is not loaded as data.

<a name="column-mapping"></a>
## How Columns Are Mapped

The package compares each header with the table's columns. Matching ignores case.

| Header matches | Column definition |
| --- | --- |
| A `date` or `timestamp` column | `"CREATED_AT" DATE` |
| A required `char(1)` column, as created by `$table->boolean()` | Uses the column default when the value is empty, or `0` if there is no default |
| Any other column | `"NAME"` |
| No column in the table | `"PHONE" FILLER`, which reads the value but does not load it |

> [!NOTE]
> A misspelled header is treated as `FILLER`, so its data is ignored without an error. If a column is unexpectedly empty, check the header spelling first.

Columns of type `timestamp with time zone` are not detected as dates. [List the columns yourself](#different-names) for those tables.

<a name="date-values"></a>
## Date Values

Dates must match the loader's date format. The default matches Laravel's JSON format, such as `2026-01-31T08:30:00.000000Z`. Call `dateFormat` before `into` for anything else:

```php
$loader
    ->inFile($path)
    ->withHeaders()
    ->dateFormat('YYYY-MM-DD')
    ->into('employees');
```

<a name="different-names"></a>
## When Headers Differ from Columns

Pass the columns to `into` in the same order as the file. This replaces the header mapping, while `withHeaders` still skips the first row.

```php
$loader
    ->inFile($path)
    ->withHeaders()
    ->into('employees', [
        'name',
        'dept_id',
        'hired_at DATE "YYYY-MM-DD"',
    ]);
```

<a name="several-files"></a>
## Headers with Several Files

Only the first file may contain a header row. SQL*Loader skips one record for the whole run, so a header in a later file is read as data and usually rejected.

`employees-1.csv`

```csv
name,dept_id
John Doe,1
```

`employees-2.csv`

```csv
Jane Doe,2
```

```php
$loader
    ->inFile(storage_path('app/employees/*.csv'))
    ->withHeaders()
    ->into('employees')
    ->execute();
```

> [!IMPORTANT]
> With a wildcard, headers come from the first matching file by name. An `InvalidArgumentException` is thrown if no file matches. Before version 1.11.1, headers could come from a file that did not match the pattern.
