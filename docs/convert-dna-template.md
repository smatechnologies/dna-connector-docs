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

The Convert DNA Template program (`SMAConvertDNATemplate.exe`) connects to the Fiserv DNA Oracle database, extracts DNA template information, and uses the OpCon Rest-API to import the extracted definitions as OpCon schedules and jobs. Use this program to migrate existing Fiserv DNA templates into OpCon rather than creating each job manually.

The program reads its settings from `SMAConvertDNATemplate.ini` in the directory where `SMAConvertDNATemplate.exe` is installed. To use a different file, start the program with `-ConfigFile=<path and file name>`. The file in use is shown in the **Configuration File** field when the program opens.

## Configure the program

To open the configuration screen, select **Edit Configuration**. The configuration screen has five tabs: **Oracle Connection**, **OpCon Connection**, **Schedule Defaults**, **Job Defaults** and **Parameter Substitutions**.

When you finish, select one of the following:

| Button | Result |
|---|---|
| **Keep Change** | Uses the changes for this session only. |
| **Keep Changes, Save to File** | Uses the changes and saves them to the configuration file in use. |
| **Keep Changes, Save to New File** | Uses the changes and saves them to a new configuration file. |
| **Discard Change** | Closes the screen without using the changes. |

### Oracle Connection tab

| Field | Description |
|---|---|
| **Username** | The Oracle user name for connecting to the Fiserv DNA database. |
| **Password** | The Oracle user password. This field cannot be edited on the screen. Set the password in the configuration file (see the note below). |
| **Use DSN** | Select to use a DSN for the connection instead of direct connection details. |
| **Hostname** | The host name of the Fiserv DNA Oracle database server. Required when **Use DSN** is not selected. |
| **Port** | The port for the Oracle database connection. Required when **Use DSN** is not selected. |
| **Database** | The Oracle service name or database name. |

:::info NOTE
Set the password with the `OraclePassword` setting in the `[Oracle Parameters]` section of `SMAConvertDNATemplate.ini`. Two forms are accepted:

- **The name of an encrypted password file** created with SMACreatePasswordFile. Preferred — the credential is never written into the configuration file.
- **The password itself**, in plain text. If you use this form, remove the password from the file as soon as the conversion is complete.
:::

### OpCon Connection tab

Use the **OpCon Connection** tab to specify values used for establishing the OpCon Rest-API connection.

| Field | Description |
|---|---|
| **API URL** | The URL of the target OpCon system Rest-API server. The program keeps only the scheme, server name and port of the URL you enter, and adds `/api/`. |
| **API Authorization Token** | A valid application token that provides the required authentication. When you save the configuration, the token is written to the configuration file. |
| **Schedule Name Conflict Handling** | What to do when a schedule with the same name already exists in OpCon. Select **Create New Schedule** to always create a new schedule with each upload, or **Use Existing Schedule** to add the jobs to the existing schedule. |

### Schedule Defaults tab

Use the **Schedule Defaults** tab to specify default values for OpCon schedules created during the conversion. For example, adding a `DNA_` prefix helps visually distinguish converted DNA schedules in the OpCon interface.

| Field | Description |
|---|---|
| **Prefix** | A prefix added to each converted schedule name. |
| **Start Time** | The time of day the schedule is released, in `hh:mm` format. |
| **Use Master Holiday Calendar** | When selected, the Master Holiday Calendar is used for the schedule. |
| **Workdays** | The number of workdays in the schedule's week: `5`, `6` or `7`. |
| **Subschedule Flag** | Marks the schedule as a subschedule. |
| **Autobuild (Days in Advance)** | Number of days in advance to start building the schedule. |
| **Autobuild (Days)** | Number of days to build forward from the start date. |

### Job Defaults tab

| Field | Description |
|---|---|
| **JobType** | The type of OpCon job to create. Select **ACS** to create Fiserv DNA ACS job definitions, or **Windows** to create Windows job definitions that run `SMARunDNAJob.exe`. |
| **Prefix** | A prefix added to each converted job name. By default, the APPL name and APPL number are used as the OpCon job name. If multiple instances of the same APPL name and number exist in the same schedule, a unique identifier is appended. |
| **Machine Name** | The name of the OpCon machine (Agent) the jobs are assigned to. |
| **Machine Group** | Machine group for job assignment. Either **Machine Name** or **Machine Group** must be set. |
| **Machine Group (Each)** | Assigns the job to each machine in the group. |
| **Frequency** | Frequency applied to each converted job. |
| **Start Offset** | Time-of-day offset for starting the job, in `hh:mm` format. |
| **Absolute/Relative** | Specifies whether the start offset is absolute (`A`) or relative (`R`). |
| **Build Status** | Default status for the job when added to a schedule: **On Hold**, **Release**, **Do Not Schedule**, **To Be Skipped** or **Disable Frequency**. |

Windows jobs run under the service account with normal priority, and fail when the exit code is not `0`. Their command line and working directory come from the `JobCommand` and `JobWorkingDirectory` settings in the configuration file (see [Settings in the configuration file only](#settings-in-the-configuration-file-only)).

### Parameter Substitutions tab

Use the **Parameter Substitutions** tab to define text replacements applied to parameter values during conversion. Select **New** to add a substitution, or select an existing substitution, change it and select **Update**.

| Field | Description |
|---|---|
| **Mask** | The text pattern, as a regular expression, to search for in parameter values. |
| **Desired String** | The replacement text. |

### Settings in the configuration file only

The following settings in `SMAConvertDNATemplate.ini` are not shown on the configuration screen.

| Section | Setting | Description |
|---|---|---|
| `[General]` | `DirectoryForXMLFiles` | Required. The program does not start if this setting is empty. |
| `[Oracle Parameters]` | `OraclePassword` | The Oracle password, or the name of an encrypted password file. See the note under [Oracle Connection tab](#oracle-connection-tab). |
| `[Oracle Parameters]` | `OracleDSN` | The DSN to use when `OracleUseDSN` is `True`. |
| `[Job Defaults]` | `JobCommand` | For Windows jobs: the command placed before each job's generated SMARunDNAJob arguments. For example: `"[[PathSMADNA]]\SMARunDNAJob.exe" -ConfigFile=[[PathSMADNAConfig]]\SMARunDNAJob.ini`. Both global properties are described under [Install the Fiserv DNA job sub-type](./installation/fiserv-dna-subtype.md). |
| `[Job Defaults]` | `JobWorkingDirectory` | For Windows jobs: the working directory for each job. Using a Global Property is recommended. |
| `[Skip APPL]` | `SkipAPPL1`, `SkipAPPL2`, … | APPL names to leave out of the conversion. |
| `[Parameter Substitutions]` | `Substitution1`, `Substitution2`, … | The substitutions shown on the **Parameter Substitutions** tab, each in the form `MASK\|\|\|REPLACEMENT\|\|\|`, where `MASK` is the **Mask** and `REPLACEMENT` is the **Desired String**. |

## Convert APPLs to OpCon jobs

After configuring SMAConvertDNATemplate, connect to the Fiserv DNA database and export a template to OpCon.

To convert APPLs to OpCon jobs, complete the following steps:

1. Select **Connect to Database**. A list of DNA templates loads into the list.
2. Select a template to display the APPLs (jobs) associated with it.
3. When the template is ready for export, select **Export to OpCon**. The **Export to OpCon** window opens with the template name as the schedule name.
4. Confirm or change the following fields:
   - **Schedule Name** — The schedule name to use in OpCon. Cannot include special characters.
   - **Frequency** — The frequency to assign to the schedule and its jobs. Cannot include special characters.
   - **SubSchedule** — Select to create the schedule as a subschedule.
5. Select **Export to API**. The program creates the schedule, its jobs, the frequency and the dependencies between the jobs through the OpCon Rest-API. When the export completes, the message `Export successful.` is displayed.

If the **API URL** or **API Authorization Token** is missing, the export does not start and a message names the missing setting.

After the export, the schedule structure, job definitions, and workflow dependencies are visible in OpCon and ready to run.
