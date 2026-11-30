# Timeline — Windows ETW Provider Investigation

## Investigation Date

30 November 2026

## Chronological Execution Timeline

| Time | Activity | Result |
|---|---|---|
| 08:04 | Created Lab150 directory structure | Required directories created |
| 08:05 | Collected host and timezone information | Baseline information recorded |
| 08:05 | Verified logman.exe | Utility available |
| 08:05 | Saved logman help output | Help artifact created |
| 08:09 | Collected broad ETW provider inventory | Provider inventory generated |
| 08:45 | Examined security-relevant provider candidates | Candidate list generated |
| 08:46 | Collected Kernel-Process provider details | Provider metadata recorded |
| 10:14 | Queried selected ETW providers | Provider details saved |
| 10:16:15 | Started Lab150-KernelProcess session | Dedicated trace session created |
| 10:16:16 | Wazuh recorded logman execution telemetry | Process execution event observed |
| 10:20:22 | Started controlled Notepad activity | Activity start recorded |
| 10:20:22 | Notepad process observation | PID 27092 observed |
| 10:20:27 | Ended controlled activity | Activity end recorded |
| 10:21:34 | ETL trace last-write time | Trace file updated |
| 10:25:51 | Generated trace summary and report | Analysis artifacts created |
| 10:26:41 | Converted trace XML last-write time | XML artifact generated |
| 10:29:41 | Generated broad XML search output | Search artifact created |
| After collection | Verified artifact existence and file sizes | Principal artifacts confirmed |
| After collection | Generated SHA-256 hashes | Integrity records created |

## Controlled Activity Window

```text
Start: 2026-11-30 10:20:22 +05:30
End:   2026-11-30 10:20:27 +05:30
```

The process observation recorded:

| PID | Process | Start Time | Assessment |
|---|---|---|---|
| 27092 | notepad | 10:20:22 | Matches controlled activity |
| 4140 | Notepad | 08:00:58 | Predates controlled activity |

PID 27092 is consistent with the controlled activity window. The earlier PID 4140 is not attributed to the test.

## Trace Collection Window

| Attribute | Value |
|---|---|
| Session | Lab150-KernelProcess |
| ETL File | kernel-process-trace.etl |
| File Creation | 10:16:15 |
| Last Write | 10:21:34 |
| File Size | 27,746,304 bytes |

The trace file timestamps indicate that the ETL artifact was created before the controlled Notepad activity and continued to be written afterward.

## Analysis Artifacts

| Artifact | Recorded Time |
|---|---|
| trace-summary.txt | 10:25:51 |
| trace-report.xml | 10:25:51 |
| kernel-process-trace.xml | 10:26:41 |
| process-event-search.txt | 10:29:41 |

## Timeline Interpretation

The dedicated Kernel-Process trace session was started before the controlled Notepad activity. This provided an opportunity to collect process-related telemetry during the test window.

The trace was subsequently converted into XML and supporting report files.

The activity log and process observation provide independent context for interpreting the trace. Event-level attribution still requires validation of timestamps, process identifiers, provider information, and event payloads.

## Final Status

The provider inventory, trace collection, controlled activity, XML conversion, artifact verification, and SHA-256 hashing stages were completed.

The lab generated a primary ETL trace and supporting analysis artifacts suitable for further investigation.
