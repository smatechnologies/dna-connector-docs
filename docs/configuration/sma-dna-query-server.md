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

The DNA Query Processor (`SMADNAQueryProcessor.exe`) handles communication between OpCon's Request Router and the Fiserv DNA Oracle database. It requires a configuration file, `SMADNAQueryProcessor.ini`, that points it to the Oracle connection file you created in the previous step. SMADNAQueryProcessor reads this file from the directory where `SMADNAQueryProcessor.exe` is installed.

## Prerequisites

- `SMAODBCConfiguration.dat` is in the `C:\ProgramData\OpConxps\DNA\` directory. See [Configure the OpCon database connection](./opcon-database-connection.md).
- `SMAOracleConnection.ini` is in the `C:\ProgramData\OpConxps\DNA\` directory. See [Configure the Oracle connection](./sma-oracle-connection.md).

## Create the DNA Query Processor configuration file

**1.** Go to `C:\ProgramData\OpConxps\DNA\` and create a new file named `SMADNAQueryProcessor.ini`.

**2.** Enter the following content as the starting template:

```
opcondatfile=
oracleconnfile=
```

**3.** Use the table below to fill in each setting, then save the file.

### Settings

| Setting | Required | Description |
|---|---|---|
| `opcondatfile` | No | The full path to `SMAODBCConfiguration.dat`. SMADNAQueryProcessor does not read this key, so changing it has no effect. |
| `oracleconnfile` | Yes | The full path to `SMAOracleConnection.ini`. SMADNAQueryProcessor reports an error if the key is missing or empty, or if the file does not exist. |
| `TrustServerCertificate` | No | Starting with version 26.0.1, set to `True` to connect to the OpCon database without validating the SQL Server certificate. Use it only when the OpCon SQL Server presents a self-signed or otherwise untrusted certificate and the connection fails with `The certificate chain was issued by an authority that is not trusted`. Must be `True` or `False`. Default: `False`. |

Key names are not case-sensitive, and spaces around the key and the value are ignored. A value can be enclosed in double quotes. Lines that start with `;` or `#` are comments. Any other line that does not contain `=` is reported as an error.

:::caution

Setting `TrustServerCertificate=True` turns off certificate validation for the OpCon database connection. Install a trusted certificate on the OpCon SQL Server where possible, and use this setting only when that is not an option.

:::

:::tip Example

A completed `SMADNAQueryProcessor.ini` file:
```
opcondatfile=C:\ProgramData\opconxps\DNA\SMAODBCConfiguration.dat
oracleconnfile=C:\ProgramData\opconxps\DNA\SMAOracleConnection.ini

```
:::
