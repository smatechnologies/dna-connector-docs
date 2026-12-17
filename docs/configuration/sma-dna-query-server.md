---
title: Configure the DNA Query Server
sidebar_label: SMA DNA Query Server
description: "How to create and configure SMADNAQueryProcessor.ini to connect the DNA Query Processor to OpCon and the Fiserv DNA Oracle database."
tags:
  - Procedural
  - System Administrator
  - Configuration
---

# Configure the DNA Query Server

## What is it?

The DNA Query Processor (`SMADNAQueryProcessor.exe`) handles communication between OpCon's Request Router and the Fiserv DNA Oracle database. It requires a configuration file, `SMADNAQueryProcessor.ini`, in the same directory as `SMADNAQueryProcessor.exe`. The file points the DNA Query Processor to the Oracle connection file you created in the previous step.

## Prerequisites

- `SMAODBCConfiguration.dat` is in the `C:\ProgramData\OpConxps\DNA\` directory. See [Configure the OpCon database connection](./opcon-database-connection.md).
- `SMAOracleConnection.ini` is in the `C:\ProgramData\OpConxps\DNA\` directory. See [Configure the Oracle connection](./sma-oracle-connection.md).

## Create the DNA Query Processor configuration file

To create the DNA Query Processor configuration file, complete the following steps:

1. Go to `C:\ProgramData\OpConxps\DNA\` and create a new file named `SMADNAQueryProcessor.ini`.
2. Enter the following content as the starting template:

   ```
   oracleconnfile=
   ```

3. Use the table below to fill in each setting, then save the file.

The DNA Query Processor reads the settings the next time OpCon sends it a request.

### Settings

| Setting | Required | Description |
|---|---|---|
| `oracleconnfile` | Yes | The full path to `SMAOracleConnection.ini`. The file must exist at that path. |
| `TrustServerCertificate` | No | Starting with version 26.0.1. Set to `True` to accept the OpCon SQL Server certificate without validating it. Use this setting only when the OpCon SQL Server presents a self-signed or otherwise untrusted certificate; installing a trusted certificate on the SQL Server is the preferred fix. Accepted values are `True` and `False`. Default: `False`. |

Setting names are not case-sensitive. Lines that start with `;` or `#` are comments. Every other line must have the form `setting=value`.

:::caution
`TrustServerCertificate=True` turns off certificate validation for the connection between the DNA Query Processor and the OpCon database.
:::

:::tip Example

A completed `SMADNAQueryProcessor.ini` file:
```
oracleconnfile=C:\ProgramData\opconxps\DNA\SMAOracleConnection.ini
```
:::
