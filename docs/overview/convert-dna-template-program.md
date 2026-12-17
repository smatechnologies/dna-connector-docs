---
title: Convert DNA Template program
sidebar_label: Convert DNA Template program
description: "An overview of the Convert DNA Template program — what it is, how it imports Fiserv DNA templates into OpCon, and when to use it."
tags:
  - Conceptual
  - OpCon User
  - DNA Connector
---

# Convert DNA Template program

## What is it?

The Convert DNA Template program (`SMAConvertDNATemplate.exe`) is a utility that imports existing Fiserv DNA templates (workflows) into OpCon as schedules and jobs. A Fiserv DNA implementation typically includes hundreds of existing templates containing APPLs (jobs). Rather than recreating each job manually in OpCon, SMAConvertDNATemplate extracts the template data from the Fiserv DNA Oracle database and creates the matching schedule, jobs and dependencies in OpCon through the OpCon Rest-API.

Starting with version 26.0.1, the program creates the definitions through the OpCon Rest-API. Earlier versions wrote XML files for the OpCon DDI service to import.

![Convert DNA Template program interface](../../static/img/convert-dna-template-program-1.png)

## How it works

1. SMAConvertDNATemplate connects to the Fiserv DNA Oracle database.
2. It extracts template information, including the APPLs (jobs) in each template, their parameters and cycle codes.
3. You select a template and export it to OpCon.
4. SMAConvertDNATemplate calls the OpCon Rest-API to create the schedule, a job for each APPL, the frequency, and a dependency between each job and the one before it.

The jobs are created either as Fiserv DNA ACS jobs or as Windows jobs that run SMARunDNAJob, depending on the job type you select in the program's configuration.

Once imported, the schedule structure, job definitions, and workflow dependencies are visible in OpCon and ready to run.

## FAQs

**Q: Do I need to use this program if I already have DNA jobs defined in OpCon?**

A: No. The Convert DNA Template program is for the initial migration from Fiserv DNA templates to OpCon. If your DNA jobs are already defined in OpCon, you do not need to use this program.

**Q: Can I run the conversion multiple times?**

A: Yes. What happens when the schedule already exists in OpCon depends on the **Schedule Name Conflict Handling** setting: **Create New Schedule** creates another schedule, and **Use Existing Schedule** adds the jobs to the existing one. Review existing OpCon schedules before exporting again to avoid duplicate job definitions.

**Q: What does the program need to connect to OpCon?**

A: The URL of the OpCon Rest-API server and a valid application token. Both are set on the **OpCon Connection** tab of the configuration screen. See [Convert DNA Template](../convert-dna-template.md).
