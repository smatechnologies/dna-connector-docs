---
title: Install the Convert DNA Template program
sidebar_label: Convert DNA Template program
description: "How to install the SMAConvertDNATemplate program used to import Fiserv DNA templates into OpCon."
tags:
  - Procedural
  - System Administrator
  - Installation
---

# Install the Convert DNA Template program

## What is it?

The Convert DNA Template program (`SMAConvertDNATemplate.exe`) imports existing Fiserv DNA templates into OpCon as schedules and jobs. Install it on any machine that can connect to both the Fiserv DNA Oracle database and the OpCon Rest-API server.

## Prerequisites

- The machine has network access to the Fiserv DNA Oracle database.
- The machine has network access to the OpCon Rest-API server.
- .NET Framework 4.8 is installed on the machine.

## Install the Convert DNA Template program

To install the Convert DNA Template program, complete the following steps:

1. Copy `SMAConvertDNATemplate.exe` and its supporting files to the directory where the program will run and connect to the Fiserv DNA Oracle database. For example: `C:\SMADNA`.

After installation, proceed to [Convert DNA Template usage](../convert-dna-template.md) to configure and run the program.
