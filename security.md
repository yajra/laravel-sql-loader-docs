---
title: "Security"
description: "Report vulnerabilities and handle credentials and import files safely."
---

# Security

<a name="reporting"></a>
## Report a Vulnerability

Please do not report security problems in public GitHub issues. Contact the maintainer privately using the address in the [Laravel OCI8 security policy](/docs/laravel-oci8/13.0/security), and mention Laravel SQL Loader. Include the affected version, the steps to reproduce the problem and its impact.

<a name="credentials"></a>
## Protect Database Credentials

The username and password are passed to `sqlldr` on the command line. Other users on the same machine may be able to see them in the process list while a load is running.

- Run loads on machines you control.
- Use a database account limited to the tables it loads.
- Do not display the output of `debug` to users. It hides the password, but it includes the username, the host and the control file. Before version 1.11.1, it also included the password.

<a name="untrusted-input"></a>
## Handle Untrusted Input

- Do not build file paths, options, table names, column definitions, constants or conditions from user input. They are written to the control file or command without escaping.
- Store uploads under a name you generate, outside the public directory.
- Load uploads into a staging table and validate them before copying the rows.

<a name="files"></a>
## Protect Import Files

Data, bad and discard files contain your rows, and logs can include values from rejected rows. Keep them outside the public directory and delete them when they are no longer needed.
