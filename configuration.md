---
title: "Configuration"
description: "Configure the connection, sqlldr path, control file disk and character set."
---

# Configuration

The defaults work when your connection is named `oracle` and `sqlldr` is available at `/usr/local/bin/sqlldr`.

<a name="publish"></a>
## Publish the Configuration

```bash
php artisan vendor:publish --provider="Yajra\SQLLoader\SQLLoaderServiceProvider" --tag="config"
```

This creates `config/sql-loader.php`.

<a name="options"></a>
## Options

| Key | Environment variable | Default | Purpose |
| --- | --- | --- | --- |
| `connection` | `SQL_LOADER_CONNECTION` | `oracle` | Laravel database connection |
| `sqlldr` | `SQL_LOADER_PATH` | `/usr/local/bin/sqlldr` | Path to the SQL*Loader command |
| `disk` | `SQL_LOADER_DISK` | `local` | Filesystem disk for control files |
| `characterset` | `SQL_LOADER_CHARACTERSET` | `AL32UTF8` | Character set of the input data |

<a name="sqlldr-path"></a>
### SQL*Loader Path

Use the full path when you can. Web servers and queue workers often have a different `PATH` from your terminal. To rely on `PATH` anyway, set the value to the command name:

```env
SQL_LOADER_PATH=sqlldr
```

The command does not run through a shell, so the value cannot contain arguments or environment variables. If you need them, for example to run `sqlldr` in a container, point the path to a wrapper script:

```bash
#!/bin/sh
exec docker exec oracle sqlldr "$@"
```

The container must share the directories that hold the control, data and log files, for example through [bind mounts](https://docs.docker.com/engine/storage/bind-mounts/), and mount them at the same paths as on the host.

<a name="disk"></a>
### Control File Disk

`sqlldr` reads the control file from the local filesystem, so the disk must use Laravel's `local` driver. A cloud disk such as S3 will not work.

<a name="character-set"></a>
### Character Set

This value becomes the `CHARACTERSET` clause in the control file. It describes the encoding of your data, not the encoding of the database. Set it to `null` in the configuration file to leave the clause out.

<a name="per-load"></a>
## Override Settings for One Load

```php
use Yajra\SQLLoader\SQLLoader;

$loader = SQLLoader::make()
    ->connection('backup')
    ->disk('imports')
    ->characterset('WE8MSWIN1252');
```

Call `connection` before `into`. The table prefix and column details are read from the selected connection when `into` runs.

Pass an empty string to `characterset` to omit the clause for a single load.
