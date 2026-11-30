# Performance Troubleshooting

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

WINDOWS 11 •

# Performance Monitoring & Troubleshooting

Understand the tools. Stress the system. Investigate the evidence. Recover.

## Learning outcomes

By the end of this lesson, you should be able to:

1. Describe the purpose of Task Manager, Resource Monitor, Event Viewer, Reliability Monitor, and Services.
2. Identify CPU and memory bottlenecks in a Windows 11 VM.
3. Run and stop controlled PowerShell stress workloads.
4. Investigate system symptoms using live measurements and historical logs.
5. Recover the VM and document your findings as an IT support technician.

**Environment:** Work only inside your assigned Windows 11 Jump Box in Proxmox (2 vCPUs, ballooned memory configured between 4 and 8 GB). Save any work before beginning. Confirm your instructor has approved the exercise.

## 1. Think like a troubleshooter

**Observe → Measure → Isolate → Verify → Recover.** Don't assume the first red error message is the cause of a problem. Record the symptoms and their timing, collect evidence, and compare the system before and after your intervention.

| Tool | Question it answers | Open it |
| --- | --- | --- |
| **Task Manager** | What is using resources right now? | `Ctrl + Shift + Esc` |
| **Resource Monitor** | Which process is using which resource? | `resmon` |
| **Event Viewer** | What events did Windows record, and when? | `eventvwr.msc` |
| **Reliability Monitor** | Is there a pattern of failures over time? | `perfmon /rel` |
| **Services** | Is a background service running correctly? | `services.msc` |

## 2. Windows administration tools

### Task Manager

The **Processes** tab shows applications and background processes with CPU, memory, disk, and network usage. Click a column heading to sort. The **Performance** tab shows overall resource graphs. **Details** includes process IDs (PIDs), which help you match a process across tools. **Startup apps** shows programs configured to launch when a user signs in.

**Example:** A computer feels slow. Sort Processes by CPU to see which application is busiest. Sustained high CPU can cause delays, but 100% utilization is not automatically a Windows crash.

### Resource Monitor

Resource Monitor provides deeper per-process information. Its **CPU** view shows activity, services, and associated handles; **Memory** shows working sets, commit, hard faults, and the physical-memory breakdown; **Disk** shows file reads/writes and response time; **Network** shows process traffic and connections.

**Memory vocabulary:** *Working set* is memory resident in physical RAM for a process. *Committed memory* is memory Windows has promised backing for in RAM or the page file. A *hard fault* means a requested memory page was not resident in RAM; it is not automatically a hardware fault.

### Event Viewer

Expand **Windows Logs**. The **Application** log contains application events; the **System** log contains operating-system, driver, and service events. Inspect the event **timestamp, level, source, ID, and message**. Use **Filter Current Log** to narrow results.

**Example:** After a forced VM shutdown, **Kernel-Power Event ID 41** may indicate that Windows restarted without shutting down cleanly. It does **not** establish the original cause.

### Reliability Monitor

This tool displays a timeline of significant application failures, Windows failures, updates, and warnings. Its stability index ranges from 1 to 10. Select a day to examine details, then use Event Viewer for additional records. A new VM may have limited history.

### Windows Services

Services are background components that can run without an interactive user. Check each service's **name, description, status, startup type, and dependencies**. Common startup types include Automatic, Automatic (Delayed Start), Manual (sometimes trigger-started), and Disabled. A stopped service is not necessarily broken.

**Do not randomly disable services.** Inspect them first. For example, if printing fails, examine the Print Spooler status and relevant events before changing anything.

## 3. Prepare your Jump Box

1. Verify that you are connected to **your Windows 11 Jump Box**, not the Proxmox host.
2. Confirm a snapshot or rollback point is available.
3. Open **Task Manager** and **Resource Monitor**.
4. Record the idle CPU percentage, memory in use, and disk activity.
5. Open Windows PowerShell. Keep it open during the tests.

| Baseline measurement | Your observation |
| --- | --- |
| CPU utilization | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Memory in use / total | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |
| Disk activity | \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |

## 4. Exercise A — CPU saturation

Two virtual CPUs Start two background PowerShell jobs that continuously perform calculations. With two vCPUs, they may drive CPU usage close to 100%.

```
$jobs = 1..2 | ForEach-Object {
    Start-Job -ScriptBlock {
        while ($true) {
            [Math]::Sqrt(123456789) | Out-Null
        }
    }
}
```

### Investigate

1. Open Task Manager → **Processes**. Sort by CPU.
2. Open Task Manager → **Performance → CPU**. Record the sustained CPU percentage.
3. Open Resource Monitor → **CPU**. Identify the PowerShell worker processes and their PIDs.
4. Try switching between applications. Is the VM slower? Has Windows actually crashed?

### Stop the workload

```
$jobs | Stop-Job
$jobs | Remove-Job
Get-Job
```

**Why both commands?** `Stop-Job` stops the background work. `Remove-Job` removes the job records. You can also inspect `Get-Job` and stop a particular job using its ID, such as `Stop-Job -Id 5` (only if that ID belongs to your test).

**Record:** baseline CPU, peak CPU, responsible process/PID, and CPU after cleanup.

## 5. Exercise B — Memory pressure

Windows PowerShell cannot create a single 2 GB byte array with `[byte[]]::new(2GB)` because the requested element count exceeds the supported signed 32-bit length. Instead, create **four separate 512 MB arrays** for approximately **2 GB** total.

**Before:** In Task Manager → Performance → Memory, record the current memory usage. For example, the instructor's test went from **3.9/8.0 GB (49%)** to **5.8/8.0 GB (72%)**. Your numbers may differ.

```
$memory = @()

1..4 | ForEach-Object {
    $block = [byte[]]::new(512MB)

    for ($i = 0; $i -lt $block.Length; $i += 4096) {
        $block[$i] = 1
    }

    $memory += ,$block
}
```

The loop writes to each memory page so that Windows actually commits the allocated pages. **Keep the PowerShell session open** while observing memory usage.

### Investigate

1. Check Task Manager → **Performance → Memory**. Compare before and after.
2. Find the `powershell.exe` process in Task Manager → Details or Processes.
3. Open Resource Monitor → **Memory**. Observe process memory, available memory, and hard faults/sec.
4. Explain why a high memory percentage alone does not necessarily mean Windows is malfunctioning.

### Release memory

```
$memory = $null
$block = $null
[GC]::Collect()
[GC]::WaitForPendingFinalizers()
```

The `$block` variable also holds a reference to the final array; clear it as shown. Memory usage should decrease, although exact timing and values vary.

### Optional challenge — allocate 3 GB

First release the 2 GB allocation. Then rerun the full script, changing only the loop range from `1..4` to `1..6`. Six 512 MB blocks total approximately 3 GB. Observe whether the VM starts paging or becomes sluggish. **Do not repeatedly rerun the allocation without cleanup.**

**If PowerShell becomes unresponsive:** try `Ctrl + C` while the command is running. If necessary, end the PowerShell process from Task Manager. Ending the process releases its allocations. Severe memory pressure may make Windows slow or cause allocation failures, but it does not guarantee a blue screen.

## 6. Recovery and post-incident investigation

1. Stop CPU jobs and release allocated memory while the VM is responsive.
2. If necessary, use the Proxmox console to attempt an orderly guest shutdown.
3. If the disposable VM is completely unresponsive, the instructor may authorize a force-stop and restart.
4. After reboot, open Event Viewer → **Windows Logs → System**. Look near the restart time.
5. Check Reliability Monitor (`perfmon /rel`) for unexpected shutdowns or application failures.
6. Distinguish **evidence of an unexpected shutdown** from evidence of its original cause.

**Optional read-only PowerShell commands:**

```
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Service | Select-Object -First 20
Get-WinEvent -LogName System -MaxEvents 10
Get-ComputerInfo | Select-Object CsName, OsName
```

Note: the `CPU` value reported by `Get-Process` is accumulated processor time, not live CPU utilization percentage.

## 7. Help-desk troubleshooting challenge

**Ticket:** “My Windows 11 computer is so slow that applications keep freezing. Can you fix it?”

Use at least **two diagnostic tools** to identify the bottleneck and responsible process. Demonstrate that the VM returns toward normal operation after recovery.

### Submit a short troubleshooting report

1. **Symptoms:** What was slow or unresponsive?
2. **Baseline:** What were CPU, memory, and disk measurements before the test?
3. **Evidence:** Which process names, PIDs, utilization figures, or events did you observe?
4. **Diagnosis:** What caused the resource pressure, and how do you know?
5. **Recovery:** What did you do? What changed afterward?

**No screenshots required.** Use clear written observations and measured values.

### Discussion questions

1. Why might one busy worker use roughly half of a two-vCPU VM's total CPU capacity?
2. Did high CPU usage crash Windows?
3. What changed when you allocated 2 GB of memory?
4. How does Resource Monitor add detail beyond Task Manager?
5. What does Kernel-Power Event ID 41 tell you—and what does it not tell you?

## 8. Key takeaways and next class

**Task Manager** provides the quick overview; **Resource Monitor** adds process-level detail; **Event Viewer** records events; **Reliability Monitor** helps spot historical patterns; and **Services** shows background components.

Always follow the troubleshooting sequence: **Observe → Measure → Isolate → Verify → Recover.**

## References and further reading

* [Microsoft Support — Task Manager](https://support.microsoft.com/windows/open-task-manager)
* [Microsoft Learn — Performance Monitor command](https://learn.microsoft.com/windows-server/administration/windows-commands/perfmon)
* [Microsoft Learn — Windows event logging](https://learn.microsoft.com/windows/win32/eventlog/event-logging)
* [Microsoft Learn — Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent)
* [Microsoft Learn — Get-Process](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-process)
* [Microsoft Learn — Get-Service](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-service)
* [Microsoft Learn — Kernel-Power Event ID 41](https://learn.microsoft.com/troubleshoot/windows-client/performance/event-id-41-restart)

Links reflect the course presentation's reference list. AI-generated; instructor reviewed.

