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

When you create a Windows job in OpCon and select **Fiserv DNA** as the sub-type, the job definition form displays DNA-specific fields. Use the **JobTypes** list to select **DNA Job** or **File Loader**. The **DNA Job** tab holds the **Job Details**, **Job Parameters**, and **Job DNA Query** tabs described below. The form also has **File Loader** and **Other** tabs.

## Job definition tabs

### Job Details tab

The **Job Details** tab provides fields for the DNA job's core identifying information:

- **Config File Name** — The SMARunDNAJob configuration file for the job. The sub-type fills in `[[PathSMADNAConfig]]\SMARunDNAJob.ini` when you add a job from the **Job DNA Query** tab.
- **Application Name** — The name of the Fiserv DNA application (APPL) to run.
- **Application Number** — The numeric identifier for the Fiserv DNA application.
- **Effective Date** — The processing date for the DNA job, in `YYYY/MM/DD` format.
- **Cycle Code Not Required** — Lets a job that has cycle codes defined in the database run without cycle codes. Corresponds to the `-CycleCodeNotRequired` command-line argument.

![DNA job definition - Job Details tab](../../static/img/dna-job-definition-1.png)

### Job Parameters tab

The **Job Parameters** tab lists the DNA job parameters passed to the job at run time, each with a **Name** and a **Value**. Parameters correspond to the `-P1` through `-P99` command-line arguments. Cycle codes (for example, `EOM` for end-of-month) correspond to the `-C1` through `-C99` command-line arguments. When you add a job from the **Job DNA Query** tab, its selected cycle codes appear on the **Other** tab.

### Job DNA Query tab

The **Job DNA Query** tab lets you query the Fiserv DNA database directly from within OpCon to look up job definitions and auto-populate the job detail fields.

To query the Fiserv DNA database, complete the following steps:

1. In **Query Name**, enter the name of the job to query.
2. Select **Query DNA**. The matching jobs appear in **Query Results**.
3. Select a job in **Query Results** to display its details.
4. Review the job details, including each parameter's code, description, whether it is required, data type, default value, and value, and the job's cycle codes.
5. Select the parameters and cycle codes to include in the job.
6. Select **Add to OpCon** to auto-populate the selected values into the job definition.

The form returns to the **Job Details** tab with the application name, application number, configuration file, parameters, and cycle codes filled in.

![DNA job definition - Job DNA Query tab](../../static/img/dna-job-definition-2.png)

## FAQs

**Q: Where is the Fiserv DNA sub-type installed?**

A: The sub-type is a plug-in for Enterprise Manager. Install it on each machine running Enterprise Manager. See [Install the Fiserv DNA sub-type](../installation/fiserv-dna-subtype.md) for instructions.

**Q: Why is the Fiserv DNA sub-type not visible in the job sub-type list?**

A: The sub-type may not be registered in the OpCon database. See [Troubleshooting tips](../reference/troubleshooting-tips.md) for the SQL script to add the sub-type record.
