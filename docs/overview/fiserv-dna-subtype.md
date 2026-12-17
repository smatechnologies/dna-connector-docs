---
title: Fiserv DNA job sub-type
sidebar_label: Fiserv DNA job sub-type
description: "An overview of the Fiserv DNA job sub-type in OpCon — what it is, what the job definition fields mean, and how to use the DNA query feature."
tags:
  - Conceptual
  - OpCon User
  - DNA Connector
---

# Fiserv DNA job sub-type

## What is it?

The Fiserv DNA job sub-type is a job type embedded within OpCon's Enterprise Manager interface. It allows you to view, add, and edit DNA job details directly within OpCon without switching to a separate tool.

When you create a Windows job in OpCon and select **Fiserv DNA** as the sub-type, the job definition form displays DNA-specific fields. The sub-type builds the `SMARunDNAJob.exe` command line from these fields.

## Job definition fields

The following fields appear above the tabs:

| Field | Description |
|---|---|
| **Connector Location** | The name of a global property that contains the location of the connector. Default: `[[PathSMADNA]]`. The sub-type adds `\SMARunDNAJob.exe` to this value. |
| **User Name** | The Oracle user for running the SQT. Written to the command line as `-SQTUser`. |
| **Password** | The password of the Oracle user. Written to the command line as `-SQTPassword`. Place the value in an encrypted property. |
| **JobTypes** | **DNA Job** for a standard DNA job, or **File Loader** for a file-load job. Selecting a job type shows its tab. |

## Job definition tabs

### DNA Job tab

The **DNA Job** tab contains three tabs.

#### Job Details tab

The **Job Details** tab provides fields for the DNA job's core identifying information:

- **Config File Name** — The SMARunDNAJob configuration file. Written to the command line as `-ConfigFile`.
- **Application Name** — The name of the Fiserv DNA application (APPL) to run. Written to the command line as `-ApplName`.
- **Application Number** — The numeric identifier for the Fiserv DNA application. Written to the command line as `-ApplNumber` when it is set.
- **Effective Date** — The processing date for the DNA job, in `yyyy/mm/dd` format. Written to the command line as `-EffectiveDate` when it is set.
- **Cycle Code Not Required** — When selected, adds `-CycleCodeNotRequired` to the command line.

![DNA job definition - Job Details tab](../../static/img/dna-job-definition-1.png)

#### Job Parameters tab

The **Job Parameters** tab lists DNA job parameters as **Name** and **Value** pairs. Each pair is written to the command line as `-P1`, `-P2` and so on, in the format `PARAMETER_CODE|value`.

#### Job DNA Query tab

The **Job DNA Query** tab lets you query the Fiserv DNA database directly from within OpCon to look up job definitions and auto-populate the job definition fields.

To query the Fiserv DNA database, complete the following steps:

1. Enter a name in **Query Name**.
2. Select **Query DNA**. The jobs that match are listed in **Query Results**.
3. Select a job in **Query Results**. Its number, name, parameters and cycle codes are displayed under **Job Details**.
4. Select the parameters and cycle codes to include in the job.
5. Select **Add to OpCon**. The selected values are copied into the job definition: the application name and number to the **Job Details** tab, the parameters to the **Job Parameters** tab, and the cycle codes to the **Other** tab as `-C1`, `-C2` and so on. **Config File Name** is set to `[[PathSMADNAConfig]]\SMARunDNAJob.ini`.

![DNA job definition - Job DNA Query tab](../../static/img/dna-job-definition-2.png)

### File Loader tab

The **File Loader** tab defines a file-load job. It contains two tabs. The first, also labeled **File Loader**, has the **Config File Name**, **Application Name**, **Application Number** and **Effective Date** fields described above (**Application Name** defaults to `PS_FILELOADER`), plus the following fields, each written to the matching command-line argument:

| Field | Argument |
|---|---|
| **File Name** | `-FileLoad` |
| **File Batch Count** | `-FLBatchCount` |
| **File Record Count** | `-FLRecordCount` |
| **Credits** | `-FLCredits` |
| **Debits** | `-FLDebits` |
| **File Number** | `-FLFileNum` |

The **File Loader Parameters** tab holds the job parameters, in the same way as the **Job Parameters** tab. See [Command-line options](../reference/command-line.md) for what each argument does.

### Other tab

The **Other** tab lists any other command-line arguments as **Name** and **Value** pairs, such as cycle codes (`-C1`) or `-Property4QueueID`. Each pair is written to the command line as `<name>=<value>`.

### Failure Criteria tab

The **Failure Criteria** tab sets how OpCon decides from the exit code whether the job failed. See [Command-line options](../reference/command-line.md#exit-codes) for the exit codes SMARunDNAJob returns.

## FAQs

**Q: Where is the Fiserv DNA sub-type installed?**

A: The sub-type is a plug-in for Enterprise Manager. Install it on each machine running Enterprise Manager. See [Install the Fiserv DNA sub-type](../installation/fiserv-dna-subtype.md) for instructions.

**Q: Why is the Fiserv DNA sub-type not visible in the job sub-type list?**

A: The sub-type may not be registered in the OpCon database. See [Troubleshooting tips](../reference/troubleshooting-tips.md) for the SQL script to add the sub-type record.
