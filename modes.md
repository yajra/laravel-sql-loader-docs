---
title: "Loading Modes"
description: "Choose whether a load appends to or replaces existing Oracle rows."
---

# Loading Modes

The mode decides what happens to rows already in the table. The default is `Mode::APPEND`.

```php
use Yajra\SQLLoader\Mode;

$loader->mode(Mode::REPLACE);
```

| Mode | Existing rows | Notes |
| --- | --- | --- |
| `Mode::APPEND` | Kept | Adds the new rows |
| `Mode::REPLACE` | Deleted | Uses `DELETE`, so delete triggers fire |
| `Mode::TRUNCATE` | Deleted | Uses `TRUNCATE`, which is faster but fails if an enabled foreign key references the table |
| `Mode::INSERT` | Kept | Requires an empty table. The load fails if the table has rows |

> [!WARNING]
> Before version 1.11.1, `Mode::INSERT` emptied the table before loading. If you relied on it to reload a table, use `Mode::TRUNCATE` instead.

When `Mode::INSERT` finds rows in the table, `execute` does not throw an exception. Check `successful` after the load. SQL*Loader reports the error `SQL*Loader-601`.

`REPLACE` and `TRUNCATE` remove the existing rows before the new ones are loaded. If the load then fails, the old rows are not restored.

<a name="safer-replacement"></a>
## Replace Data Safely

For important tables, load into a staging table first. Check the result, then copy the rows in a transaction:

```php
use Illuminate\Support\Facades\DB;
use Yajra\SQLLoader\Mode;
use Yajra\SQLLoader\SQLLoader;

SQLLoader::make()
    ->inFile($path)
    ->withHeaders()
    ->mode(Mode::TRUNCATE)
    ->into('employees_staging')
    ->execute()
    ->throw();

DB::connection('oracle')->transaction(function ($db) {
    $columns = ['name', 'dept_id'];

    $db->table('employees')->delete();
    $db->table('employees')->insertUsing(
        $columns,
        $db->table('employees_staging')->select($columns),
    );
});
```
