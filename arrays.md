---
title: "Loading Arrays"
description: "Load a PHP array into Oracle without creating a data file."
---

# Loading Arrays

Use `beginData` to place rows in the control file instead of reading a separate data file.

```php
use Yajra\SQLLoader\Mode;
use Yajra\SQLLoader\SQLLoader;

SQLLoader::make()
    ->beginData([
        ['John', 1],
        ['Jane', 1],
        ['Jim, K', 2],
    ])
    ->mode(Mode::TRUNCATE)
    ->into('employees', ['name', 'dept_id'])
    ->execute();
```

Values containing commas or quotes are escaped for you.

<a name="requirements"></a>
## Keep in Mind

- List the columns in `into`, in the same order as the values in each row.
- Do not call `withHeaders`. There is no file to read headers from.
- `beginData` removes any files added earlier with `inFile`.
- Rows must contain scalar values, or objects that can be converted to strings.

<a name="dates"></a>
## Dates

A Carbon instance is written as `YYYY-MM-DD HH24:MI:SS`, so set that format:

```php
SQLLoader::make()
    ->beginData([
        ['John', now()],
    ])
    ->dateFormat('YYYY-MM-DD HH24:MI:SS')
    ->into('employees', ['name', 'created_at DATE'])
    ->execute();
```

<a name="large-data"></a>
## Large Data Sets

The whole array and the control file are held in memory. For large exports, [write a CSV file](/docs/{{package}}/{{version}}/csv-files) in chunks and load it with `inFile`.
