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

The Convert DNA Template program (`SMAConvertDNATemplate.exe`) imports existing Fiserv DNA templates into OpCon as schedules and jobs. Starting with version 26.0.1, it creates them through the OpCon REST API. Install it on any machine that can connect to both the Fiserv DNA Oracle database and the OpCon REST API.

## Prerequisites

- The machine has network access to the Fiserv DNA Oracle database.
- The machine has network access to the OpCon REST API.
- You have an OpCon application token for the REST API.
- .NET Framework 4.8 is installed on the machine.

## Install the Convert DNA Template program

Copy the contents of the `SMAConvertDNATemplate` folder of the connector package, including `SMAConvertDNATemplate.exe` and `SMAConvertDNATemplate.ini`, to the directory where the program will run. For example: `C:\SMADNA`.

After installation, proceed to [Convert DNA Template usage](../convert-dna-template.md) to configure and run the program.
