# Troubleshooting Notes — Windows ETW Provider Investigation

## 1. Lab Directory and Output Paths

### Issue

Some commands failed because expected output files did not exist.

For example:

```text
Cannot find path 'C:\DFIR-Lab150\logs\process-activity.txt'
because it does not exist.
```

### Cause

The process-activity command had previously been interrupted with Ctrl+C before completing. The expected directories and files had not been created successfully during that attempt.

### Resolution

The required directories were created again:

```powershell
$BasePath = "C:\DFIR-Lab150"

New-Item -Path "$BasePath\logs" -ItemType Directory -Force | Out-Null
New-Item -Path "$BasePath\analysis" -ItemType Directory -Force | Out-Null
```

The activity simulation was then executed again and the expected files were verified.

## 2. Unterminated String in Select-String Command

### Issue

The initial XML search command was interrupted while the output path string was incomplete.

The incomplete command was:

```powershell
Out-File "$BasePath\analysis\process-event-search.txt
```

### Cause

The closing quotation mark was missing.

### Resolution

The corrected command was:

```powershell
$BasePath = "C:\DFIR-Lab150"

$TraceXML = "$BasePath\analysis\kernel-process-trace.xml"

Select-String -Path $TraceXML `
    -Pattern "notepad|Process|Kernel-Process" `
    -CaseSensitive:$false |
    Out-File "$BasePath\analysis\process-event-search.txt"
```

The output file was subsequently generated.

## 3. Empty Pipe Element ParserError

### Issue

The artifact verification command produced:

```text
ParserError:
An empty pipe element is not allowed.
```

### Cause

The pipeline was attached to a closing brace after the intended expression had not been assigned as a complete variable.

### Resolution

The corrected approach assigns the loop output to a variable before formatting it:

```powershell
$BasePath = "C:\DFIR-Lab150"

$Artifacts = @(
    "$BasePath\traces\kernel-process-trace.etl",
    "$BasePath\analysis\trace-summary.txt",
    "$BasePath\analysis\trace-report.xml",
    "$BasePath\analysis\kernel-process-trace.xml",
    "$BasePath\analysis\process-event-search.txt",
    "$BasePath\analysis\notepad-process-observation.txt",
    "$BasePath\logs\process-activity.txt"
)

$ArtifactCheck = foreach ($Artifact in $Artifacts) {

    $Exists = Test-Path $Artifact

    $Size = if ($Exists) {
        (Get-Item $Artifact).Length
    }
    else {
        $null
    }

    [PSCustomObject]@{
        Artifact = $Artifact
        Exists   = $Exists
        Size     = $Size
    }
}

$ArtifactCheck | Format-Table -AutoSize
```

This produced a structured artifact verification table.

## 4. Interrupted Process Activity Simulation

### Issue

The initial process activity collection was interrupted.

The expected activity log and Notepad observation file were unavailable afterward.

### Cause

The command sequence had been cancelled before completing.

### Resolution

The activity simulation was executed again:

```powershell
$BasePath = "C:\DFIR-Lab150"

$ActivityLog = "$BasePath\logs\process-activity.txt"

"Activity start: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss K)" |
    Out-File $ActivityLog

Start-Process notepad.exe

Start-Sleep -Seconds 5

Get-Process notepad -ErrorAction SilentlyContinue |
    Select-Object Id, ProcessName, StartTime |
    Format-Table -AutoSize |
    Out-File "$BasePath\analysis\notepad-process-observation.txt"

Get-Process notepad -ErrorAction SilentlyContinue |
    Stop-Process -Force

"Activity end: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss K)" |
    Out-File $ActivityLog -Append

Write-Host "Process activity collection completed." -ForegroundColor Green
```

The resulting activity log recorded a five-second test window.

### Important Observation

The process observation contained two Notepad entries:

- PID 27092 started at 10:20:22 and matched the controlled activity window.
- PID 4140 started at 08:00:58 and predated the controlled activity.

The earlier process must not be attributed to the test.

## 5. Large XML Search Output

### Issue

The generated search output reached approximately 197 MB.

### Cause

The search pattern included broad terms:

```text
notepad
Process
Kernel-Process
```

The word `Process` occurred in many XML metadata fields, including generic execution information.

### Resolution and Recommendation

The broad search output was retained as a preliminary search artifact.

For future analysis, use a narrower search and inspect complete event records rather than treating every text match as a relevant event.

Example:

```powershell
Select-String -Path "$BasePath\analysis\kernel-process-trace.xml" `
    -Pattern "Microsoft-Windows-Kernel-Process" `
    -CaseSensitive:$false |
    Select-Object -First 50
```

This is a provider-name search, not a complete process-event extraction method.

For reliable analysis, parse the XML event structure and validate event IDs and payload fields.

## 6. Existing ETW Sessions

### Observation

The host already had multiple active ETW sessions before the lab trace was started.

Examples included sessions associated with:

- Windows diagnostics.
- Wi-Fi and networking.
- Sysmon.
- Microsoft Defender.
- McAfee.
- PowerShell tracing.

### Handling

The existing sessions were recorded as baseline information.

They were not stopped or modified because they were outside the scope of this investigation.

The dedicated Lab150-KernelProcess session was checked separately.

## 7. Trace File Verification

### Verification

The ETL trace was checked using:

```powershell
Test-Path "$BasePath\traces\kernel-process-trace.etl"
```

The result was:

```text
True
```

File metadata was collected using:

```powershell
Get-Item "$BasePath\traces\kernel-process-trace.etl" |
    Select-Object FullName, Length, CreationTime, LastWriteTime |
    Format-List
```

The trace file was approximately 27.7 MB.

## 8. Trace Loss Counters

### Observation

The inspected ETW header contained:

```text
EventsLost: 0
BuffersLost: 0
```

### Interpretation

The header reported no lost events or buffers for the recorded trace.

This does not prove that all relevant system activity was captured or that every event provider was enabled.

## 9. Artifact Verification

The final verification confirmed the existence of the principal artifacts:

- ETL trace.
- Trace summary.
- Trace report XML.
- Converted Kernel-Process XML.
- XML search output.
- Notepad process observation.
- Process activity log.

The SHA-256 hashing operation also produced hashes for the trace and supporting artifacts.

## 10. Lessons Learned

1. Verify directory existence before writing output files.
2. Avoid interrupting multi-step evidence collection unless necessary.
3. Use complete quotation marks and carefully check multiline commands.
4. Assign loop output to a variable before formatting it.
5. Avoid broad text searches against large XML trace files.
6. Distinguish pre-existing processes from controlled test activity.
7. Validate provider, event ID, timestamp, and payload before attributing an ETW event.
8. Preserve original ETL evidence separately from converted analysis files.
9. Record trace loss counters but do not overstate their meaning.
10. Hash evidence artifacts after collection and retain the resulting hash records.
