---
title: "Building CSV Files"
description: "Write CSV files from arrays and Eloquent models for SQL*Loader."
---

# Building CSV Files

`CsvFile` writes files in the format the loader expects.

```php
use Yajra\SQLLoader\CsvFile;

CsvFile::make(storage_path('app/employees.csv'))
    ->headers(['name', 'dept_id'])
    ->insert([
        ['John Doe', 1],
        ['Jane Doe', 2],
    ])
    ->close();
```

Missing directories are created. Close the file before loading it.

> [!WARNING]
> The default mode is `w`, which empties an existing file. Pass `a` as the second argument to add rows to it.

<a name="eloquent"></a>
## From an Eloquent Collection

```php
use App\Models\Employee;
use Yajra\SQLLoader\CsvFile;

$employees = Employee::all();

if ($employees->isNotEmpty()) {
    CsvFile::make(storage_path('app/employees.csv'))
        ->headers(array_keys($employees->first()->toArray()))
        ->insert($employees->toArray())
        ->close();
}
```

Dates from `toArray` normally match the loader's default date format. Hidden attributes, such as a user's password, are left out. Do not include loaded relationships, because a CSV field cannot hold an array.

<a name="large-tables"></a>
## Large Tables

Append one chunk at a time to keep memory use low:

```php
$columns = ['id', 'name', 'dept_id'];
$csv = CsvFile::make(storage_path('app/employees.csv'))->headers($columns);

Employee::query()
    ->select($columns)
    ->chunkById(1000, function ($employees) use ($csv, $columns) {
        foreach ($employees as $employee) {
            $csv->append(array_values($employee->only($columns)));
        }
    });

$csv->close();
```

<a name="copy-between-databases"></a>
## Copy to Another Connection

```php
use Yajra\SQLLoader\Mode;
use Yajra\SQLLoader\SQLLoader;

SQLLoader::make()
    ->connection('backup')
    ->inFile(storage_path('app/employees.csv'))
    ->withHeaders()
    ->mode(Mode::TRUNCATE)
    ->into('employees')
    ->execute();
```

<a name="methods"></a>
## Methods

| Method | Purpose |
| --- | --- |
| `CsvFile::make($path, $mode = 'w')` | Open a file using a PHP [`fopen` mode](https://www.php.net/manual/en/function.fopen.php) |
| `CsvFile::create($path)` | Create the file if it is missing and return its path |
| `CsvFile::blank($path)` | Replace the file with an empty one and return its path |
| `headers($fields)` | Write the header row, only if the file is empty |
| `append($fields)` | Write one row. Also accepts a separator, enclosure, escape and line ending |
| `insert($rows)` | Write several rows |
| `getHeaders()` | Read the next row. Use mode `r` and call it first to get the headers |
| `get()` | Get the file contents |
| `isEmpty()` | Check whether the file is empty |
| `close()` | Close the file |
