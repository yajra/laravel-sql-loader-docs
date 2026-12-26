---
title: "Quick Start"
description: "Create a table, build a CSV file and load it into Oracle."
---

# Quick Start

This example builds a small CSV file and loads it into an `employees` table.

<a name="create-the-table"></a>
## 1. Create the Table

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('employees', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->integer('dept_id');
    $table->timestamps();
});
```

<a name="create-the-file"></a>
## 2. Create the CSV File

Skip this step if you already have a file with a header row.

```php
use Yajra\SQLLoader\CsvFile;

$path = storage_path('app/employees.csv');

CsvFile::make($path)
    ->headers(['name', 'dept_id', 'created_at', 'updated_at'])
    ->insert([
        ['John Doe', 1, now(), now()],
        ['Jane Doe', 2, now(), now()],
    ])
    ->close();
```

<a name="load-the-file"></a>
## 3. Load the File

```php
use Yajra\SQLLoader\SQLLoader;

$loader = SQLLoader::make()
    ->inFile($path)
    ->dateFormat('YYYY-MM-DD HH24:MI:SS')
    ->withHeaders()
    ->into('employees');

$loader->execute();
```

New rows are appended to the table by default.

<a name="check-the-result"></a>
## 4. Check the Result

```php
if (! $loader->successful()) {
    logger()->error('Employee import failed', ['log' => $loader->logs()]);
}
```

`successful` returns `false` if any row was rejected, even when the other rows were loaded. See [Execution and Results](/docs/{{package}}/{{version}}/execution#exit-codes).

<a name="call-order"></a>
## Call Order

`into` builds the column list immediately, so set anything that affects the columns first:

1. `connection`
2. `inFile`
3. `withHeaders`, then `options` if you need more options
4. `dateFormat` and `constants`
5. `into`
6. `execute`

Create a new `SQLLoader` for each load. Files and tables accumulate on an existing instance.
