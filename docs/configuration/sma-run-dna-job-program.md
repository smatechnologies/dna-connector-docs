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
SQTOverrideDatabase=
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

SMARunDNAJob reads the file each time a job starts. If a required setting is missing or has an invalid value, SMARunDNAJob writes the error to its log file and the job fails with exit code `1`.

Settings that take `true` or `false` accept either value in any letter case.

## General

The General settings control core program behavior — log retention, the SQRWT executable path, and references to supporting files.

| Setting | Required | Description |
|---|---|---|
| `DaysOfLogFilesToKeep` | No | Number of days to retain log files. Log files in the `Log` folder of the SMARunDNAJob installation directory that are older than this value are deleted when a job runs. Default: `3`. |
| `Program2Execute` | Yes | Full path to the SQRWT program (`sqrwt.exe` or `sqrt.exe`). The file must exist. |
| `SQTArgumentTemplate` | Yes | Template for building the SQRWT command-line argument string. Supported tokens are replaced at run time: `[[SQTPath]]`, `[[SQTUser]]`, `[[SQTPassword]]`, `[[SQTDatabase]]`, `[[SQTOptions]]`, `[[SQTErrorFile]]`, `[[SQTResponseFile]]`, `[[ApplNumber]]`, `[[ApplName]]`. For example: `[[SQTPath]] [[SQTUser]]/[[SQTPassword]]@[[SQTDatabase]] [[SQTOptions]] -E[[SQTErrorFile]] @[[SQTResponseFile]]`. |
| `EnvFile` **†** | Yes | Full path to the environment file that sets up the execution environment for SQRWT. The file must exist. See [Environment file](../reference/environment-file.md). |
| `ErrorWordsFile` **†** | No | Full path to `SMAErrorWordsFile.txt`. Rows in the DNA error table matching these expressions cause the job to fail. If set, the file must exist. See [SMAErrorWordsFile](../reference/sma-error-words-file.md). |

## Oracle Parameters

The Oracle Parameters section points SMARunDNAJob to the Oracle connection file configured in the previous step.

| Setting | Required | Description |
|---|---|---|
| `OracleFile` | Yes | Full path to `SMAOracleConnection.ini`. The file must exist. See [Configure the Oracle connection](./sma-oracle-connection.md). |

## Event Settings

The Event Settings control the OpCon events that SMARunDNAJob creates. SMARunDNAJob uses events to set OpCon properties (for example, the properties named by `-Property4EffectiveDate`, `-Property4QueueID` and the file-load arguments) and to send the optional job start event.

| Setting | Required | Description |
|---|---|---|
| `PathToMsgInDirectory` | Yes | Directory where SMARunDNAJob writes OpCon MSGIN event files. Use a UNC path if there is no Windows Agent installed on the machine running SMARunDNAJob. |
| `OpConUser` | Yes | A valid OpCon user ID with permissions to create events. |
| `OpConPassword` | Yes | Password for the `OpConUser`. Can be the name of an encrypted password file created with SMACreatePasswordFile. |
| `JobStartEvent` | No | An OpCon event generated when the job starts. Supported tokens: `[[SCHEDDATE]]`, `[[SCHEDNAME]]`, `[[JOBNAME]]`, `[[DNAQueueID]]`, `[[DNAEffectiveDate]]`, `[[ApplNumber]]`, `[[ApplName]]`. For example: `$CONSOLE:DISPLAY,[[SCHEDDATE]]::[[SCHEDNAME]]::[[JOBNAME]] started  Queue ID= [[DNAQueueID]]  Effective date= [[DNAEffectiveDate]]`. SMARunDNAJob adds the `OpConUser` and `OpConPassword` values to the event. |

## Enhanced Monitoring

The Enhanced Monitoring settings control how SMARunDNAJob tracks the Oracle session for a running job and determines whether the job has stalled or failed.

| Setting | Required | Description |
|---|---|---|
| `LostSessionTimeoutSeconds` **†** | Yes | Timeout, in seconds, for the Oracle session monitoring thread. SMARunDNAJob checks the session every 10 seconds. If no active session is found and none is found again within this time, the session is considered lost and the job fails. A value of `0` disables the lost-session check. A value that is not a whole number is treated as `30`. |
| `MachineName` **†** | No | The machine name to match in the Oracle `V$SESSION` table. SMARunDNAJob matches the end of the `TERMINAL` field, without regard to letter case; if no session matches, it tries the `MACHINE` field. If not set, SMARunDNAJob uses the `COMPUTERNAME` environment variable. |
| `FailInactiveStatus` **†** | Yes | Set to `true` to treat an Oracle session status of `INACTIVE` as a lost session. Set to `false` to treat an `INACTIVE` session as running. |
| `AdditionalErrorCheckPath` | No | Full path to a post-processing script or application. If set, the file must exist. If the job has not failed by the time the DNA job finishes, SMARunDNAJob runs this program and uses its exit code as the final exit code. |
| `AdditionalErrorCheckArgs` | No | Arguments to pass to the program specified in `AdditionalErrorCheckPath`. |
| `Cluster` **†** | No | Set to `true` to poll `GV$SESSION` instead of `V$SESSION`. Use this setting when the Fiserv DNA Oracle environment uses multiple nodes (RAC). Any value other than `true` is treated as `false`. |

## SQRT Parameters

The SQRT Parameters settings control how SMARunDNAJob invokes the SQRWT program and where it looks for SQT files.

| Setting | Required | Description |
|---|---|---|
| `SQTBaseDirectory` **†** | No | Base directory for SQT files. When set, the directory must exist, and SMARunDNAJob looks for the SQT file for the APPL in this directory. |
| `SQTBaseDirectoryAlternate1`…`SQTBaseDirectoryAlternate99` | No | Alternate directories searched if the SQT file is not found in `SQTBaseDirectory`. Directories are searched in order until a match is found. |
| `SQTUser` **†** | Yes | Oracle user for running the SQT. In the configuration file, enter the value encrypted the same way as the credentials in `SMAOracleConnection.ini`. |
| `SQTPassword` **†** | Yes | Password for `SQTUser`. In the configuration file, enter the value encrypted the same way as the credentials in `SMAOracleConnection.ini`. |
| `SQTDatabase` **†** | Yes | Oracle service name for the database connection used to run the SQT. |
| `SQTOverrideDatabase` **†** | No | Overrides `SQTDatabase` on the SQRWT command line only. Use when the database value required for monitoring differs from the value required for the SQRWT command line. |
| `SQTOptions` **†** | No | Miscellaneous options to pass to SQRWT. |
| `SQTErrorFile` **†** | Yes | File path for SQRWT error messages. Set to `GENERATE` (without quotes) to have SMARunDNAJob create a file name from the OpCon job name and its process ID, with the `.err` extension. |
| `SQTReportPath` **†** | Yes | Output directory path passed to SQRWT. The directory must exist. |
| `SQTResponseFilePath` **†** | Yes | Directory for the temporary response file written during job processing. The directory must exist. SMARunDNAJob deletes the response file when the job finishes. |

## Processing Options

The Processing Options settings control job-level behavior including error reporting thresholds and date formatting.

| Setting | Required | Description |
|---|---|---|
| `networknodenbr` **†** | No | Network node number. Can also be set in the environment file or on the command line. If not set in any location, the most recently created active entry in the `NTWKNODE` table is used. |
| `ListErrorDetail` **†** | Yes | Set to `true` to display error messages from the `QUEAPPLERROR` table in the log. Set to `false` to suppress error text (useful when error messages contain sensitive data). |
| `MSQUERRThreshold` **†** | Yes | A whole number. When set to `0`, any row in `QUEAPPLERROR` that does not match an ignore mask fails the job. When set to a non-zero value, the job is marked failed only when the number of those rows exceeds this threshold, or when a row matches an error mask. See [SMAErrorWordsFile](../reference/sma-error-words-file.md). |
| `OrganizationNumber` **†** | Yes | A whole number. Organization number used for lookups in the `BANKORGYEARMONTHDAY` table. |
| `DefaultParameterDateFormat` **†** | Yes | Default date format used when computing date offsets for parameter values (for example, `dd-MM-yy`). Can be overridden per parameter on the command line. |

## DriveMappings

Use DriveMappings when SMARunDNAJob needs to connect to network shares as mapped drives. Define one mapping per numbered setting (Drive1, Drive2, and so on).

| Setting | Required | Description |
|---|---|---|
| `Drive1`…`Drive99` | No | Drive mapping definition. Each value contains four fields separated by a pipe (`\|`): local drive letter, share name, user name, user password. The password field can be the name of an encrypted password file created with SMACreatePasswordFile. For example: `Z:\|\\server\share\|domain\user\|passwordfile`. If the drive is already mapped, SMARunDNAJob uses the existing mapping. If a mapping fails, the job fails. |

SMARunDNAJob maps the drives before it checks the directories named in the other settings, so those settings can use the mapped drive letters.

## Output File Handling

The Output File Handling settings control whether and where SMARunDNAJob copies the output files after a job completes. Enable each copy target individually (`CopyReportToOutput`, `CopyReportToOptical`, `CopyReportToPartner`), then set the corresponding destination path. All six settings must be present in the file; a directory setting can be left empty when its copy setting is `false`.

| Setting | Required | Description |
|---|---|---|
| `OutputReportDirectory` | Yes | If `CopyReportToOutput` is `true`, SMARunDNAJob creates the directory `OutputReportDirectory\<effective date>\<queue number>` for the job's output files. The effective date is in `YYYYMMDD` format. |
| `CopyReportToOutput` **†** | Yes | Set to `true` or `false`. Must be `true` when `CopyReportToOptical` or `CopyReportToPartner` is `true`. |
| `OpticalReportDirectory` | Yes | If `CopyReportToOptical` is `true`, the output files are copied to this directory. If a file with the same name already exists there, SMARunDNAJob adds a number to the end of the copied file's name. |
| `PartnerReportDirectory` | Yes | If `CopyReportToPartner` is `true`, the output files are copied to `PartnerReportDirectory\<effective date>\<queue number>`. Separate multiple destinations with a semicolon. |
| `CopyReportToOptical` **†** | Yes | Set to `true` to copy the output files to `OpticalReportDirectory`, or `false`. |
| `CopyReportToPartner` **†** | Yes | Set to `true` to copy the output files to each `PartnerReportDirectory` destination, or `false`. |
| `DistributionTicketDirectory` | No | Directory for Distribution Ticket files. When this setting is not empty and either `CopyReportToOptical` or `CopyReportToPartner` is `true`, SMARunDNAJob creates a Distribution Ticket file instead of copying the files itself. See [Distribution tickets](#distribution-tickets). |
| `DistributionJobScheduleName` | With `DistributionTicketDirectory` | Schedule name for the `$JOB:ADD` event generated for a Distribution Ticket. |
| `DistributionJobJobName` | With `DistributionTicketDirectory` | Job name for the `$JOB:ADD` event generated for a Distribution Ticket. |
| `DistributionJobFrequency` | With `DistributionTicketDirectory` | Frequency for the `$JOB:ADD` event generated for a Distribution Ticket. |

Starting with version 26.0.1, SMARunDNAJob checks that each copy destination exists before it submits the DNA job, and a copy or Distribution Ticket that fails makes the job fail with exit code `1`.

### Distribution tickets

When a Distribution Ticket is created, SMARunDNAJob writes a file named `DT_<timestamp>_<process ID>.ini` to `DistributionTicketDirectory`. The file has a `[DistributionTicket]` section with the following values:

| Value | Description |
|---|---|
| `EffectiveDate` | The job's effective date, in `YYYYMMDD` format. |
| `SqtQueueNumber` | The DNA queue number of the job. |
| `SourceFiles` | The directory that holds the job's output files (`OutputReportDirectory\<effective date>\<queue number>`). |
| `OpticalReportDirectory` | The `OpticalReportDirectory` setting. |
| `PartnerReportDirectory` | The `PartnerReportDirectory` setting. |

SMARunDNAJob then sends a `$JOB:ADD` event that adds the job named by `DistributionJobJobName` from the schedule named by `DistributionJobScheduleName` to the current schedule date, using `DistributionJobFrequency`. The event passes two job instance properties: `JOB`, set to the schedule and job name of the DNA job, and `FN`, set to the full path of the Distribution Ticket file.
