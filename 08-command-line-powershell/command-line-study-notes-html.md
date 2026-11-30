# Command Line Study Notes

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Command-Line Administration

Student study notes · Windows 11
Friday Nov 6 + Tuesday Nov 10, 2026

Friday · CMD

[01Foundations](#day1-01)[02Files, navigation, and redirection](#day1-02)[03CMD network diagnostics](#day1-03)[04CMD inventory and Friday checkpoint](#day1-04)

Tuesday · PowerShell

[05PowerShell foundations](#day2-05)[06Pipelines and network troubleshooting](#day2-06)[07Scripts, execution policy, and AI](#day2-07)[08Windows Terminal and HarbourTech ticket](#day2-08)

Based on the 38-slide classroom workshop. Use the assigned Jump Box for all practice.

Student learning guide

# Windows 11 Command-Line Administration

Understand the tools, practise the commands, and capture evidence for a professional HarbourTech support ticket.

Class 1 · CMDClass 2 · PowerShell38-slide lesson companionUngraded practice

AllFridayTuesday

Print notes

## How to use these notes

Read the explanations, try each command in your assigned Windows 11 Jump Box, and check the practice boxes as you go. Keep the evidence in `%USERPROFILE%\-Lab`. The Friday and Tuesday activities are **practice, not graded assignments**.

**Safety:** Read-only diagnostics first. Do not alter network settings, firewall rules, execution policy, accounts, or services unless the instructor explicitly directs you.

01Slides 1–7

## Foundations

Learn why shells matter, how commands are written, and when administrative elevation is needed.

### Why use the command line?

Windows administrators use the graphical interface (GUI) and command-line tools together. Commands are particularly useful when a problem needs a precise diagnostic check, when the same check is repeated across many computers, or when the result needs to be documented.

**GUI**Inspect one computer interactively.

**Command**Run a focused check quickly.

**Script**Repeat verified steps consistently.

For this workshop you will work inside your assigned **Windows 11 Proxmox Jump Box**. Treat it as a test environment. Do not modify network adapters, firewall settings, services, or user permissions unless instructed.

### What is a shell?

A **shell** interprets commands and launches programs. **Command Prompt (CMD)** and **PowerShell** are shells. **Windows Terminal** provides the window, tabs, and interface in which shells run.

User types a command**→**Shell interprets it**→**Windows runs the task

Launch CMD by opening Start and typing `cmd`, or press `Win` + `R` and type `cmd`. CMD might appear inside Windows Terminal; that does not change which shell is running.

### Understand command syntax

Most commands have a **command/program name**, optional switches or parameters, and sometimes an argument or value.

```
ipconfig /all
```

`ipconfig` is the program; `/all` requests more detailed information. Traditional Windows commands commonly use `/switch`. PowerShell cmdlets commonly use named parameters such as `-Name Spooler`.

Use `help` for CMD help and `ipconfig /?` for help specific to a command.

### Administrator privileges and UAC

A **standard** CMD session runs with the current security token; an **elevated** session uses an administrator token. To elevate, search for CMD, choose **Run as administrator**, and respond to User Account Control (UAC).

**Least privilege**

Use elevation only when needed. Commands such as `dir`, `whoami`, `ipconfig`, and `ping` normally work without administrator rights. The location `C:\Windows\System32` does *not* prove the window is elevated.

The window or tab title commonly indicates **Administrator** when elevated. `whoami /groups` can also expose the integrity level of the token; a high integrity level is a useful check.

02Slides 8–11

## Files, navigation, and redirection

Navigate safely, create your practice folder, and save command results to evidence files.

### Windows paths

A path identifies a location such as `C:\Users\Student\Documents\Report.txt`. `C:\` is a drive root. A **relative path** is interpreted from your current folder; an **absolute path** identifies the full location.

| Example | Meaning |
| --- | --- |
| `cd ..` | Move to the parent folder |
| `cd \` | Move to the root of the current drive |
| `cd /d D:\Labs` | Change drive and directory together |
| `cd "C:\Program Files"` | Quote paths containing spaces |

Press `Tab` for path completion, `↑`/`↓` to recall previous commands, and `Ctrl` + `C` to interrupt a running command.

### Essential CMD commands

| Command | Purpose |
| --- | --- |
| `dir` | List files and folders |
| `cd` | Show or change directory |
| `mkdir Practice` | Create a folder |
| `cls` | Clear the console |
| `echo Hello Windows` | Print text |
| `type note.txt` | Display a text file's contents |

Environment variables such as `%USERPROFILE%`, `%USERNAME%`, and `%COMPUTERNAME%` expand to settings for the current machine and account.

### Redirect output: > and >>

By default, a command displays its standard output in the terminal. `>` writes standard output to a file, **creating or overwriting** it; `>>` **appends** instead.

```
hostname > identity.txt
whoami >> identity.txt
type identity.txt
```

**Watch the overwrite**

If `identity.txt` already exists, using `>` again replaces its existing contents. Use `>>` when you intend to preserve the earlier output. Errors written to standard error may not be captured by these simple examples.

### Friday practice: create an evidence folder

Execute these commands in your Jump Box's CMD session:

```
cd /d %USERPROFILE%
mkdir -Lab
cd -Lab
echo Hello Windows > note.txt
type note.txt
notepad note.txt
```

If the folder already exists from an earlier attempt, the `mkdir` command may report that it exists; continue by entering the folder. Your evidence folder will be reused on Tuesday.

I created the evidence folder and verified `note.txt`.

03Slides 12–15

## CMD network diagnostics

Identify local IP information and use complementary tools to test connectivity, DNS, and paths.

### Read ipconfig correctly

```
ipconfig
ipconfig /all
```

Identify the active adapter and locate its **IPv4 address**, **subnet mask**, **default gateway**, **DNS servers**, and **DHCP enabled** setting. An IPv4 address identifies the interface; a default gateway provides a route beyond the local network; DNS resolves names to addresses.

```
ipconfig /all > network.txt
notepad network.txt
```

**Remote lab safety**

Do not run `ipconfig /release` or `ipconfig /renew` on the remote Jump Box unless the instructor directs you. Changing or releasing the network address could interrupt your remote access.

### Ping, DNS, and route testing

| Tool | Example | Question answered |
| --- | --- | --- |
| `ping` | `ping 8.8.8.8` | Did an ICMP echo reply return? |
| `nslookup` | `nslookup microsoft.com` | What answer does a DNS server provide? |
| `tracert` | `tracert 8.8.8.8` | Which network hops respond along the route? |

`ping -t 8.8.8.8` keeps sending echo requests until interrupted with `Ctrl` + `C`. ICMP may be blocked by firewalls, including on other Windows student VMs, so lack of a reply does not establish that the computer is offline.

`nslookup` queries DNS rather than representing every aspect of the Windows name-resolution process; its result can sometimes differ from what an application experiences.

### Troubleshoot in layers

Jump Box**→**Gateway**→**Network hops**→**Destination

1. Check the local IP configuration and active adapter.
2. Test a reachable gateway or approved target.
3. Test DNS separately with `nslookup`.
4. Use `tracert` to investigate responding hops.
5. Record what each test *does* and *does not* prove.

I saved IP configuration and tried a ping and DNS lookup.

04Slides 16–18

## CMD inventory and Friday checkpoint

Collect essential facts and understand why Windows Terminal may host your CMD session.

### Five inventory commands

| Command | Use |
| --- | --- |
| `hostname` | Computer name |
| `whoami` | Current signed-in identity |
| `systeminfo` | Operating system and computer information |
| `tasklist` | Running processes |
| `netstat -ano` | Connections, listening ports, and process IDs |

`systeminfo` can take several seconds; do not assume that it has frozen.

```
hostname >> network.txt
whoami >> network.txt
```

### Windows Terminal preview

Windows Terminal is an application with tabs and profiles. CMD and PowerShell are shells that can run inside it. Right-click Start and choose **Terminal**, or search for Terminal from Start.

A modern-looking CMD window can still be CMD. The shell is determined by what is running, not by the appearance of the window.

Friday checkpoint: I can identify my machine and network configuration and show saved evidence files.

05Slides 19–24

## PowerShell foundations

Learn how PowerShell uses objects, cmdlets, parameters, help, and aliases.

### From CMD text to PowerShell objects

PowerShell is both an interactive shell and a scripting environment. Its cmdlets emit **objects** whose properties can be filtered, selected, sorted, and exported.

```
tasklist
Get-Process
```

Both are useful, but the second command provides structured process objects. Launch PowerShell from Start search. On Windows 11 Jump Boxes this will often be **Windows PowerShell 5.1**; PowerShell 7 may be separately installed and uses `pwsh.exe`.

### Cmdlets and parameters

```
Get-Service -Name Spooler
```

**Get** is the action (verb), **Service** the subject (noun), **-Name** the parameter, and **Spooler** its value. Tab completion can help with command and parameter names.

| Cmdlet | Typical use |
| --- | --- |
| `Get-ComputerInfo` | Windows and computer details |
| `Get-Process` | Running processes |
| `Get-Service` | Service status |
| `Get-LocalUser` | Local user accounts |
| `Get-NetIPConfiguration` | Network interface and IP configuration |

For more focused output use `Get-ComputerInfo | Select-Object CsName,WindowsProductName,WindowsVersion,OsBuildNumber`. Some properties vary by build; verify the actual results.

### PowerShell help and Microsoft Learn

```
Get-Command -Noun Service
Get-Help Get-Service
Get-Help Get-Service -Examples
Get-Help Get-Service -Detailed
Get-Help Get-Service -Online
```

[Microsoft Learn PowerShell documentation ↗](https://learn.microsoft.com/en-us/powershell/) is a primary source for current syntax, parameters, and examples. Built-in help may be incomplete until help content is installed or updated; use the online documentation when needed.

### Aliases and old commands

PowerShell recognizes aliases for some familiar commands. It also permits many traditional external Windows programs to run.

| What you type | PowerShell behavior |
| --- | --- |
| `dir` | Alias for `Get-ChildItem` |
| `cd` | Alias for `Set-Location` |
| `cls` | Alias for `Clear-Host` |
| `tasklist` | Runs an external Windows program |
| `ipconfig` | Runs an external Windows program |

```
Get-Alias dir
Get-History
```

Arrows and Tab are useful in PowerShell as well. Some additional history shortcuts depend on the host and configured input module.

06Slides 25–27

## Pipelines and network troubleshooting

Filter structured objects, diagnose ports and names, and export evidence.

### The pipeline operator |

The PowerShell pipeline `|` passes objects produced by one command into the next command. It is different from redirecting the displayed output to a file.

```
Get-Service | Where-Object Status -eq 'Running'
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
```

The second example lists processes with the highest **accumulated CPU time**, *not* the current live CPU percentage. For live CPU and memory usage, inspect Task Manager.

### PowerShell network diagnostics

```
Get-NetIPConfiguration
Test-NetConnection 8.8.8.8
Test-NetConnection microsoft.com -Port 443
Resolve-DnsName microsoft.com
```

`Test-NetConnection` can test ICMP reachability or TCP ports. Port 443 is commonly used for HTTPS. `Resolve-DnsName` provides DNS diagnostic detail. These commands connect the lesson to NETW 1027.

**Interpret tests carefully**

Successful DNS resolution does not guarantee a service works. A failed ping does not automatically mean the remote system or its TCP services are down.

### Output to text and CSV

```
Get-Service | Out-File .\services.txt
Get-Process | Select-Object ProcessName,Id,CPU |
    Export-Csv .\processes.csv -NoTypeInformation
```

Use `Out-File` for readable text and `Export-Csv` for tabular data. The resulting CSV can be opened in Excel. Windows PowerShell 5.1 has different default text encodings than modern PowerShell 7; be aware of this if moving exported files between tools.

I exported one text report and one CSV report.

07Slides 28–31

## Scripts, execution policy, and AI

Understand basic script files and practice safe, critical use of AI-generated PowerShell.

### What is a .ps1 script?

A PowerShell script is a text file containing commands. It normally has the `.ps1` extension. A comment begins with `#`.

```
# SystemCheck.ps1 — read-only example
hostname
Get-NetIPConfiguration
Get-Service -Name Spooler
```

Save as `SystemCheck.ps1`. From the script's directory run `.\SystemCheck.ps1` — the `.\` explicitly identifies the current directory. Scripts might be blocked by the applicable execution policy.

### Execution policy is not administrator elevation

```
Get-ExecutionPolicy
Get-ExecutionPolicy -List
```

Execution policy affects when script files run; it does **not** grant administrator rights or establish that a script is trustworthy. Common values include **Restricted**, **RemoteSigned**, **AllSigned**, **Unrestricted**, **Bypass**, and **Undefined**. Policies can apply at Process, CurrentUser, LocalMachine, and Group Policy scopes.

A Process-scoped change can be temporary, but only make policy changes as directed by the instructor. Higher-precedence organizational policies may override them.

**Do not bypass security casually**

Read and understand the script, check its source, and test in the Jump Box before considering any production deployment. Execution policy is not a true security boundary.

### Use AI as a draft assistant, not an authority

AI tools such as Microsoft Copilot can propose scripts, explain commands, and suggest troubleshooting steps. They can also invent cmdlets, use outdated utilities, or accidentally alter system settings.

1. **Review:** Read every command and look up unfamiliar syntax.
2. **Test:** Run only in a suitable isolated test VM.
3. **Verify:** Compare output against Windows tools and documentation.
4. **Deploy:** Only after appropriate testing, approval, and safeguards.

Be cautious when online examples use deprecated tools such as `wmic` or `Get-WmiObject`. Modern CIM cmdlets such as `Get-CimInstance` are preferable when supported.

### Copy-ready Copilot classroom prompt

Write a beginner-friendly Windows PowerShell 5.1 script for a Windows 11 test VM that reports the computer name, current username, Windows version, IPv4 configuration, and Print Spooler service status. Use read-only commands only. Include comments explaining each command. Display clearly labeled results. If a query fails, show an understandable error message; do not silently hide errors. Do not change system settings, accounts, services, firewall rules, or execution policy. Explain whether administrator privileges are needed, how to save the code as SystemCheck.ps1, and how to review and test it safely on a non-production VM.

Copy Copilot prompt

**Class discussion:** Which lines are read-only? Are they valid for Windows PowerShell 5.1? Does the script silently suppress errors? What should the student test before trusting the report?

08Slides 32–38

## Windows Terminal and HarbourTech ticket

Apply command-line skills to a support case and record professional findings.

### Three tools, different roles

| Tool | Role |
| --- | --- |
| **CMD** | Traditional Windows command shell (`cmd.exe`) |
| **PowerShell** | Administrative shell and scripting environment (`powershell.exe`; PowerShell 7 uses `pwsh.exe`) |
| **Windows Terminal** | Modern application hosting shells in tabs and profiles |

Open Terminal by right-clicking Start and choosing **Terminal**, or search for it. Choose Terminal (Admin) only when elevation is required.

### HarbourTech ticket HT-1042

HARBOURTECH SUPPORT**HT-1042**

#### “My computer is slow”

Employee reports sluggish Windows 11 performance and slow application launches beginning this morning. The cause is not yet known.

Start with facts: identify the computer and user; check live CPU and memory in Task Manager; inspect running processes, disk free space, service status, and relevant event logs. If the reported issue involves network applications, test network connectivity separately.

### Performance evidence: use the right tool

| Question | Tool or command |
| --- | --- |
| Is CPU or memory busy *now*? | Task Manager (live performance) |
| Which processes have high accumulated CPU time? | `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5` |
| How much free disk space is available? | `Get-Volume` |
| Are recent system errors present? | `Get-WinEvent` (use appropriate filters and access) |
| Can the service's TCP port be reached? | `Test-NetConnection host -Port 443` |

Do not change settings just because a result looks unfamiliar. Verify observations and get guidance before taking action.

### Write a professional support note

**Symptom**

What the employee actually reported.

**Environment**

Workstation, OS, user, time.

**Tests performed**

Tools, commands, and steps.

**Findings**

Observed data, not guesses.

**Next steps**

Justified action or escalation.

Keep the language clear, objective, and professional. Attach the relevant text or CSV reports as evidence if appropriate.

### Final checkpoint and what happens next

By the end of Tuesday you should be able to choose a suitable CMD or PowerShell command, explain its result, save useful evidence, check reference documentation, and prepare an accurate support note.

I completed Practice Lab Part B and documented HarbourTech findings.

**The classroom lab is ungraded practice.** A separate graded  assignment will be released after Tuesday, based on a new scenario rather than simply repeating this worksheet.

**References:**  Command-Line Workshop (38 slides); *Windows 11 Inside Out*, Chapter 16; [Microsoft Learn — PowerShell](https://learn.microsoft.com/en-us/powershell/); [Microsoft Learn — Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands).
Teaching material: AI-assisted draft for instructor review. Validate commands against your own Windows 11 build before applying them.
