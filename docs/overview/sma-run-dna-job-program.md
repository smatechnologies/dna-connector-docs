---
title: SMARunDNAJob program
sidebar_label: SMARunDNAJob program
description: "An overview of the SMARunDNAJob program — what it is, how it starts and monitors Fiserv DNA jobs, and when to use it."
tags:
  - Conceptual
  - OpCon User
  - DNA Connector
---

# SMARunDNAJob program

## What is it?

SMARunDNAJob is a command-line program that starts and monitors jobs on the Fiserv DNA platform. When OpCon runs a DNA job, it calls `SMARunDNAJob.exe` with the job's parameters. SMARunDNAJob submits the job to the Fiserv DNA processing queue and monitors its status until completion.

An enhanced monitoring option provides visibility into the job's status as it runs by tracking the active Oracle session associated with the DNA process.

SMARunDNAJob exits with one of the following codes:

| Exit code | Meaning |
|---|---|
| `0` | Job completed successfully. |
| `1` | Job failed. Check the log file for details. |
| `5001` | File-load job completed with `TBL` (partial load) status rather than full `LOAD` status. |
| Any other value | Passed through unchanged from SQRWT, or from the program named in `AdditionalErrorCheckPath` when it runs. |

## File-load jobs

A file-load job is a special DNA job type that processes a file into the Fiserv DNA system. Use the `-FileLoad` command-line argument to run a job in file-load mode. SMARunDNAJob tracks five counters for the file-load operation — batch count, record count, credits, debits, and file number — and stores each in an OpCon property you specify on the command line.

When the file-load job completes, DNA reports one of two statuses:

- **LOAD** — The file was fully loaded. SMARunDNAJob exits with code `0`.
- **TBL** — The file was partially loaded (table load only). SMARunDNAJob exits with code `5001`.

See [Command-line options](../reference/command-line.md) for the `-FileLoad` and related arguments.

## How it works

SMARunDNAJob requires the following to run DNA jobs:

- ODAC (Oracle Data Access Components)
- Oracle client software
- SQRWT (SQL Report Writer) — the Fiserv DNA program that runs jobs

SMARunDNAJob reads its settings from `SMARunDNAJob.ini` and connects to the Fiserv DNA Oracle database using the Oracle connection file (`SMAOracleConnection.ini`). It then passes the job parameters to SQRWT and monitors the Oracle session until the job completes or times out.

For full configuration details, see [SMARunDNAJob program configuration](../configuration/sma-run-dna-job-program.md).

## FAQs

**Q: What is enhanced monitoring?**

A: Enhanced monitoring tracks the active Oracle session associated with the running DNA job. SMARunDNAJob checks the Oracle `V$SESSION` or `GV$SESSION` table every 10 seconds. If no active session is found for longer than `LostSessionTimeoutSeconds`, SMARunDNAJob reports the job as failed. Configure enhanced monitoring with the `[Enhanced Monitoring]` settings in `SMARunDNAJob.ini`; a `LostSessionTimeoutSeconds` value of `0` disables the lost-session check. See [SMARunDNAJob configuration settings](../configuration/sma-run-dna-job-program.md#enhanced-monitoring).

**Q: When should I use `GV$SESSION` instead of `V$SESSION`?**

A: Use `GV$SESSION` (by setting `Cluster=true` in the configuration) when the Fiserv DNA Oracle environment uses multiple Oracle nodes (RAC). `V$SESSION` covers a single node only. Oracle recommends `GV$SESSION` for multi-node environments.
