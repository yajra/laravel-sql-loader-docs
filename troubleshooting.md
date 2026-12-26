---
title: "Troubleshooting"
description: "Fix common sqlldr command, connection, date and rejected row problems."
---

# Troubleshooting

Start with the exit code, the command output and the log:

```php
$result = $loader->execute();

dump($result->exitCode(), $loader->output(), $loader->errorOutput(), $loader->logs());
```

<a name="command-not-found"></a>
## The Command Is Not Found

Set `SQL_LOADER_PATH` to the full path of `sqlldr`. If you cache your configuration, run `php artisan config:clear` afterward.

The value must be only the path to the executable, because the command does not run through a shell. Use a [wrapper script](/docs/{{package}}/{{version}}/configuration#sqlldr-path) for anything else.

Depending on your platform and PHP version, a missing command either throws an exception or returns exit code `126` or `127`.

If the command exists but reports a missing library, check that the Instant Client Basic and Tools packages have the same version and share a directory. The user running PHP must be able to read both.

<a name="connection-errors"></a>
## The Connection Fails

`sqlldr` can fail to connect even when Laravel queries work, because it builds its own connection string.

- Check that `database` contains the Oracle service name. `service_name` and `tns` are not used.
- Check that `host` is a single host name.
- Use version 1.11.1 or higher if the password contains special characters, such as `$`, `&`, `;`, `@`, `/` or spaces. Earlier versions did not quote it.

<a name="rejected-rows"></a>
## Rows Are Rejected

Open the log for the Oracle error and the bad file for the original rows.

- **Date errors:** set `dateFormat` before `into`, and match the values in the file.
- **Field exceeds maximum length:** SQL*Loader reads at most 255 characters per field by default. Give longer fields a size, such as `'notes CHAR(4000)'`.
- **The header is rejected:** call `withHeaders`, and keep `skip=1` if you call `options` later. Only the [first file](/docs/{{package}}/{{version}}/csv-headers#several-files) can have a header.
- **The load stops early:** more than 50 rows were rejected. Fix the data or raise the limit with `errors`.

<a name="empty-column"></a>
## A Column Is Empty

With `withHeaders`, a header that does not match a column is ignored. Look for `FILLER` in the control file:

```php
echo $loader->buildControlFile();
```

<a name="wrong-characters"></a>
## Accented Characters Are Wrong

The `characterset` setting must match the encoding of the file. For a file saved by a Windows application, try `WE8MSWIN1252`:

```php
$loader->characterset('WE8MSWIN1252');
```

<a name="existing-rows-removed"></a>
## Existing Rows Were Removed

`REPLACE` and `TRUNCATE` empty the table. So did `INSERT` before version 1.11.1. Use `Mode::APPEND` to keep existing rows. See [Loading Modes](/docs/{{package}}/{{version}}/modes).

<a name="getting-help"></a>
## Getting Help

Search the [GitHub issues](https://github.com/yajra/laravel-sql-loader/issues) or open a new one. Include the package version, the SQL*Loader version, the control file and the log. Remove passwords, host names and private data first.
