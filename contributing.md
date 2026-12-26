---
title: "Contributing"
description: "Contribute to Laravel SQL Loader and its documentation."
---

# Contributing

Contributions are welcome and will be credited. Send package changes to [yajra/laravel-sql-loader](https://github.com/yajra/laravel-sql-loader) and documentation changes to [yajra/laravel-sql-loader-docs](https://github.com/yajra/laravel-sql-loader-docs).

<a name="pull-requests"></a>
## Pull Requests

- Add tests for changes in behavior.
- Update the README and this documentation when the public API changes.
- Follow [Semantic Versioning](https://semver.org/). Avoid breaking public methods in a minor release.
- Use [Conventional Commits](https://www.conventionalcommits.org/), such as `fix: keep existing rows in append mode`.

<a name="checks"></a>
## Run the Checks

The feature tests need an Oracle database on `localhost:1521`. The connection details are in `tests/TestCase.php`.

```bash
composer test
composer stan
composer pint
composer rector
```

`composer pint` and `composer rector` can change files. Review the result before committing.

<a name="bug-reports"></a>
## Bug Reports

Open an [issue](https://github.com/yajra/laravel-sql-loader/issues) with a small example, the expected result, the actual result and the versions of PHP, Laravel, SQL*Loader and this package. Remove credentials and private data.
