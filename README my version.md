# Windows-ETW-Provider-Investigation
## Overview
### 1. What Is Event Tracing for Windows?

Event Tracing for Windows (ETW) is a Windows operating-system tracing framework that enables detailed event collection from the kernel, system components, drivers, and applications.

ETW is designed to provide efficient telemetry for diagnostics, performance analysis, troubleshooting, and security investigations.

Unlike conventional event logging, ETW can expose lower-level operational details through specialized providers and trace sessions.

From a DFIR perspective, this makes ETW useful for investigating activity that may not be fully represented in standard Windows event logs.

### 2. ETW Architecture

ETW involves several important components.

#### Providers

Providers generate events.

Examples include:

- Microsoft-Windows-Kernel-Process
- Microsoft-Windows-PowerShell
- Microsoft-Windows-TCPIP
- Microsoft-Windows-DNS-Client
- Microsoft-Windows-Kernel-Registry

Each provider has a unique GUID that identifies it.

#### Controllers

Controllers configure and manage ETW tracing sessions.

They determine which providers are enabled and configure collection parameters such as output files and tracing options.

The Windows `logman.exe` utility can be used to manage ETW trace sessions.

#### Consumers

Consumers process or analyze the events produced by providers.

Collected ETW data can be inspected through tools that understand ETL trace files and their event metadata.

### 3. ETW Providers and GUIDs

An ETW provider represents a source of event telemetry.

Each provider has a GUID that uniquely identifies it.

A provider may expose multiple event types and keywords.

The GUID is useful when identifying and enabling the correct provider during trace collection.

### 4. Keywords and Event Levels

Providers can define keywords that group related categories of events.

For example, the Kernel-Process provider exposes keywords associated with:

- Process activity.
- Thread activity.
- Image activity.
- Job activity.
- Process freezing.

Event levels help classify event severity or importance, depending on the provider's implementation.

Keywords and levels help control which events are collected.

### 5. ETW Trace Sessions

A trace session controls the collection of ETW events.

A session can enable one or more providers and write the collected data to a trace file.

In this investigation, a dedicated session named `Lab150-KernelProcess` was created to collect telemetry from the Microsoft-Windows-Kernel-Process provider.

The output was saved as an ETL file.

### 6. ETL Files

ETL stands for Event Trace Log.

It is a binary format used to store ETW trace data.

An ETL file can contain:

- Event timestamps.
- Provider identifiers.
- Event identifiers.
- Process and thread metadata.
- Event payloads.
- Trace-session metadata.

ETL files are valuable forensic artifacts because they preserve structured tracing information for later examination.

### 7. ETW XML Analysis

ETL traces can be converted into XML for inspection.

XML representation can make provider names, event identifiers, timestamps, and event payloads easier to examine.

However, searching XML using broad text patterns can produce excessive and misleading matches.

Reliable analysis requires examining complete event records and validating their metadata and payloads.

### 8. ETW in Digital Forensics

ETW can support several DFIR activities:

- Process execution investigation.
- Thread and image-load analysis.
- PowerShell activity investigation.
- DNS and network activity examination.
- Registry operation analysis.
- System troubleshooting and behavioral reconstruction.

ETW data should be correlated with other evidence sources, such as Sysmon, Windows Event Logs, EDR telemetry, and file-system artifacts.

### 9. ETW and Security Monitoring

Security teams can use ETW telemetry to improve endpoint visibility.

For example:

- Kernel-Process telemetry can provide process-related context.
- PowerShell telemetry can support script execution investigations.
- DNS Client telemetry can provide DNS activity context.
- TCPIP telemetry can support network behavior investigations.
- Kernel-Registry telemetry can support registry modification investigations.

Provider availability does not mean every possible event is automatically collected. The relevant provider must be enabled with suitable tracing settings.

### 10. Important Investigation Considerations

ETW data requires careful interpretation.

A provider event is not automatically evidence of malicious activity.

Investigators should validate:

1. Provider name and GUID.
2. Event ID and version.
3. Event timestamp.
4. Process and thread identifiers.
5. Event payload.
6. Trace-session configuration.
7. Potential event loss.
8. Correlation with independent evidence.

ETW collection also has limitations. An incorrectly configured session, disabled provider, incomplete capture window, or unsupported event keyword can affect the available evidence.

### 11. Conclusion

ETW provides a flexible framework for collecting detailed Windows telemetry.

Understanding providers, GUIDs, keywords, trace sessions, and ETL files enables investigators to collect and analyze low-level operating-system activity.

For DFIR practitioners, ETW is a valuable complementary evidence source for reconstructing endpoint behavior and investigating suspicious process, scripting, registry, and network activity.

This lab investigates Event Tracing for Windows (ETW) as a source of low-level operating system telemetry for digital forensics and incident response.

The investigation focuses on identifying ETW providers, examining provider metadata, collecting Kernel-Process events, generating controlled process activity, and analyzing the resulting ETL trace.

The objective is to understand how ETW can provide additional visibility into process activity and how its collected telemetry can support endpoint investigations.

## Lab Environment

| Component | Details |
|---|---|
| Hostname | DESKTOP-9MMM37V |
| Operating System | Windows Pro |
| OS Build | 26200 |
| Architecture | 64-bit |
| Firmware | UEFI |
| PowerShell | PowerShell 7.7.0 |
| ETW Utility | logman.exe |
| Primary Provider | Microsoft-Windows-Kernel-Process |
| Investigation Date | 30 November 2026 |
| Lab Directory | C:\DFIR-Lab150 |

## Lab Objectives

### Primary Objectives

1. Understand the architecture and purpose of Event Tracing for Windows.
2. Identify the roles of ETW providers, controllers, consumers, and trace sessions.
3. Enumerate installed ETW providers and identify their associated GUIDs.
4. Examine provider metadata, event levels, keywords, and available channels.
5. Identify providers relevant to endpoint detection and digital forensics.
6. Understand how Windows manages active ETW trace sessions.
7. Create and manage a dedicated trace session using `logman.exe`.
8. Collect process-related telemetry using the Microsoft-Windows-Kernel-Process provider.
9. Generate controlled process activity to establish a known investigation window.
10. Preserve the resulting ETL trace as primary evidence.
11. Convert ETL data into a readable XML representation.
12. Examine provider information, timestamps, event identifiers, and event payloads.
13. Understand the limitations of broad text-based searches against large trace files.
14. Verify the existence and metadata of collected forensic artifacts.
15. Generate SHA-256 hashes to support evidence-integrity verification.

### Analytical Objectives

- Distinguish provider inventory information from actual event evidence.
- Differentiate pre-existing system activity from controlled lab activity.
- Avoid attributing an event to a process without validating its PID and timestamp.
- Recognize the significance and limitations of ETW trace loss counters.
- Understand why ETW telemetry should be correlated with other forensic sources.

### Expected Learning Outcome

By completing this lab, the investigator should be able to identify useful ETW providers, configure a basic ETW collection session, preserve and inspect ETL evidence, and explain how ETW telemetry can support Windows endpoint investigations.


## Lab Scenario

### Scenario Background

An organization is strengthening its Windows endpoint investigation capabilities. Its security team wants to understand whether Event Tracing for Windows (ETW) can provide additional visibility into operating-system and process activity during a security investigation.

The team already has conventional Windows event logs and endpoint monitoring in place. However, investigators want to become familiar with lower-level Windows telemetry that may provide useful context when reconstructing process execution and related system behavior.

You have been assigned to conduct a controlled ETW investigation on a Windows workstation.

### Investigation Requirements

The investigation begins with collecting host baseline information and identifying the ETW providers available on the workstation.

You must examine selected providers associated with process execution, PowerShell, DNS, TCP/IP, and registry activity. Their GUIDs, keywords, and metadata should be recorded to understand what telemetry each provider can expose.

The primary focus is the Microsoft-Windows-Kernel-Process provider.

A dedicated ETW trace session must be configured to collect process-related telemetry. Before and during the collection window, a controlled Notepad process activity test will be performed to generate known endpoint activity.

The resulting ETL trace must be preserved and examined using suitable trace-analysis methods.

### Investigation Tasks

- Establish the workstation and timezone baseline.
- Enumerate available ETW providers.
- Examine selected provider metadata and keywords.
- Record existing ETW trace sessions without modifying unrelated sessions.
- Create a dedicated Kernel-Process trace session.
- Generate and document controlled Notepad activity.
- Preserve the resulting ETL trace.
- Convert the trace into an inspectable format.
- Examine provider and event information.
- Verify the collected artifacts and calculate SHA-256 hashes.

### Expected Evidence

The investigation should produce:

- Host baseline information.
- ETW provider inventory.
- Provider GUID and keyword records.
- Existing trace-session inventory.
- A dedicated Kernel-Process ETL trace.
- Controlled process activity logs.
- Process observation output.
- Converted XML trace and supporting reports.
- Artifact verification results.
- SHA-256 integrity records.

### Investigation Goal

The goal is to determine how ETW can be used to collect and inspect process-related Windows telemetry.

The investigator must distinguish confirmed collection results from assumptions and avoid treating every XML search match as proof of a process event.

The final outcome should demonstrate a repeatable ETW collection and analysis workflow that can be adapted for future Windows DFIR investigations.

## Investigation Scope

The investigation covered the following areas:

1. Windows host and timezone baseline collection.
2. Verification of the Windows Performance Logging utility.
3. Enumeration of installed ETW providers.
4. Collection of provider GUIDs, keywords, and metadata.
5. Examination of selected security-relevant ETW providers.
6. Identification of existing ETW trace sessions.
7. Creation of a dedicated Kernel-Process trace session.
8. Simulation of controlled Notepad process activity.
9. Collection and conversion of ETW trace data.
10. XML-based event inspection and trace reporting.
11. Artifact verification and SHA-256 hashing.

## Directory Structure

```text
C:\DFIR-Lab150
|
+---baseline
|
+---provider-inventory
|
+---sessions
|
+---traces
|
+---analysis
|
+---evidence
|
+---logs
```

### Directory Purpose

| Directory | Purpose |
|---|---|
| baseline | Host, timezone, PowerShell, and utility information |
| provider-inventory | ETW provider lists, GUIDs, keywords, and metadata |
| sessions | Existing ETW session information |
| traces | Original ETL trace files |
| analysis | Converted XML, summaries, reports, and search output |
| evidence | Preserved investigation evidence |
| logs | Activity records and execution notes |

## Key ETW Providers Examined

| Provider | GUID | Investigation Relevance |
|---|---|---|
| Microsoft-Windows-Kernel-Process | 22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716 | Process and thread telemetry |
| Microsoft-Windows-PowerShell | A0C1853B-5C40-4B15-8766-3CF1C58F985A | PowerShell execution telemetry |
| Microsoft-Windows-TCPIP | 2F07E2EE-15DB-40F1-90EF-9D7BA282188A | Network stack activity |
| Microsoft-Windows-DNS-Client | 1C95126E-7EEA-49A9-A3FE-A378B03DDB4D | DNS client activity |
| Microsoft-Windows-Kernel-Registry | 70EB4F03-C1DE-4F73-A051-33D13D5413BD | Registry operations |

## Trace Collection

A dedicated ETW trace session was created using the Kernel-Process provider.

Session name:

```text
Lab150-KernelProcess
```

Trace output:

```text
C:\DFIR-Lab150\traces\kernel-process-trace.etl
```

The session was started using:

```powershell
logman.exe start Lab150-KernelProcess -ets -p Microsoft-Windows-Kernel-Process -o C:\DFIR-Lab150\traces\kernel-process-trace.etl
```

The trace was subsequently stopped, and the generated ETL file was retained for analysis.

## Controlled Activity

Notepad was launched as a controlled process-generation activity.

The activity was recorded between:

```text
Start: 2026-11-30 10:20:22 +05:30
End:   2026-11-30 10:20:27 +05:30
```

The process observation recorded:

| PID | Process | Start Time |
|---|---|---|
| 4140 | Notepad | 30-11-2026 08:00:58 |
| 27092 | notepad | 30-11-2026 10:20:22 |

PID 27092 has a start time matching the controlled activity window. PID 4140 predates the test and is not attributed to the simulated activity.

## Key Findings

- The Windows host exposed a substantial inventory of ETW providers.
- The Kernel-Process provider was available and its GUID and keywords were enumerated.
- Provider metadata identified the Kernel-Process Analytic channel.
- The dedicated Lab150-KernelProcess trace session was confirmed running.
- The ETL trace file was successfully generated.
- Controlled Notepad activity was recorded in a separate activity log.
- The ETL file was converted into XML and a trace report was generated.
- The XML trace contained Kernel-Process provider entries.
- The ETW trace header reported zero lost events and zero lost buffers.
- SHA-256 hashes were generated for collected artifacts.

## Important Analytical Limitations

The presence of a provider event does not automatically establish malicious activity.

The controlled Notepad execution provides a known activity window, but an event should only be attributed to that execution after validating its timestamp, process identifier, provider, and event payload.

The XML search output was very large because the broad search terms also matched generic process metadata. A text match alone is not proof of a process creation event.

The trace header's zero event-loss counters indicate that the recorded trace reported no lost events or buffers. They do not establish that every possible system event was captured.

## Evidence Integrity

SHA-256 hashes were generated for the ETL trace and supporting investigation artifacts.

The hashes provide a means of checking whether the collected files have changed since hashing.

Primary trace:

```text
C:\DFIR-Lab150\traces\kernel-process-trace.etl
```

