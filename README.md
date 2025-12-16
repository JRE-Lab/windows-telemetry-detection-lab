# Windows Telemetry Detection Lab

This repository contains materials for a Windows telemetry detection lab. It shows how to install and configure Sysmon on a Windows host, generate endpoint telemetry, convert Sigma rules to SIEM queries, and create detection analytics in a SIEM like Microsoft Sentinel or Splunk.

## Overview

You will:
- Build a Windows VM and install Sysmon (part of Sysinternals) with a custom configuration.
- Generate telemetry by executing living-off-the-land commands and common adversary techniques.
- Collect Sysmon events and forward them to a SIEM (e.g., Windows Event Collector / Log Analytics agent).
- Develop Sigma rules to detect suspicious behaviors and convert them into Kusto Query Language (KQL) or Splunk SPL queries.
- Create analytic rules (alerting logic) in your SIEM to trigger incidents.
- Investigate and document an example incident using the telemetry.

All data used in this lab comes from your own test environment; no sensitive data is required.
