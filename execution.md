---
title: "Execution and Results"
description: "Run a load, interpret its exit code, read logs and clean up files."
---

# Execution and Results

`execute` runs `sqlldr` and waits for it to finish. It returns a Laravel [process result](https://laravel.com/docs/processes).

```php
$result = $loader->execute();

$result->successful();
$result->exitCode();
$result->output();
```

At least one input and one table are required. Otherwise an `InvalidArgumentException` is thrown.

<a name="timeout"></a>
## Timeout

The default timeout is 3,600 seconds. Pass another limit in seconds:

```php
$loader->execute(300);
```

A `ProcessTimedOutException` is thrown when the limit is reached. Rows committed before then remain in the table. If the load runs in a queued job, give the job a longer timeout than the loader.

<a name="exit-codes"></a>
## Exit Codes

On Linux and macOS, SQL*Loader uses these codes:

| Code | Meaning | `successful()` |
| --- | --- | --- |
| `0` | All rows loaded | `true` |
| `1` | Command or syntax error, or an Oracle error that stopped the load | `false` |
| `2` | Finished with a warning, such as rejected or discarded rows | `false` |
| `3` | Operating system error | `false` |

Exit code `2` usually means that some rows were loaded. Handle it separately if you accept partial loads:

```php
$result = $loader->execute();

if ($result->exitCode() === 2) {
    logger()->warning('Some rows were not loaded', ['log' => $loader->logs()]);
} else {
    $result->throw();
}
```

> [!NOTE]
> Retrying a partial load in `APPEND` mode inserts the accepted rows again. Load only the corrected rows from the bad file.

<a name="logs"></a>
## Logs

```php
$loader->logs();
```

The log lists the row counts and the reason for each rejected row. It is written beside the control file, with the same name and a `.log` extension.

Use `as` to choose the name of both files:

```php
$loader->as('employees.ctl');
```

With the default `local` disk, that creates `employees.ctl` and `employees.log` in the disk's root directory. Without `as`, each load gets a unique name. Do not share one name between loads that can run at the same time.

Use `logsTo` to write the log somewhere else:

```php
$loader->logsTo(storage_path('logs/employees.log'));
```

The directory must already exist, otherwise the load fails. If the file name has no extension, `.log` is added.

> [!NOTE]
> Before version 1.11.1, `logsTo` did not change where SQL*Loader wrote the log.

<a name="cleanup"></a>
## Delete Files After a Load

Control files, logs and bad files are kept by default. Use `deleteFilesAfterRun` to remove them:

```php
$loader->deleteFilesAfterRun()->execute();

$loader->logs(); // Still available on this instance
```

> [!WARNING]
> This also deletes your input files after a successful load. Use it only for temporary copies.

The input, bad and discard files are kept unless the exit code is `0`, so you can correct rejected rows. Delete them yourself when you no longer need them. Before version 1.11.1, they were deleted even if the load failed.

Files matched by a wildcard are not deleted. Bad and discard files are deleted only if you passed their paths to `inFile`. No files are deleted if `execute` throws an exception.

<a name="debugging"></a>
## Inspect a Load

`buildControlFile` returns the control file without running anything:

```php
echo $loader->buildControlFile();
```

`debug` returns the command, the control file and, after a run, the output:

```php
echo $loader->debug();
```

The database password is replaced with `********`. It is also hidden in exceptions from `execute` and in the `command` and `throw` methods of the process result. Before version 1.11.1, all of these contained the password.

> [!WARNING]
> Do not dump the process result object, for example with `dump` or `var_dump`. It still contains the original command with the password.

<a name="testing"></a>
## Testing

The command runs through Laravel's `Process` facade, so your tests can fake it:

```php
use Illuminate\Support\Facades\Process;

Process::fake();

// Run the code that loads the file.

Process::assertRan(fn ($process) => str_ends_with($process->command[0], 'sqlldr'));
```

The command is an array of arguments. `withHeaders` still needs a database connection to read the table's columns.
