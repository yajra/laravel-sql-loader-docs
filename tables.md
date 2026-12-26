---
title: "Tables and Columns"
description: "Define target tables, field formats, dates, constants and conditions."
---

# Tables and Columns

Use `into` to choose the table and describe its fields.

```php
$loader->into('employees', ['name', 'dept_id']);
```

The table prefix of the selected connection is added automatically. List the columns in the same order as the fields in the file, or use [CSV headers](/docs/{{package}}/{{version}}/csv-headers) to build the list.

<a name="column-definitions"></a>
## Column Definitions

Each item is copied to the control file, so you can use any SQL*Loader [field definition](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/oracle-sql-loader-field-list-contents.html):

```php
$loader->into('employees', [
    'name "UPPER(:name)"',
    'phone FILLER',
    'hired_at DATE "YYYY-MM-DD"',
    'dept_id',
]);
```

> [!WARNING]
> Column definitions, constants and conditions are not escaped. Never build them from user input.

<a name="arguments"></a>
## Arguments

| Argument | Default | Purpose |
| --- | --- | --- |
| `table` | Required | Target table |
| `columns` | `[]` | Field definitions, in file order |
| `terminatedBy` | `,` | Field separator |
| `enclosedBy` | `"` | Optional quote character |
| `trailing` | `true` | Treat missing fields at the end of a row as null |
| `formatOptions` | `[]` | Date and timestamp format clauses for the table |
| `when` | `null` | Condition a record must meet |
| `csv` | `false` | Use SQL*Loader's CSV format |
| `withEmbedded` | `true` | Allow line breaks inside quoted fields. Only applies when `csv` is `true` |

<a name="separators"></a>
### Other Separators

```php
$loader->into('employees', ['name', 'dept_id'], terminatedBy: "\t");

$loader->into('employees', ['name', 'dept_id'], terminatedBy: '|');
```

<a name="line-breaks"></a>
### Line Breaks Inside Fields

Turn on the CSV format when a quoted field can span several lines:

```php
$loader->into('employees', ['name', 'dept_id'], csv: true);
```

<a name="date-formats"></a>
## Date Formats

The default format is `YYYY-MM-DD"T"HH24:MI:SS."000000Z"`, which matches Laravel's model serialization. Set another Oracle format before calling `into`:

```php
$loader
    ->dateFormat('YYYY-MM-DD HH24:MI:SS')
    ->into('employees', ['name', 'created_at DATE']);
```

It applies to `DATE` and `TIMESTAMP` fields in tables added afterward. Use `formatOptions` to replace the clauses for one table:

```php
$loader->into(
    'employees',
    ['name', 'created_at DATE'],
    formatOptions: ["DATE FORMAT 'DD-MON-YYYY'"],
);
```

<a name="constants"></a>
## Constants and Expressions

Use `constants` for values that are not in the file. Call it before `into`.

```php
$loader
    ->inFile($path)
    ->withHeaders()
    ->constants([
        'file_id CONSTANT 1',
        'created_at EXPRESSION "current_timestamp(3)"',
        'updated_at EXPRESSION "current_timestamp(3)"',
    ])
    ->into('employees');
```

These definitions are added to every table declared afterward. A column must not appear in both the file headers and the constants.

<a name="conditions"></a>
## Conditional Loads

Use `when` to load only matching records:

```php
$loader->into('employees', ['name', 'dept_id'], when: "dept_id = '1'");
```

Records that match no table are discarded. SQL*Loader reports this as a warning, so `successful` returns `false`. See [Exit Codes](/docs/{{package}}/{{version}}/execution#exit-codes).

<a name="multiple-tables"></a>
## Load Several Tables

Call `into` more than once to split the same input between tables:

```php
$loader
    ->inFile($path)
    ->into('engineers', ['name', 'dept_id'], when: "dept_id = '1'")
    ->into('managers', ['name POSITION(1)', 'dept_id'], when: "dept_id = '2'")
    ->execute();
```

> [!IMPORTANT]
> Add `POSITION(1)` to the first column of every table after the first. Otherwise SQL*Loader continues reading where the previous table stopped instead of returning to the start of the record.
