# Windows11 Performance Troubleshooting Final

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

PERFORMANCE
MONITORING &
TROUBLESHOOTING

Understand the tools. Stress the system. Investigate the evidence. Recover.

## Slide 2

WINDOWS 11 •

Today: learn it, break it, diagnose it

AI-generated; instructor reviewed

02

01  Understand

Task Manager, Resource Monitor, Event Viewer, Reliability Monitor, Services

~40–45 minutes

02  Experiment

CPU load, memory pressure, process investigation, recovery

~90–120 minutes

03  Investigate

Help-desk scenario, evidence, diagnosis, explanation

~20–30 minutes

All activities take place inside your Windows 11 Jump Box VM.

## Slide 3

WINDOWS 11 •

Learning outcomes

AI-generated; instructor reviewed

03

1

Identify the purpose of five Windows administrative tools

2

Recognize CPU, memory, disk, and service-related symptoms

3

Use live performance data to find a resource-intensive process

4

Correlate system symptoms with event and reliability history

5

Recover a poorly performing VM and document evidence

## Slide 4

WINDOWS 11 •

The troubleshooting mindset

AI-generated; instructor reviewed

04

01

OBSERVE

What is the user experiencing?

→

02

MEASURE

Which resource is under pressure?

→

03

ISOLATE

Which process or service is involved?

→

04

VERIFY

What evidence supports the diagnosis?

→

05

RECOVER

What changed after intervention?

A warning or error is a clue—not automatically the root cause.

## Slide 5

WINDOWS 11 •

Which tool answers which question?

AI-generated; instructor reviewed

05

Task Manager

What is consuming resources right now?

Resource Monitor

Which process and which resource?

Event Viewer

What did Windows record, and when?

Reliability Monitor

Is there a history or pattern of failures?

Services

Is a background service running correctly?

## Slide 6

WINDOWS 11  •    /  TASK MANAGER

Task Manager: the Processes view

AI-generated; instructor reviewed

WHAT TO NOTICE

48% total CPU utilization
46% memory utilization
4% disk activity
0% network activity

Task Manager itself is using 34.1% CPU in this snapshot.

Sort a column to identify the biggest consumer.

KEY IDEA  Overall usage is not the same as one process’s usage.

## Slide 7

WINDOWS 11  •    /  TASK MANAGER

Task Manager: where to investigate

AI-generated; instructor reviewed

Processes

See active applications, background processes, and per-process resource usage.

Performance

Watch CPU, memory, disk and network graphs; identify sustained pressure.

Details

Find process IDs (PIDs), useful when matching a process to other tools.

Startup apps

Investigate programs configured to start when a user signs in.

CLASSROOM EXAMPLE  An application freezes: identify its process, inspect usage, and end it only if appropriate.

## Slide 8

WINDOWS 11  •    /  RESOURCE MONITOR

Resource Monitor: detailed CPU evidence

AI-generated; instructor reviewed

WHAT TO NOTICE

CPU usage is approximately 30%.

The CPU 0 and CPU 1 graphs represent the two logical processors.

The process list includes PID, status, threads, and CPU activity.

Check a process to filter associated information.

KEY IDEA  Use resmon to move from a symptom to a specific process.

## Slide 9

WINDOWS 11  •    /  RESOURCE MONITOR

Resource Monitor: four investigative views

AI-generated; instructor reviewed

CPU

Process activity, associated services, threads and handles.

Memory

Working set, commit, hard faults/sec and physical memory breakdown.

Disk

Which process reads or writes files; throughput and response time.

Network

Per-process traffic, TCP connections and listening ports.

CLASSROOM EXAMPLE  High RAM usage: inspect the Memory tab and distinguish allocated memory from paging activity.

## Slide 10

WINDOWS 11  •    /  EVENT VIEWER

Event Viewer: Windows keeps a record

AI-generated; instructor reviewed

WHERE TO CLICK

Expand Windows Logs in the left pane.

Application: software events and failures.

System: drivers, services and OS events.

Select a log, then Filter Current Log in the Actions pane.

Read the event timestamp, source, ID and message.

KEY IDEA  An event is evidence, not automatically the root cause.

## Slide 11

WINDOWS 11  •    /  EVENT VIEWER

Event Viewer: interpret an event

AI-generated; instructor reviewed

Level

Information, Warning, Error or Critical describes severity, not always impact.

Source + Event ID

Together identify the component and event type; ID alone may be ambiguous.

Timestamp

Compare event time with when the user noticed symptoms.

Details

Read the General tab and investigate related events before concluding.

CLASSROOM EXAMPLE  After a forced VM shutdown, Kernel-Power 41 may show the unexpected restart, not its cause.

## Slide 12

WINDOWS 11  •    /  RELIABILITY MONITOR

Reliability Monitor: look for patterns

AI-generated; instructor reviewed

WHAT TO NOTICE

The stability index ranges from 1 to 10.

Red X markers indicate failures; yellow triangles indicate warnings.

Select a date to inspect events.

This example shows earlier failures and successful Windows updates on October 28.

Launch with: perfmon /rel

KEY IDEA  A trend can be more revealing than a single error.

## Slide 13

WINDOWS 11  •    /  RELIABILITY MONITOR

Reliability Monitor vs. Event Viewer

AI-generated; instructor reviewed

Reliability Monitor

A visual timeline of significant application and Windows failures.

Event Viewer

Detailed event records with sources, IDs, times and messages.

Use them together

Find the date of a recurring failure, then investigate its detailed logs.

Limitation

Not every event appears in Reliability Monitor; history may be incomplete.

CLASSROOM EXAMPLE  An app crashes every morning: find the pattern first, then investigate related events.

## Slide 14

WINDOWS 11  •    /  WINDOWS SERVICES

Services: programs running in the background

AI-generated; instructor reviewed

WHAT TO NOTICE

Each service has a name, description, status and startup type.

Running means currently active.

Stopped does not necessarily mean broken.

Automatic, Manual and Disabled control startup behavior.

Open Properties to inspect dependencies.

KEY IDEA  Do not disable unfamiliar services just because they are running.

## Slide 15

WINDOWS 11  •    /  WINDOWS SERVICES

Services: diagnose before changing settings

AI-generated; instructor reviewed

Automatic

Starts during system startup; delayed start postpones initialization.

Manual / Trigger Start

Can start when requested or when a specific trigger occurs.

Disabled

Prevents normal service startup until its configuration is changed.

Dependencies

A service may rely on other services; changes can have side effects.

CLASSROOM EXAMPLE  Printing fails: inspect Print Spooler status and related errors before restarting it.

## Slide 16

WINDOWS 11  •    /  TROUBLESHOOTING WORKFLOW

Choose the right tool for the problem

AI-generated; instructor reviewed

Computer is slow now

Start with Task Manager; use Resource Monitor for detail.

An app keeps crashing

Start with Reliability Monitor; investigate events in Event Viewer.

A feature stopped working

Check relevant Services and related System or Application events.

VM was forcibly restarted

Inspect System events and reliability history after reboot.

CLASSROOM EXAMPLE  Always record symptoms, time, evidence, action taken, and outcome.

## Slide 17

WINDOWS 11 •

Task Manager: the first stop

AI-generated; instructor reviewed

06

Key tabs

Processes — applications and background processes

Performance — CPU, memory, disk, network graphs

Details — process IDs and deeper process information

Startup apps — programs launched at sign-in

What to look for

Sustained CPU near 100%

Memory use approaching available capacity

Unusual disk active time or throughput

Processes whose usage rises during symptoms

## Slide 18

WINDOWS 11 •

CPU: busy does not always mean broken

AI-generated; instructor reviewed

07

What CPU % means

A 2-vCPU VM can show roughly 50% total CPU if one logical processor is saturated.

Two busy workers can push the VM toward 100%.

Interpret the symptoms

High CPU may cause delays, stuttering and slow response.

A sustained 100% load is not itself a Windows crash.

Ask: Is the CPU busy because of useful work, or a runaway process?

## Slide 19

WINDOWS 11 •

Memory: used, available, committed

AI-generated; instructor reviewed

08

In use / available

Windows uses RAM for running programs and caching.

High usage alone does not prove a problem.

Commit

Committed memory is backed by RAM or the page file.

Allocation failures can occur when the commit limit is reached.

Hard faults

A hard fault means requested data was not resident in RAM.

High rates with slow disk access may signal paging pressure.

## Slide 20

WINDOWS 11 •

Resource Monitor: zoom in

AI-generated; instructor reviewed

09

Launch: resmon

CPU — process activity, services, associated handles

Memory — working set, commit, hard faults/sec

Disk — per-process file I/O and response time

Network — connections and traffic

Task Manager vs Resource Monitor

Task Manager gives the quick overview.

Resource Monitor lets you connect the symptom to a process, resource and sometimes a specific file or connection.

## Slide 21

WINDOWS 11 •

Disk activity: throughput vs latency

AI-generated; instructor reviewed

10

Throughput

How much data is read or written per second?

A high MB/s value can be normal during large transfers.

Response time and queueing

A system can feel slow when disk requests take too long.

Paging under RAM pressure may create extra disk traffic.

## Slide 22

WINDOWS 11 •

Event Viewer: Windows keeps receipts

AI-generated; instructor reviewed

11

Where to look

Windows Logs → Application
Application and software events

Windows Logs → System
Operating system, drivers and services

Filter Current Log by time, level or event ID

Read an event carefully

Timestamp — when did it happen?

Source — what component reported it?

Event ID — which event type?

Message — what does it actually say?

## Slide 23

WINDOWS 11 •

Event levels: severity is context

AI-generated; instructor reviewed

12

Information

Normal operation or recorded activity

Warning

Something unexpected; may need attention

Error

An operation failed or encountered a problem

Critical

Severe failure recorded by a component

Do not assume the newest red error explains the user’s complaint.

## Slide 24

WINDOWS 11 •

Reliability Monitor: spot patterns

AI-generated; instructor reviewed

13

Open: perfmon /rel

Shows a timeline of stability and recorded events.

Useful for identifying recurring application failures, Windows failures and updates.

Compare with Event Viewer

Reliability Monitor: broad history and patterns

Event Viewer: specific event records and detailed messages

Both may have limited history on a new VM.

## Slide 25

WINDOWS 11 •

Windows Services: background workers

AI-generated; instructor reviewed

14

Open: services.msc

Services can run without an interactive user.

State: Running or Stopped

Startup: Automatic, Manual, Disabled

Dependencies: other services required

A safe investigation

Inspect a service’s description, state and dependencies.

Do not randomly disable Windows services.

Stopping an essential service can disrupt the VM.

## Slide 26

WINDOWS 11 •

Our lab environment: isolated Jump Boxes

AI-generated; instructor reviewed

15

Guest VM

Windows 11

2 virtual CPUs

4 GB minimum / 8 GB maximum memory

Memory ballooning enabled

Proxmox host

Seven students maximum

Shared compute and storage

Keep stress workloads inside your assigned VM

Instructor confirms host headroom

## Slide 27

WINDOWS 11 •

Before the experiment

AI-generated; instructor reviewed

16

✓

Confirm you are on YOUR Jump Box, not the Proxmox host

✓

Create a Proxmox snapshot or confirm a clean rollback point

✓

Open Task Manager and Resource Monitor side by side

✓

Record idle CPU %, used RAM and disk activity

✓

Save work; these experiments may make the VM unresponsive

## Slide 28

HANDS-ON • POWERSHELL

CPU stress: load both virtual CPUs

AI-generated; instructor reviewed

17

$jobs = 1..2 | ForEach-Object {
  Start-Job -ScriptBlock {
    while ($true) { [Math]::Sqrt(123456789) | Out-Null }
  }
}

What this does

Starts two background PowerShell workers that continuously perform calculations.

What to observe

CPU percentage; which powershell.exe processes are busy; overall responsiveness.

## Slide 29

WINDOWS 11 •  / HANDS-ON

CPU Stress Test — 100% CPU

Two PowerShell jobs saturate the two virtual CPUs.

AI-generated; instructor reviewed

29

## Slide 30

HANDS-ON • POWERSHELL

CPU recovery: stop the workers

AI-generated; instructor reviewed

18

$jobs | Stop-Job
$jobs | Remove-Job

# Optional check
Get-Job

What this does

Stops and removes the jobs started in this PowerShell session.

What to observe

Does CPU usage drop? Does the desktop respond more quickly?

Tip: $jobs targets the jobs created earlier; Stop-Job -Id 5 targets one job. Remove-Job clears stopped job records.

## Slide 31

WINDOWS 11 •  / HANDS-ON

CPU Recovery — Stop the Jobs

Stopping the workloads returns CPU usage toward normal.

AI-generated; instructor reviewed

31

## Slide 32

WINDOWS 11 •

CPU experiment: questions to answer

AI-generated; instructor reviewed

19

Observe

What was CPU utilization before the test?

What was its highest sustained value?

Which process used the most CPU?

Explain

Why do two busy jobs matter in a 2-vCPU VM?

Did Windows actually crash?

How did you confirm recovery?

## Slide 33

HANDS-ON • POWERSHELL

Memory stress: allocate 2 GB

AI-generated; instructor reviewed

20

$memory = @()

1..4 | ForEach-Object {
    $block = [byte[]]::new(512MB)

    for ($i = 0; $i -lt $block.Length; $i += 4096) {
        $block[$i] = 1
    }

    $memory += ,$block
}

What this does

Creates four 512 MB byte arrays and writes to each memory page. Keep PowerShell open to retain the allocation.

What to observe

Available RAM, process working set, committed memory, hard faults/sec.

## Slide 34

Before increasing RAM, note the current memory use in Task Manager.

WINDOWS 11 •  / HANDS-ON

Memory Stress Test — Baseline

AI-generated; instructor reviewed

34

## Slide 35

WINDOWS 11 •  / HANDS-ON

Memory Stress Test — After Allocation

Memory increased from 49% to 72%.

AI-generated; instructor reviewed

35

## Slide 36

Cleanup commands:
$memory = $null; $block = $null; [GC]::Collect(); [GC]::WaitForPendingFinalizers()

WINDOWS 11 •  / HANDS-ON

Memory Stress Test — Release and Recover

AI-generated; instructor reviewed

36

## Slide 37

WINDOWS 11 •

When RAM runs out: what actually fails?

AI-generated; instructor reviewed

22

Stage 1

Windows reduces available RAM and may reclaim caches.

Stage 2

Paging and allocation delays can increase. Programs may become unresponsive.

Stage 3

Processes may report out-of-memory errors. A full OS crash is not guaranteed.

## Slide 38

WINDOWS 11 •

Recover safely—even if the VM freezes

AI-generated; instructor reviewed

23

1

Try stopping the PowerShell jobs or ending the offending process

2

If responsive, release memory: $memory = $null; [GC]::Collect()

3

If frozen, use Proxmox VM console; attempt orderly shutdown

4

If necessary, force-stop and restart the disposable VM

5

Restore the snapshot if the guest no longer works normally

## Slide 39

WINDOWS 11 •

After reboot: look for evidence

AI-generated; instructor reviewed

24

Event Viewer

Open Windows Logs → System

Look near the reboot time.

Kernel-Power Event ID 41 can indicate Windows restarted without a clean shutdown.

It does NOT identify the original root cause.

Reliability Monitor

Run perfmon /rel

Look for an unexpected shutdown or application failure.

Compare the timestamps with your observations and event records.

## Slide 40

WINDOWS 11 •

Optional: PowerShell read-only investigation

AI-generated; instructor reviewed

25

Get-Process | Sort-Object CPU -Descending | Select-Object -First 10

Get-Service | Select-Object -First 20

Get-WinEvent -LogName System -MaxEvents 10

Get-ComputerInfo | Select-Object CsName, OsName

CPU in Get-Process is accumulated processor time—not live CPU percentage.

## Slide 41

WINDOWS 11 •

Help-desk challenge: the slow workstation

AI-generated; instructor reviewed

26

“My Windows 11 computer is so slow that applications keep freezing. Can you fix it?”

Your mission

Identify the bottleneck and responsible process.

Use at least two diagnostic tools.

Your evidence

Record what you observed, when, and why it supports your diagnosis.

Demonstrate recovery.

## Slide 42

WINDOWS 11 •

Submit: a short troubleshooting report

AI-generated; instructor reviewed

27

01

Symptoms: what was slow or unresponsive?

02

Baseline: CPU, memory and disk before the test

03

Evidence: process names, utilization and relevant events

04

Diagnosis: what caused the resource pressure?

05

Recovery: what did you do, and did it work?

No screenshots required. Record clear observations and supporting details.

## Slide 43

WINDOWS 11 •

Debrief: what did you discover?

AI-generated; instructor reviewed

28

Did high CPU usage crash Windows?

What changed when memory pressure increased?

Which tool helped most—and why?

What can Event ID 41 tell us? What can it NOT tell us?

How can a technician avoid jumping to conclusions?

## Slide 44

WINDOWS 11 •

Key takeaways

AI-generated; instructor reviewed

29

Know your tools

Task Manager = quick live overview

Resource Monitor = process-level detail

Event Viewer = recorded events

Reliability Monitor = failure patterns

Services = background components

Think like an administrator

Observe → Measure → Isolate → Verify → Recover

A busy resource is not always a failure.

An event is evidence—not necessarily the cause.

Document before and after.

## Slide 45

WINDOWS 11 •

What happens next?

AI-generated; instructor reviewed

30

Windows installation and OOBE

Local accounts and groups

NTFS permissions

Static IP configuration

PowerShell verification

Review your labs and assignments.

Know what each command and tool accomplishes.

Focus on reasoning, not memorizing screenshots.

## Slide 46

MICROSOFT DOCUMENTATION

References and further reading

AI-generated; instructor reviewed

31

Task Manager

https://support.microsoft.com/windows/open-task-manager

Windows performance tools

https://learn.microsoft.com/windows-server/administration/windows-commands/perfmon

Windows Event Viewer

https://learn.microsoft.com/windows/win32/eventlog/event-logging

Get-WinEvent

https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent

Get-Process

https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-process

Get-Service

https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-service

Kernel-Power Event ID 41

https://learn.microsoft.com/troubleshoot/windows-client/performance/event-id-41-restart

Microsoft Learn / Microsoft Support. Accessed October 2026. Instructor should validate links and lab commands before class.
