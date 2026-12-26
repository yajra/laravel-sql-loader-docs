---
title: "Installation"
description: "Install Laravel SQL Loader and the Oracle sqlldr command."
---

# Installation

Laravel SQL Loader is a Composer package that runs Oracle's `sqlldr` command. Install both on every machine that loads data, including queue workers.

<a name="requirements"></a>
## Requirements

- PHP 8.2 or higher
- Laravel 10, 11, 12 or 13
- The PHP `oci8` extension, version 3.0.1 or higher
- [Laravel OCI8](/docs/laravel-oci8), installed by Composer as a dependency
- Oracle Instant Client with the Tools package, which contains `sqlldr`

<a name="install-sqlldr"></a>
## Install SQL*Loader

Download the **Basic** and **Tools** packages for your platform from [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client/downloads.html). Use the same version for both and extract them to the same directory.

Check that the command runs:

```bash
/opt/oracle/instantclient/sqlldr help=y
```

The package looks for `/usr/local/bin/sqlldr` by default. You can link your copy to that path:

```bash
sudo ln -nfs /opt/oracle/instantclient/sqlldr /usr/local/bin/sqlldr
```

Or set its location in `.env`:

```env
SQL_LOADER_PATH=/opt/oracle/instantclient/sqlldr
```

<a name="install-the-package"></a>
## Install the Package

```bash
composer require yajra/laravel-sql-loader:"^1.0"
```

Laravel discovers the service provider automatically.

<a name="database-connection"></a>
## Database Connection

The package reads the username, password, host, port and database from an existing Laravel connection. It uses the connection named `oracle` unless you change it:

```php
// config/database.php
'connections' => [
    'oracle' => [
        'driver' => 'oracle',
        'host' => env('DB_HOST', '127.0.0.1'),
        'port' => env('DB_PORT', '1521'),
        'database' => env('DB_DATABASE', 'FREEPDB1'),
        'service_name' => env('DB_SERVICE_NAME', 'FREEPDB1'),
        'username' => env('DB_USERNAME'),
        'password' => env('DB_PASSWORD'),
        'charset' => 'AL32UTF8',
    ],
],
```

> [!IMPORTANT]
> `sqlldr` connects to `host:port/database`, so `database` must contain the Oracle service name. The `service_name` and `tns` options are used by Laravel OCI8 but not by this package.

See the [Laravel OCI8 documentation](/docs/laravel-oci8) for the other connection options, and [Configuration](/docs/{{package}}/{{version}}/configuration) for the package settings.
