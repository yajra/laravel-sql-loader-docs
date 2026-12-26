---
title: "Available Methods"
description: "Public methods of the SQLLoader class."
---

# Available Methods

Create a loader with `SQLLoader::make()`. Methods in the first table return the loader, so you can chain them.

<a name="setup"></a>
## Setup

| Method | Purpose |
| --- | --- |
| `SQLLoader::make(array $options = [])` | Create a loader |
| `inFile(string $path, ...)` | Add an [input file](/docs/{{package}}/{{version}}/input-files) |
| `beginData(array $data)` | Use an [array](/docs/{{package}}/{{version}}/arrays) as the input |
| `withHeaders()` | Read columns from the [CSV header](/docs/{{package}}/{{version}}/csv-headers) |
| `into(string $table, array $columns = [], ...)` | Add a [target table](/docs/{{package}}/{{version}}/tables) |
| `mode(Mode $mode)` | Set the [loading mode](/docs/{{package}}/{{version}}/modes) |
| `options(array $options)` | Replace the [SQL*Loader options](/docs/{{package}}/{{version}}/input-files#options) |
| `constants(array $constants)` | Set [constants and expressions](/docs/{{package}}/{{version}}/tables#constants) |
| `dateFormat(string $format)` | Set the [date format](/docs/{{package}}/{{version}}/tables#date-formats) |
| `characterset(string $characterset)` | Set the [character set](/docs/{{package}}/{{version}}/configuration#character-set) |
| `connection(string $connection)` | Set the database connection |
| `disk(string $disk)` | Set the control file disk |
| `as(string $controlFile)` | Set the control file name. `.ctl` is added if missing |
| `logsTo(string $path)` | Set the path read by `logs`. See the [known limitation](/docs/{{package}}/{{version}}/execution#logs) |
| `deleteFilesAfterRun(bool $delete = true)` | [Delete files](/docs/{{package}}/{{version}}/execution#cleanup), including the input, after a run |

<a name="run-and-inspect"></a>
## Run and Inspect

| Method | Returns |
| --- | --- |
| `execute(int $timeout = 3600)` | The process result |
| `successful()` | `true` only if the exit code is `0` |
| `result()` | The process result. Throws a `LogicException` before `execute` |
| `logs()` | The SQL*Loader log |
| `output()` | The command output |
| `errorOutput()` | The command error output |
| `buildControlFile()` | The control file contents |
| `debug()` | The command, control file and output, including the password |
| `getConnection()` | The connection name |
| `getDisk()` | The control file disk |
| `getSqlLoaderBinary()` | The configured `sqlldr` path |
