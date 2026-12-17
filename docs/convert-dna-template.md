---
title: Convert DNA Template
sidebar_label: Convert DNA Template
description: "How to configure and use the SMAConvertDNATemplate program to import Fiserv DNA templates into OpCon as schedules and jobs."
tags:
  - Procedural
  - OpCon User
  - DNA Connector
---

# Convert DNA Template

## What is it?

The Convert DNA Template program (`SMAConvertDNATemplate.exe`) connects to the Fiserv DNA Oracle database, extracts DNA template information, and uses the OpCon REST API to create the extracted definitions as OpCon schedules and jobs. Use this program to migrate existing Fiserv DNA templates into OpCon rather than creating each job manually.

Starting with version 26.0.1, the program creates schedules and jobs through the OpCon REST API. Earlier versions created XML files for the OpCon DDI service instead.

The program reads its settings from `SMAConvertDNATemplate.ini` in its own directory. To use a different file, start the program with `-ConfigFile=<path>`. The **Configuration File** field of the startup window shows the file in use.

## Configure the program

To open the **SMAConvertDNATemplate Configuration** window, select **Edit Configuration** in the startup window. The window has five tabs.

### Oracle Connection tab

| Field | Description |
|---|---|
| **Username** | The Oracle user name for connecting to the Fiserv DNA database. |
| **Password** | The Oracle user password. The field displays `*** Must be set in .ini file ***`. |
| **Use DSN** | Select to use a DSN for the connection instead of direct connection details. When selected, enter the DSN. |
| **Hostname** | The host name of the Fiserv DNA Oracle database server. Required when **Use DSN** is cleared. |
| **Port** | The port for the Oracle database connection. Required when **Use DSN** is cleared. |
| **Database** | The Oracle service name or database name. |

:::info NOTE
Set the password in `SMAConvertDNATemplate.ini`, with the `OraclePassword` setting in the `[Oracle Parameters]` section. Two forms are accepted:

- **The name of an encrypted password file** created with SMACreatePasswordFile. Preferred — the credential is never written into the configuration file.
- **The password itself**, in plain text. If you use this form, remove the password from the file as soon as the conversion is complete.
:::

### OpCon Connection tab

Use the **OpCon Connection** tab to specify the values used to connect to the OpCon REST API.

| Field | Description |
|---|---|
| **API URL** | The URL of the OpCon REST API server, for example `https://<server>:<port>`. The program uses the scheme, server name, and port from this value and adds the `/api/` path itself. |
| **API Authorization Token** | A valid OpCon application token that provides the required authentication. |
| **Schedule Name Conflict Handling** | What to do when a schedule with the export's schedule name already exists in OpCon. See the options below. |

| Option | Result |
|---|---|
| **Create New Schedule** | Creates a new schedule. If the name is already in use, the program adds `_1`, `_2`, and so on to the name until it is unique. This is the default. |
| **Use Existing Schedule** | Updates the existing schedule with the values from the **Schedule Defaults** tab and adds the jobs to it. If the existing schedule does not use job-level frequencies, the program creates a new schedule with a numbered name instead. |

### Schedule Defaults tab

Use the **Schedule Defaults** tab to specify default values for OpCon schedules created during the conversion. For example, adding a `DNA_` prefix helps visually distinguish converted DNA schedules in the OpCon interface.

| Field | Description |
|---|---|
| **Prefix** | A prefix added to the template name to form the default schedule name. |
| **Start Time** | The time of day the schedule starts, in `hh:mm` format. |
| **Use Master Holiday Calendar** | When selected, the Master Holiday Calendar is used for the schedule. |
| **Workdays** | The schedule's work week: `5` (Monday to Friday), `6` (Monday to Saturday), or `7` (every day). |
| **Subschedule Flag** | Creates the schedule as a subschedule. A subschedule has no autobuild settings. |
| **Autobuild (Days in Advance)** | Number of days in advance to start building the schedule. |
| **Autobuild (Days)** | Number of days to build. Must be from 1 to 99. |

### Job Defaults tab

| Field | Description |
|---|---|
| **JobType** | The job type to create. Select **ACS** to create Fiserv DNA ACS job definitions, or **Windows** to create Windows job definitions that run `SMARunDNAJob.exe`. |
| **Prefix** | A prefix added to the APPL name to form each OpCon job name. If a job name is already in use in the schedule, the program makes it unique. |
| **Machine Name** | The OpCon machine the jobs run on. The machine must exist in OpCon and be of type **Fiserv DNA** for ACS jobs, or **Windows** for Windows jobs. Either **Machine Name** or **Machine Group** is required. |
| **Machine Group** | A machine group for the jobs, instead of a single machine. The group must exist in OpCon and be of the same type as the job. When set, it is used instead of **Machine Name**. |
| **Machine Group (Each)** | Runs each job on each machine in the machine group. |
| **Frequency** | The default frequency name for the jobs. You can change it when you export. |
| **Start Offset** | Time offset for starting each job, in `hh:mm` format. |
| **Absolute/Relative** | `A` (absolute) or `R` (relative) start offset. |
| **Build Status** | The status of each job when the schedule is built: **On Hold**, **Release**, **Do Not Schedule**, **To Be Skipped**, or **Disable Frequency**. |

### Parameter Substitutions tab

Use the **Parameter Substitutions** tab to define text replacements applied to parameter values during conversion. Select **New** to add a substitution, or select an existing one, change it, and select **Update**.

| Field | Description |
|---|---|
| **Mask** | The regular expression to search for in parameter values. |
| **Desired String** | The replacement text. |

### Save the configuration

Select one of the following buttons to close the configuration window:

| Button | Result |
|---|---|
| **Keep Change** | Uses the changes for this session without saving them. |
| **Keep Changes, Save to File** | Uses the changes and saves them to the current configuration file. |
| **Keep Changes, Save to New File** | Uses the changes and saves them to a new configuration file. |
| **Discard Change** | Closes the window without using the changes. |

## Settings available only in the configuration file

The following settings in `SMAConvertDNATemplate.ini` have no field in the configuration window.

| Section | Setting | Description |
|---|---|---|
| `[Oracle Parameters]` | `OraclePassword` | The Oracle user password, or the name of an encrypted password file. See the note under [Oracle Connection tab](#oracle-connection-tab). |
| `[Job Defaults]` | `JobCommand` | Used when **JobType** is **Windows**. The start of each job's command line, for example `"[[PathSMADNA]]\SMARunDNAJob.exe" -ConfigFile=[[PathSMADNAConfig]]\SMARunDNAJob.ini`. The program adds the `-ApplName`, `-ApplNumber`, `-P` and `-C` arguments for each APPL. Both global properties are described under [Install the Fiserv DNA job sub-type](./installation/fiserv-dna-subtype.md). |
| `[Job Defaults]` | `JobWorkingDirectory` | Used when **JobType** is **Windows**. The working directory for each job. |
| `[Skip APPL]` | `SkipAPPL1`, `SkipAPPL2`, … | APPL names to leave out of the conversion. An APPL with one of these names is not converted to a job. |
| `[Parameter Substitutions]` | `Substitution1`, `Substitution2`, … | Parameter substitutions, in the form `MASK\|\|\|DESIRED\|\|\|`, where `MASK` is the mask and `DESIRED` is the desired string. The **Parameter Substitutions** tab edits these settings. |

Windows jobs are created to run under the service account with normal priority, and to fail when the exit code is not `0`.

## Convert APPLs to OpCon jobs

After configuring SMAConvertDNATemplate, connect to the Fiserv DNA database and export a template to OpCon.

To convert APPLs to OpCon jobs, complete the following steps:

1. Select **Connect to Database**. A list of DNA templates loads into the list.
2. Select a template to display the APPLs (jobs) associated with it.
3. Select **Export to OpCon**. The **Export to OpCon** window opens.
4. In **Schedule Name**, review the schedule name. It defaults to the schedule prefix followed by the template name.
5. In **Frequency**, review the frequency name. It defaults to the **Frequency** on the **Job Defaults** tab.
6. Select **Export to API**.

The program checks the export before it changes OpCon. Schedule, frequency, and job names can contain only letters, numbers, spaces, hyphens, and underscores. A schedule name can be up to 40 characters, and a job name up to 64 characters. If a check fails, a message lists each problem and nothing is exported.

When the export succeeds, the message **Export successful.** appears. In OpCon, the schedule contains one job for each APPL in the template, in template order. Each job requires the job before it to finish OK, and all the jobs use the frequency named in the **Export to OpCon** window. If no frequency with that name exists in OpCon, the program creates it.
