# Windows ETW Provider Investigation

## Overview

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

## Conclusion

This investigation demonstrated how ETW providers can be enumerated and used to collect detailed Windows telemetry.

The Kernel-Process provider was selected to examine process-related activity. A dedicated trace session was created, controlled Notepad activity was performed, and the resulting ETL data was converted into XML for inspection.

The lab establishes a practical foundation for using ETW during endpoint investigations, particularly when additional process-level telemetry is required beyond conventional event-log analysis.

## Disclaimer

This is a controlled, locally executed forensic lab. The generated activity was intended for telemetry validation and does not represent evidence of an actual security incident.
