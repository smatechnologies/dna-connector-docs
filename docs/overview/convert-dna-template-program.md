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

The Convert DNA Template program (`SMAConvertDNATemplate.exe`) is a utility that imports existing Fiserv DNA templates (workflows) into OpCon as schedules and jobs. A Fiserv DNA implementation typically includes hundreds of existing templates containing APPLs (jobs). Rather than recreating each job manually in OpCon, SMAConvertDNATemplate extracts the template data from the Fiserv DNA Oracle database and creates the schedule, jobs, and dependencies in OpCon through the OpCon REST API.

Starting with version 26.0.1, the program uses the OpCon REST API. Earlier versions created XML files for the OpCon DDI (Data Definition Interface) service instead.

![Convert DNA Template program interface](../../static/img/convert-dna-template-program-1.png)

## How it works

1. SMAConvertDNATemplate connects to the Fiserv DNA Oracle database.
2. It extracts template information, including the APPLs (jobs) in each template and their parameters and cycle codes.
3. When you export a template, it checks the schedule name, job names, frequency, and machine or machine group against OpCon.
4. It creates or updates the OpCon schedule, creates one job for each APPL, and makes each job depend on the job before it.

Once imported, the schedule structure, job definitions, and job dependencies are visible in OpCon and ready to run.

## FAQs

**Q: Do I need to use this program if I already have DNA jobs defined in OpCon?**

A: No. The Convert DNA Template program is for the initial migration from Fiserv DNA templates to OpCon. If your DNA jobs are already defined in OpCon, you do not need to use this program.

**Q: Can I run the conversion multiple times?**

A: Yes. What happens to an existing schedule with the same name depends on the **Schedule Name Conflict Handling** option: **Create New Schedule** creates a schedule with a numbered name, and **Use Existing Schedule** adds the jobs to the existing schedule. Review existing OpCon schedules before exporting again to avoid duplicate job definitions. See [Convert DNA Template](../convert-dna-template.md).

**Q: What does the program need to connect to OpCon?**

A: The URL of the OpCon REST API and a valid OpCon application token, entered on the **OpCon Connection** tab of the configuration window.
