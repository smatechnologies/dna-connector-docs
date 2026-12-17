---
title: SMARunDNAJob configuration settings
sidebar_label: SMARunDNAJob program
description: "Complete reference for all settings in the SMARunDNAJob.ini configuration file, organized by section."
tags:
  - Reference
  - System Administrator
  - Configuration
---

# SMARunDNAJob configuration settings

## What is it?

`SMARunDNAJob.ini` is the primary configuration file for the SMARunDNAJob program. It controls how SMARunDNAJob connects to Oracle, monitors jobs, handles output files, and logs activity.

Create this file in the directory where `SMARunDNAJob.exe` is installed. That is where the program looks for it by default — it reads a file named after itself, beside itself. To keep the file elsewhere, pass its full path with the `-ConfigFile` command-line argument, which is what the job sub-type does.

Settings marked with **†** can be overridden by a matching command-line argument. See [Command-line options](../reference/command-line.md).

## Create the configuration file

To create the SMARunDNAJob configuration file, complete the following steps:

1. Go to the directory where `SMARunDNAJob.exe` is installed.
2. Create a new file named `SMARunDNAJob.ini`.
3. Enter the following template and populate the values for your environment:

```ini
# ======================================================================
# SMARunDNAJob configuration file
# ======================================================================

[General]
DaysOfLogFilesToKeep=
Program2Execute=
SQTArgumentTemplate=
EnvFile=
ErrorWordsFile=

[Oracle Parameters]
OracleFile=

[Event Settings]
PathToMsgInDirectory=
OpConUser=
OpConPassword=
JobStartEvent=

[Enhanced Monitoring]
LostSessionTimeoutSeconds=
MachineName=
FailInactiveStatus=
AdditionalErrorCheckPath=
AdditionalErrorCheckArgs=
Cluster=

[SQRT Parameters]
SQTBaseDirectory=
SQTBaseDirectoryAlternate1=
SQTUser=
SQTPassword=
SQTDatabase=
SQTOptions=
SQTErrorFile=
SQTReportPath=
SQTResponseFilePath=

[Processing Options]
networknodenbr=
ListErrorDetail=
MSQUERRThreshold=
OrganizationNumber=
DefaultParameterDateFormat=

[DriveMappings]
#Drive1=

[Output File Handling]
OutputReportDirectory=
OpticalReportDirectory=
PartnerReportDirectory=
CopyReportToOptical=
CopyReportToPartner=
CopyReportToOutput=
DistributionTicketDirectory=
DistributionJobScheduleName=
DistributionJobJobName=
DistributionJobFrequency=
```

## General

The General settings control core program behavior — log retention, the SQRWT executable path, and references to supporting files.

| Setting | Required | Description |
|---|---|---|
| `DaysOfLogFilesToKeep` | No | Number of days to retain log files. Log files older than this value are purged automatically. Default: `3`. |
| `Program2Execute` | Yes | Full path to the SQRWT program (`sqrwt.exe` or `sqrt.exe`). SMARunDNAJob exits if the file does not exist. |
| `SQTArgumentTemplate` | Yes | Template for building the SQRWT command-line argument string. Supported tokens are replaced at run time: `[[SQTPath]]`, `[[SQTUser]]`, `[[SQTPassword]]`, `[[SQTDatabase]]`, `[[SQTOptions]]`, `[[SQTErrorFile]]`, `[[SQTResponseFile]]`, `[[ApplNumber]]`, `[[ApplName]]`. When `SQTOverrideDatabase` is set, `[[SQTDatabase]]` is replaced with that value. |
| `EnvFile` **†** | Yes | Full path to the environment file that sets up the execution environment for SQRWT. See [Environment file](../reference/environment-file.md). |
| `ErrorWordsFile` **†** | No | Full path to `SMAErrorWordsFile.txt`. Rows in the DNA error table matching these expressions cause the job to fail. See [SMAErrorWordsFile](../reference/sma-error-words-file.md). |

## Oracle Parameters

The Oracle Parameters section points SMARunDNAJob to the Oracle connection file configured in the previous step.

| Setting | Required | Description |
|---|---|---|
| `OracleFile` | Yes | Full path to `SMAOracleConnection.ini`. This file replaces the legacy inline Oracle connection parameters. SMARunDNAJob exits if the setting is empty or the file does not exist. |

## Event Settings

The Event Settings control OpCon events that SMARunDNAJob can fire when a job starts.

| Setting | Required | Description |
|---|---|---|
| `PathToMsgInDirectory` | Yes | Directory where OpCon MSGIN event files are placed. Use a UNC path if there is no Windows Agent installed on the machine running SMARunDNAJob. |
| `OpConUser` | Yes | A valid OpCon user ID with permissions to create events. Required even when `JobStartEvent` is not set: SMARunDNAJob reads this key on every run and exits if it is missing or empty. |
| `OpConPassword` | Yes | Password for the `OpConUser`, or the name of an encrypted password file created with SMACreatePasswordFile. Required even when `JobStartEvent` is not set. |
| `JobStartEvent` | No | An OpCon event generated when the job starts. Supported tokens: `[[SCHEDDATE]]`, `[[SCHEDNAME]]`, `[[JOBNAME]]`, `[[DNAQueueID]]`, `[[DNAEffectiveDate]]`, `[[ApplNumber]]`, `[[ApplName]]`. |

## Enhanced Monitoring

The Enhanced Monitoring settings control how SMARunDNAJob tracks the Oracle session for a running job and determines whether the job has stalled or failed.

| Setting | Required | Description |
|---|---|---|
| `LostSessionTimeoutSeconds` **†** | Yes | Timeout, in seconds, for the Oracle session monitoring thread. The countdown starts when a session check does not find the job's session active. If the session is not found active again before the countdown passes this value, the session is considered lost and the job fails with `ERROR: Session appears to have been lost`. Set it to `0` to turn off the lost-session failure. Session monitoring itself always runs and cannot be turned off. |
| `MachineName` **†** | No | The machine name to match in the Oracle `V$SESSION` table. SMARunDNAJob matches it against `TERMINAL` with a case-insensitive trailing-match comparison (`LIKE '%<name>'`), so a value that ends the terminal name is enough. If no row is found, it retries the same comparison against `MACHINE`. If not set, SMARunDNAJob uses the `COMPUTERNAME` environment variable. |
| `FailInactiveStatus` **†** | Yes | Set to `true` to treat an Oracle session status of `INACTIVE` as not running, which starts the lost-session countdown. Set to `false` to treat an `INACTIVE` session as running. Must be `true` or `false`. |
| `AdditionalErrorCheckPath` | No | Full path to a post-processing script or application. If the job has not failed by the time SQRWT and the error checks finish, SMARunDNAJob runs this program and uses its exit code as the final exit code. SMARunDNAJob exits if the file does not exist. A key named `AdditionalErrorCheck` is not read; when SMARunDNAJob finds one, it writes a warning to the log. |
| `AdditionalErrorCheckArgs` | No | Arguments to pass to the application specified in `AdditionalErrorCheckPath`. |
| `Cluster` **†** | No | Set to `true` to poll `GV$SESSION` instead of `V$SESSION`. Use this setting when the Fiserv DNA Oracle environment uses multiple nodes (RAC). Any value other than `true` is treated as `false`. |

## SQRT Parameters

The SQRT Parameters settings control how SMARunDNAJob invokes the SQRWT program and where it looks for SQT files.

| Setting | Required | Description |
|---|---|---|
| `SQTBaseDirectory` **†** | No | Base directory for SQT files. When set, the SQT path on the command line is treated as a file name only. |
| `SQTBaseDirectoryAlternate1`…`SQTBaseDirectoryAlternate99` | No | Alternate directories searched if the SQT file is not found in `SQTBaseDirectory`. Directories are searched in order until a match is found. |
| `SQTUser` **†** | Yes | Oracle user for running the SQT. A value set here must be encrypted with the Enterprise Manager Password Encryption Tool, because SMARunDNAJob decrypts this key before use. A value passed as `-SQTUser` on the command line is used as given. |
| `SQTPassword` **†** | Yes | Password for `SQTUser`. A value set here must be encrypted with the Enterprise Manager Password Encryption Tool, because SMARunDNAJob decrypts this key before use. A value passed as `-SQTPassword` on the command line is used as given. |
| `SQTDatabase` **†** | Yes | Oracle service name for the database connection used to run the SQT. |
| `SQTOverrideDatabase` **†** | No | Overrides `SQTDatabase` on the SQRWT command line only. Use when the database value required for monitoring differs from the value required for the SQRWT command line. |
| `SQTOptions` **†** | No | Miscellaneous options to pass to SQRWT. |
| `SQTErrorFile` **†** | Yes | File path for SQRWT error messages. Set to `GENERATE` (without quotes) to have SMARunDNAJob create a file name based on the OpCon job name. |
| `SQTReportPath` **†** | Yes | Output directory path passed to SQRWT. |
| `SQTResponseFilePath` **†** | Yes | Directory for the temporary response file written during job processing. |

## Processing Options

The Processing Options settings control job-level behavior including error reporting thresholds and date formatting.

| Setting | Required | Description |
|---|---|---|
| `networknodenbr` **†** | No | Network node number. Can also be set in the environment file or on the command line. If not set in any location, the most recently created active entry in the `NTWKNODE` table is used. |
| `ListErrorDetail` **†** | Yes | Set to `true` to display error messages from the `QUEAPPLERROR` table. Set to `false` to suppress error text (useful when error messages contain sensitive data). |
| `MSQUERRThreshold` **†** | Yes | If set to a non-zero value, the job is marked failed only when the error row count in `QUEAPPLERROR` exceeds this threshold. |
| `OrganizationNumber` **†** | Yes | Organization number used for lookups in the `BANKORGYEARMONTHDAY` table. |
| `DefaultParameterDateFormat` **†** | Yes | Default date format used when computing date offsets for parameter values. Can be overridden per parameter on the command line. |

## DriveMappings

Use DriveMappings when SMARunDNAJob needs to connect to network shares as mapped drives. Define one mapping per numbered setting (Drive1, Drive2, and so on).

| Setting | Required | Description |
|---|---|---|
| `Drive1`…`Drive99` | No | Drive mapping definition. Each value contains four fields separated by a pipe (`\|`): local drive letter, share name, user name, and the password encrypted with the Enterprise Manager Password Encryption Tool. SMARunDNAJob exits if a value does not have exactly four fields. A drive that already exists is not mapped again. In the log file, SMARunDNAJob shows the drive, share and user name, and masks the password. |

## Output File Handling

The Output File Handling settings control whether and where SMARunDNAJob copies the output files after a job completes. `CopyReportToOutput` turns on the copy to `OutputReportDirectory`. The Optical and Partner copies are made from that output folder, so they take place only when `CopyReportToOutput` is also `true`.

SMARunDNAJob checks that the Optical, Partner and Distribution Ticket directories it needs exist before it runs SQRWT, and exits if one does not. A copy that fails after the job has run fails the job with exit code `1`, unless the job already has a non-zero exit code.

:::info Note

`OutputReportDirectory`, `OpticalReportDirectory` and `PartnerReportDirectory` must be
present in the configuration file even when the matching copy target is off. The keys may
be left empty, but SMARunDNAJob exits if a key is absent altogether.

:::

| Setting | Required | Description |
|---|---|---|
| `OutputReportDirectory` | No | If `CopyReportToOutput` is `true`, the output file is copied to `OutputReportDirectory\<effective date>\<queue number>`. |
| `CopyReportToOutput` **†** | Yes | Set to `true` to copy the output file to `OutputReportDirectory`. |
| `OpticalReportDirectory` | No | If `CopyReportToOptical` is `true`, the output files are copied to this directory. A file that already exists there is not overwritten: SMARunDNAJob adds a number from `0` to `100` to the end of the new file's name. |
| `PartnerReportDirectory` | No | If `CopyReportToPartner` is `true`, the output file is copied to `PartnerReportDirectory\<effective date>\<queue number>`. Separate multiple destinations with a semicolon. |
| `CopyReportToOptical` **†** | Yes | Set to `true` to copy the output file to `OpticalReportDirectory`. |
| `CopyReportToPartner` **†** | Yes | Set to `true` to copy the output file to `PartnerReportDirectory\<effective date>\<queue number>`. |
| `DistributionTicketDirectory` | No | Directory for Distribution Ticket files. When it is set, `CopyReportToOutput` is `true`, and either `CopyReportToOptical` or `CopyReportToPartner` is `true`, SMARunDNAJob writes a Distribution Ticket file and generates a `$JOB:ADD` event instead of copying the files to the Optical and Partner directories. When it is set and `CopyReportToOptical` or `CopyReportToPartner` is `true`, `DistributionJobScheduleName`, `DistributionJobJobName` and `DistributionJobFrequency` are all required, and SMARunDNAJob exits if one is missing. |
| `DistributionJobScheduleName` | No | Schedule name for the `$JOB:ADD` event generated when distribution copying is active. |
| `DistributionJobJobName` | No | Job name for the `$JOB:ADD` event generated when distribution copying is active. |
| `DistributionJobFrequency` | No | Frequency for the `$JOB:ADD` event generated when distribution copying is active. |

### Distribution Ticket files

A Distribution Ticket file is written to `DistributionTicketDirectory` in INI format, with a `[DistributionTicket]` section that holds the following values:

| Key | Value |
|---|---|
| `EffectiveDate` | The job's effective date. |
| `SqtQueueNumber` | The Fiserv DNA queue number of the job. |
| `SourceFiles` | The output folder that holds the job's output files. |
| `OpticalReportDirectory` | The value of `OpticalReportDirectory`. |
| `PartnerReportDirectory` | The value of `PartnerReportDirectory`. |

The `$JOB:ADD` event adds the job named by `DistributionJobJobName` from the schedule named by `DistributionJobScheduleName` to the current day, with the frequency named by `DistributionJobFrequency`. The event passes two job instance properties: `JOB`, the schedule and job name of the DNA job in the form `<schedule>:::<job>`, and `FN`, the full path of the Distribution Ticket file.
