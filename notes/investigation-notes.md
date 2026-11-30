# Investigation Notes — Windows ETW Provider Investigation

## 1. Investigation Summary

The purpose of this investigation was to examine Windows Event Tracing for Windows (ETW), identify relevant ETW providers, and collect process-related telemetry using the Microsoft-Windows-Kernel-Process provider.

A dedicated trace session was created, controlled Notepad activity was generated, and the resulting ETL file was examined through converted XML and trace-report artifacts.

The investigation was performed on 30 November 2026.

## 2. Host Baseline

| Attribute | Observed Value |
|---|---|
| Hostname | DESKTOP-9MMM37V |
| Windows Product Name | Windows 10 Pro (as reported by the collected output) |
| OS Build | 26200 |
| Architecture | 64-bit |
| Firmware Type | UEFI |
| PowerShell | 7.7.0 |
| Timezone | India Standard Time |
| UTC Offset | +05:30 |

The collected operating-system product name and build information are retained as reported by the host. No independent operating-system version verification was performed.

## 3. ETW Utility Verification

The following utility was verified:

```powershell
Get-Command logman.exe
```

Observed executable:

```text
C:\Windows\System32\logman.exe
```

The utility was used to enumerate providers and manage the dedicated ETW trace session.

Its command-line help output was preserved:

```text
C:\DFIR-Lab150\baseline\logman-help.txt
```

## 4. Provider Inventory

A broad ETW provider inventory was collected.

Selected providers were examined in greater detail:

| Provider | GUID |
|---|---|
| Microsoft-Windows-Kernel-Process | 22FB2CD6-0E7B-422B-A0C7-2FAD1FD0E716 |
| Microsoft-Windows-PowerShell | A0C1853B-5C40-4B15-8766-3CF1C58F985A |
| Microsoft-Windows-TCPIP | 2F07E2EE-15DB-40F1-90EF-9D7BA282188A |
| Microsoft-Windows-DNS-Client | 1C95126E-7EEA-49A9-A3FE-A378B03DDB4D |
| Microsoft-Windows-Kernel-Registry | 70EB4F03-C1DE-4F73-A051-33D13D5413BD |

These providers were selected because they represent useful telemetry areas for endpoint investigations.

### Kernel-Process

The Kernel-Process provider exposes process and thread-related telemetry.

The provider inventory identified keywords including:

- WINEVENT_KEYWORD_PROCESS
- WINEVENT_KEYWORD_THREAD
- WINEVENT_KEYWORD_IMAGE
- WINEVENT_KEYWORD_JOB
- WINEVENT_KEYWORD_PROCESS_FREEZE

The provider metadata also identified the Analytic channel.

### PowerShell

The PowerShell provider exposes telemetry associated with PowerShell execution, runspaces, pipelines, remoting, and related diagnostic activity.

### TCPIP

The TCPIP provider exposes network-stack telemetry, including endpoint, listener, connection, and interface-related keywords.

### DNS Client

The DNS Client provider exposes DNS-related telemetry, including query-path, receive-path, configuration, and registration-related keywords.

### Kernel Registry

The Kernel-Registry provider exposes registry operations such as key creation, key deletion, value enumeration, and value modification.

## 5. Existing ETW Sessions

The existing ETW session inventory was collected before creating the dedicated trace session.

The inventory included sessions associated with Windows diagnostics, networking, security products, Sysmon, and other system components.

The dedicated session was subsequently identified as:

```text
Lab150-KernelProcess
```

The existence of other active sessions was recorded as baseline information. They were not stopped or modified as part of this investigation.

## 6. Trace Session Creation

The Kernel-Process trace session was started using:

```powershell
logman.exe start Lab150-KernelProcess -ets -p Microsoft-Windows-Kernel-Process -o C:\DFIR-Lab150\traces\kernel-process-trace.etl
```

The session was confirmed in the active trace-session listing.

The ETL file was also confirmed to exist.

### Trace File Metadata

| Attribute | Observed Value |
|---|---|
| File | kernel-process-trace.etl |
| Size | 27,746,304 bytes |
| Creation Time | 30-11-2026 10:16:15 |
| Last Write Time | 30-11-2026 10:21:34 |

The file was retained as the primary trace evidence.

## 7. Controlled Process Activity

Notepad was launched to generate known process activity during the trace window.

The activity log recorded:

```text
Activity start: 2026-11-30 10:20:22 +05:30
Activity end:   2026-11-30 10:20:27 +05:30
```

The process observation recorded:

```text
Id    ProcessName    StartTime
4140  Notepad        30-11-2026 08:00:58
27092 notepad        30-11-2026 10:20:22
```

### Interpretation

PID 27092 has a start time matching the controlled activity window.

PID 4140 has an earlier start time and should be treated as a pre-existing Notepad process, not as part of the controlled test.

The process observation is supporting evidence of the activity performed. It does not independently prove that a particular event in the ETL trace belongs to either process.

## 8. ETL Conversion and XML Analysis

The ETL trace was converted into XML and supporting report artifacts.

Generated files included:

```text
analysis\kernel-process-trace.xml
analysis\trace-report.xml
analysis\trace-summary.txt
analysis\report.xsl
```

The converted XML file was approximately 333 MB.

The XML included entries associated with:

```text
Microsoft-Windows-Kernel-Process
```

The trace header also contained a Windows Kernel Trace provider entry.

### Trace Header Observations

The inspected header reported:

| Field | Observed Value |
|---|---|
| Session Name | Lab150-KernelProcess |
| Log File | C:\DFIR-Lab150\traces\kernel-process-trace.etl |
| Buffer Size | 8192 |
| Number of Processors | 8 |
| Events Lost | 0 |
| Buffers Lost | 0 |

The zero loss counters indicate that the trace header reported no lost events or buffers.

This should not be interpreted as proof of complete system-wide event coverage.

## 9. XML Search Results

A broad search was performed against the converted XML:

```powershell
Select-String -Path $TraceXML `
    -Pattern "notepad|Process|Kernel-Process" `
    -CaseSensitive:$false |
    Out-File "$BasePath\analysis\process-event-search.txt"
```

The resulting search file was approximately 197 MB.

The search returned numerous matches because terms such as `Process` also occur in generic XML execution metadata and provider information.

### Analytical Limitation

The presence of the word `Process` in an XML line does not establish that the line represents a process creation or termination event.

A stronger analysis should examine individual event records and validate:

- Provider name and GUID.
- Event ID.
- Event timestamp.
- Event opcode and task.
- Process identifier fields in the event payload.
- Image name or executable path, where available.
- Correlation with the controlled activity window.

The broad search output should therefore be treated as a preliminary search artifact, not as a definitive process-event report.

## 10. Trace Integrity

SHA-256 hashes were generated for the ETL trace and supporting files.

The recorded hash for the primary ETL trace was:

```text
F152616977B6AE3AED4B5025912AAA4FA3CFB73345FAB0D83F4818E8878CBCAC
```

The recorded hash for the converted XML was:

```text
CA45EE51D15FD78A879D55CC7F1676993D42D115DDFDC7BE2AC7BD053006D323
```

The hashes can be used to verify whether these files have changed since the recorded hashing operation.

## 11. Findings

### Confirmed

1. The host exposed the Microsoft-Windows-Kernel-Process ETW provider.
2. Provider GUID and keyword information was collected.
3. A dedicated Lab150-KernelProcess trace session was created.
4. The session was confirmed running during collection.
5. The ETL trace file was successfully generated.
6. Controlled Notepad activity was recorded in a separate activity log.
7. The trace was converted into XML and supporting report files.
8. The XML contained Kernel-Process provider entries.
9. The inspected trace header reported zero lost events and zero lost buffers.
10. SHA-256 hashes were generated for the primary trace and supporting artifacts.

### Observations Requiring Further Validation

1. The broad XML search generated many matches that may not represent actual process events.
2. The relationship between individual ETW event records and PID 27092 requires event-level validation.
3. The process observation contains a second Notepad process that predates the controlled activity.
4. The trace header alone does not establish that every expected event was captured.

## 12. Conclusion

The investigation successfully demonstrated ETW provider discovery, provider metadata collection, Kernel-Process trace-session creation, controlled activity generation, trace conversion, and evidence hashing.

The resulting artifacts provide a foundation for deeper event-level analysis of process creation, termination, and related endpoint activity.
