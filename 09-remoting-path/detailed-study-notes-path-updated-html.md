# Nov27 Detailed  Study Notes PATH UPDATED

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# PowerShell, Environment Variables & Windows Startup Troubleshooting

Detailed student study notes | Friday,  | PATH explanation updated to match the classroom slides and TeachBooks reading.

## In this study guide

* [1. Learning goals and lesson sequence](#overview)
* [2. Windows PowerShell 5.1 and PowerShell 7](#powershell)
* [3. PowerShell scripts (.ps1)](#ps1)
* [4. Execution policy and scope](#policy)
* [5. PowerShell remoting and credentials](#remote)
* [6. Environment variables: purpose and use](#env)
* [7. How PATH finds programs](#path)
* [8. PuTTY practical exercise](#putty)
* [9. Windows startup troubleshooting](#startup)
* [10. Windows Recovery Environment (WinRE)](#winre)
* [11. Review questions and answers](#review)
* [12. Next class and references](#next)

Lesson roadmap

## 1. What are we learning today?

Today brings together three tasks a Windows support technician will encounter: **repeat an administrative task**, **configure an application so Windows can find it**, and **choose an appropriate first response when Windows fails to start**.

| Time | Topic | Instruction type |
| --- | --- | --- |
| 30 minutes | Finish PowerShell: versions, scripts, execution policy, short remote demo | Theory and instructor demonstration |
| 30 minutes | Environment variables, PATH and PuTTY | Theory and practical exercise |
| 15 minutes | Break | — |
| 45 minutes | Windows startup troubleshooting and WinRE | Theory and guided discussion; no destructive recovery today |

**How this relates to course outcomes:** these activities mainly reinforce Outcome 2 (use Windows administrative tools). The next installation lab supports Outcome 1, while your professional technician report supports Outcome 3 (system support documentation).

Theory

## 2. Windows PowerShell 5.1 versus PowerShell 7

Windows PowerShell 5.1 ships with Windows and uses the traditional Windows PowerShell environment. PowerShell 7 is a newer, separately installed, cross-platform version. Both can coexist on the same Windows 11 computer. Installing PowerShell 7 does not uninstall or replace Windows PowerShell 5.1.

| Windows PowerShell 5.1 | PowerShell 7 |
| --- | --- |
| Launch with `powershell.exe` | Launch with `pwsh.exe` or `pwsh` |
| Installed with supported Windows versions | Installed or updated separately |
| Uses Windows PowerShell 5.1 runtime/modules | Modern PowerShell runtime; some legacy modules require compatibility handling |

Instructor demonstration

### Install the latest stable PowerShell 7 with WinGet

```
winget install --id Microsoft.PowerShell -e --source winget

# Open a NEW terminal, then run:
pwsh
$PSVersionTable.PSVersion
```

If `pwsh` is not recognized immediately after installation, close and reopen your terminal. The typical executable path is `C:\Program Files\PowerShell\7\pwsh.exe`. PowerShell 7 may not appear instantly in Start search if shortcuts or indexing have not refreshed.

**Useful distinction:** the two shells may have different module support and compatibility. You should recognize the shell you are using before troubleshooting a command.

Theory

## 3. What is a PowerShell script (.ps1)?

A **`.ps1` file is a plain-text file** containing one or more PowerShell statements. Those statements may include commands, variables, conditions and loops. Saving commands in a script lets a technician run the same sequence repeatedly without retyping it—and helps make results more consistent.

For example, instead of typing several information-gathering commands on every workstation, a technician can save them in `StaffReport.ps1` and reuse the script.

Instructor demonstration

### A simple repeatable report

```
# StaffReport.ps1
Write-Output '=== COMPUTER ==='
hostname
Write-Output '=== ACCOUNT ==='
whoami
Write-Output '=== WINRM SERVICE ==='
Get-Service -Name WinRM
```

Create and save the file in Notepad or VS Code as `StaffReport.ps1`, then run it from PowerShell in the folder where it is saved, using an explicit relative path:

```
cd C:\WindowsLab\Scripts
.\StaffReport.ps1
```

The `.\` prefix means “run the file from the current folder.” Saving a script is not the same as automatically trusting it; execution policy and organizational security controls may still affect whether it runs.

### Where do administrators find examples?

* [ScriptRunner ActionPacks on GitHub](https://github.com/scriptrunner/ActionPacks) — public script examples and administrative actions.
* [ScriptRunner Script Library](https://www.scriptrunner.com/resources/script-library) — additional reference material.

**Never run an unknown downloaded script blindly.** Read it first, understand what systems and files it changes, check that you trust the source and test in an appropriate lab environment.

Theory

## 4. Execution policy: modes and scopes

PowerShell execution policy controls which scripts may run under certain conditions. It is intended to reduce accidental execution and **is not a security boundary**. In a managed organization, Group Policy may override settings chosen by an individual technician.

### Common execution policy modes

| Mode | Practical meaning |
| --- | --- |
| `Restricted` | Interactive commands work, but PowerShell script files are blocked. |
| `AllSigned` | Scripts and configuration files must be signed by a trusted publisher. |
| `RemoteSigned` | Locally created scripts may run unsigned; scripts downloaded from the internet ordinarily require a valid signature or appropriate unblocking. |
| `Unrestricted` | Scripts are permitted, subject to warnings for files marked as downloaded from the internet on Windows. |
| `Bypass` | No execution-policy restrictions or prompts from this mechanism; use deliberately for trusted work. |

**Scope is a separate concept:** `Process` applies to the current shell process, `CurrentUser` applies to the signed-in user, and `LocalMachine` applies machine-wide. `MachinePolicy` and `UserPolicy` can be configured by Group Policy and take precedence.

Instructor demonstration

```
# Inspect the policies that apply:
Get-ExecutionPolicy -List

# Temporarily allow a trusted script in THIS PowerShell process:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# Verify:
Get-ExecutionPolicy -List

# Run the trusted .ps1 script, then close the shell.
```

**Why Process scope?** The override expires automatically when that PowerShell process closes. You can also remove it in that session with `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Undefined`, subject to higher-priority policy settings. You do not need to weaken the entire computer merely to demonstrate a trusted script.

Instructor demonstration only

## 5. PowerShell remoting: the Staff PC and the Jump Box

**Purpose:** an administrator sits at the Jump Box, authenticates to another Windows machine, and runs commands on the remote Staff PC without physically moving to its keyboard.

### Staff PC — destination

Accepts incoming WinRM/PowerShell connections, must permit the traffic through its firewall, and validates the account credentials.

### Jump Box — source

Initiates the connection and supplies the Staff PC credentials. A simple local WinRM service check may also be necessary on a fresh clone.

Our slides use one example pair, `10.250.65.21 → 10.250.65.20`. The new screenshot below comes from **a different classroom pair: `10.250.65.250 → 10.250.65.251`**. Every student must substitute the IP address of their own Staff PC.

### Step A — on the Staff PC (PowerShell 5.1 as Administrator)

```
hostname
Get-NetConnectionProfile
Get-Service WinRM
Enable-PSRemoting -Force
Test-WSMan localhost
```

On a trusted, isolated classroom network, a network profile of `Private` or `DomainAuthenticated` is usually needed for the standard WinRM firewall configuration. If the interface is `Public`, investigate the network profile rather than assuming that starting the WinRM service alone is enough. If appropriate for the trusted classroom VLAN, an administrator can change the profile through `Set-NetConnectionProfile`.

### Step B — on the Jump Box (PowerShell 5.1 as Administrator)

```
Start-Service WinRM
$target = '10.250.65.251'  # Replace with YOUR Staff PC IP
Test-NetConnection $target -Port 5985
Set-Item WSMan:\localhost\Client\TrustedHosts -Value $target -Concatenate -Force
Test-WSMan $target
```

A `TcpTestSucceeded : True` result means TCP 5985 is reachable; it does **not** prove authentication succeeded. `Test-WSMan` verifies a responding WS-Management endpoint. Only a successful authenticated session demonstrates permission to run commands remotely.

### Step C — sign in using the correct account

Real classroom screenshot. The credential prompt shows `localhost\itadmin`, but the screenshot does not by itself establish that remote authentication succeeded.

| Credential syntax | Meaning |
| --- | --- |
| `STAFFPC\itadmin` | Local account `itadmin` belonging to the remote machine named STAFFPC. **Use that machine's actual name.** |
| `CORP\itadmin` | Account `itadmin` belonging to the CORP Active Directory domain, when applicable. |
| `localhost\itadmin` | Uses a local-host context. It is **not a wildcard** for any remote machine. Avoid teaching it as a generic way to specify a remote computer's local account. |

**Backslash, not slash.** The format is `COMPUTER\username` or `DOMAIN\username`, using the `\` character. Find the target hostname by typing `hostname` directly on the remote Staff PC.

On the Jump Box, after confirming the remote Staff PC's actual name:

```
$cred = Get-Credential -UserName 'STAFFPC\itadmin'
Enter-PSSession -ComputerName $target -Credential $cred

# The following commands now execute ON THE REMOTE STAFF PC:
hostname
whoami
Get-Service -Name WinRM

# Return to the Jump Box:
Exit-PSSession
hostname
```

Expected observation: `hostname` prints the Staff PC name while connected and the Jump Box name after `Exit-PSSession`. `whoami` identifies the account in the remote session.

### Fast troubleshooting checklist

| Symptom | Most useful first check |
| --- | --- |
| `Enable-PSRemoting` rejects firewall setup | Check the Staff PC network profile. A Public network can block configuration of the standard exception. |
| `Test-NetConnection` fails on port 5985 | Check destination IP, WinRM listener, network path and firewall. |
| TrustedHosts error on Jump Box | Check whether local WinRM is running with `Get-Service WinRM` and `Start-Service WinRM`. |
| Access denied after credential prompt | Check the account prefix, password, remote privileges and local-account remoting restrictions. |
| `hostname` still shows Jump Box | The remote session may not be established; inspect the preceding error. |

Security note: TrustedHosts affects how a client trusts remote destinations and is not the same as the remote machine authenticating the user. Use explicit host entries and approved lab machines; avoid `*` as a blanket setting.

Theory — start here

## 6. Environment variables: what problem do they solve?

**Think of an environment variable as a label with a value.** Windows makes these named settings available to programs and command shells. The program asks Windows for the value instead of assuming every user has the same folders.

### `USERPROFILE` → user's folder

For `itadmin`, the value may be `C:\Users\itadmin`. For `learner01`, it may be `C:\Users\learner01`.

### `TEMP` → temporary files

An application asks Windows where to store temporary work instead of picking one user's Temp directory.

### `PROGRAMDATA` → shared app data

A common location for application information shared among users on a PC.

### `PATH` → folder search list

A **special** environment variable containing the folders a command shell searches when you type an executable's name.

**Key distinction:** Environment variables are a general concept. **PATH is only one environment variable.** PATH is a list of folders; USERPROFILE is usually one folder path.

### Why this matters when you write a script

A script with `C:\Users\itadmin` hard-coded may not work correctly for Jordan. The same script can instead read the *current user's* profile location:

```
# Fragile: assumes an account called itadmin
$folder = 'C:\Users\itadmin'

# Portable: works for the account running this script
$folder = $env:USERPROFILE
Write-Host "Profile folder: $folder"

# Ask Windows for a temporary folder
$logFile = Join-Path $env:TEMP '-demo.log'
Set-Content -Path $logFile -Value 'Test completed.'
Get-Content -Path $logFile
```

### Read the same value in CMD and PowerShell

| What you want | Command Prompt (CMD) | PowerShell |
| --- | --- | --- |
| Current user's profile | `echo %USERPROFILE%` | `$env:USERPROFILE` |
| Temporary folder | `echo %TEMP%` | `$env:TEMP` |
| Search folders | `echo %PATH%` | `$env:PATH` |

**Try it:** Sign in as `itadmin`, display `%USERPROFILE%`, then compare it with the result for `learner01`. Same variable *name*; different variable *value*.

Environment variables tell an application *where* to look. They do not grant permission: NTFS permissions still control access.

Theory

## 7. PATH is an address book of folders

The TeachBooks reading describes PATH as an **address book**: a list of directories a command shell can search for programs. You do not normally have to type the full location of a program *if its folder is on PATH*.

**Remember the difference:** `C:\WindowsLab\Tools` is the **folder** to add to PATH. `C:\WindowsLab\Tools\putty.exe` is the **program** inside that folder. Do **not** add `putty.exe` itself as a PATH entry.

### The three-stage lookup (simplified CMD example)

1**You type `putty`**CMD receives the command.

2**Search places to look**CMD considers its normal locations and PATH folders.

3**Find `putty.exe`**If found, the application starts. If not, a “not recognized” message appears.

### What does a PATH value look like?

```
C:\Windows\System32;C:\Windows;C:\WindowsLab\Tools
```

The **semicolon** separates folder entries. This is an illustrative excerpt, not the full PATH value that every computer must have.

### Before and after: prove the difference

| Situation | What you type in CMD | What it tells you |
| --- | --- | --- |
| **Before:** PuTTY's folder not found through PATH | `putty` | May return *“not recognized”*. |
| Full path supplied | `"C:\WindowsLab\Tools\putty.exe"` | Starts PuTTY if the file exists and you're allowed to run it. |
| **After:** PuTTY folder added to PATH and a fresh shell opened | `where putty` | Shows `C:\WindowsLab\Tools\putty.exe`. |
| Then launch by name | `putty` | Starts PuTTY without entering its full location. |

**Shell detail:** In PowerShell, use `where.exe putty` to find the executable (because `where` on its own may mean `Where-Object`). To run an EXE by full path, use `& 'C:\WindowsLab\Tools\putty.exe'`.

### Who can see the PATH entry? User vs. System

### User PATH — one account

Add `C:\WindowsLab\Tools` to **itadmin's User PATH**. New processes for itadmin will be able to resolve PuTTY, but Jordan (`learner01`) does not automatically inherit itadmin's User PATH.

### System PATH — all users

Add the folder to **System PATH** only when the tool should be available to everyone. New environments for both users can then include it, subject to permissions and session refresh.

**Practical default:** Modify *User PATH* for one person's utility. Our classroom also uses *System PATH* deliberately to demonstrate the difference.

### Instructor demonstration: adding a PATH entry

1. In File Explorer, confirm `putty.exe` is inside `C:\WindowsLab\Tools`. Copy the **folder path**.
2. Open Start and search for **Edit environment variables for your account**. Under *User variables*, select **Path → Edit → New**.
3. Paste `C:\WindowsLab\Tools` as its own row. **Don't overwrite or delete the existing entries.** Select OK to save.
4. Close the old Command Prompt and open a **new** one. Run `where putty`, then `putty`.

**Why reopen?** A terminal normally receives environment settings when it starts. An already-open terminal can still have the *old* PATH. If a newly opened terminal still doesn't see the change, sign out and back in before considering more invasive steps.

Adapted for the Staff PC exercise from [TU Delft TeachBooks: Environment Variables (Windows)](https://teachbooks.io/learn-programming/install/common/env_vars_windows.html).

Student hands-on — existing Staff PC

## 8. PuTTY: prove User PATH vs. System PATH

**Help desk ticket:** "PuTTY is installed, but typing `putty` doesn't work." Your job is to find the real cause and demonstrate why `itadmin` and `learner01` can see different results.

**Before changing anything:** PATH is a list of *folders*. Your evidence must show the location of `putty.exe`, whether that folder is on PATH, and which user account you're testing.

1. Download **standalone** `putty.exe` from the [official PuTTY site](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) (not the installer). Save it in `C:\WindowsLab\Tools` on the existing Staff PC.
2. Confirm the file is present: `C:\WindowsLab\Tools\putty.exe`. Ensure both accounts have read/execute permissions.
3. In CMD, first type `putty`. Then try the full path `"C:\WindowsLab\Tools\putty.exe"`. Explain why the results can differ.
4. As `itadmin`, add `C:\WindowsLab\Tools` to **User PATH** using *Path → Edit → New*.
5. Open a **new** CMD window. Run `where putty`, then `putty`. Record your successful result.
6. Sign in as `learner01` and open CMD. Run `where putty`. This account should not get itadmin's User PATH entry by itself.
7. Sign back in as `itadmin`. Remove the **PuTTY entry** you added to User PATH, then add `C:\WindowsLab\Tools` as a new row under **System PATH** (Administrator permission required).
8. Start fresh sign-in/terminal sessions and test `where putty` and `putty` as both users.

| Where was the folder added? | `itadmin` | `learner01` |
| --- | --- | --- |
| Nowhere relevant | Full path works; name may fail | Full path works; name may fail |
| itadmin's User PATH | **Found** after refresh | **Not found** unless other PATH entries exist |
| System PATH | **Found** after refresh | **Found** after refresh |

### If `putty` still says “not recognized”

1. Does `putty.exe` really exist in the folder?
2. Did you add the **folder** to PATH rather than the EXE?
3. Did you change the intended account's *User* PATH or the *System* PATH?
4. Did you open a **new** terminal or sign in again?
5. Use `where putty` in CMD or `where.exe putty` in PowerShell to verify what the shell can find.

**Technician takeaway:** Installing or copying an EXE, putting its folder on PATH, and having permission to run it are *three different things*.

Theory only today

## 9. Troubleshooting a Windows 11 startup failure

The first job is to identify **where startup is failing**. Do not immediately reset Windows or assume that all boot problems have the same cause.

| Stage / symptom | What to investigate |
| --- | --- |
| No lights, fan or display | Power, cables, physical hardware, monitor/display path. |
| Firmware appears but no OS boots | Boot device, UEFI settings, disk detection, startup configuration. |
| Windows logo appears, then repeated failures | Recent updates/drivers, startup files, disk problems; assess WinRE tools. |
| Windows reaches sign-in but crashes afterward | User profile, services, startup software, recent software changes, Event Viewer when accessible. |

### Useful technician questions

* What was the last thing the computer did successfully?
* When did the problem begin? Did anything change beforehand?
* Is there an error message, stop code or screenshot?
* Does the device power on and detect its storage drive?
* What important data exists on this PC, and is it backed up?

**Key principle:** choose the least disruptive credible next step based on the evidence; protect data and document actions before destructive recovery changes.

Theory today · hands-on later

## 10. Windows Recovery Environment (WinRE)

**WinRE** is Microsoft's recovery environment. It provides diagnostic and repair tools when normal Windows startup is not possible or when an administrator deliberately enters the recovery options.

### How to enter WinRE

* If Windows still starts, use **Settings → System → Recovery → Advanced startup** or **Shift + Restart**.
* If Windows repeatedly fails to start, automatic recovery may launch; recovery media can also provide access to troubleshooting tools.

### Understand the choices

| Tool | Use case | Important caution |
| --- | --- | --- |
| **Startup Repair** | Attempts to diagnose and fix certain Windows boot issues. | Not guaranteed to repair every type of failure. |
| **Startup Settings / Safe Mode** | Starts Windows with a limited set of components for investigation. | A successful Safe Mode boot is diagnostic evidence, not a complete repair. |
| **System Restore** | Rolls system settings back to an earlier restore point. | Requires a usable restore point; may affect apps/drivers/settings. |
| **Uninstall Updates** | Useful when a recent update appears strongly connected to the problem. | Review available options and potential consequences. |
| **Reset this PC — Keep my files** | Reinstalls Windows while designed to preserve personal files. | Applications and various settings are removed; backup remains important. |
| **Reset this PC — Remove everything** | Reinstalls Windows and removes personal files, apps and settings. | Destructive; confirm backup and authorization. |
| **Clean USB installation** | Installs Windows using bootable installation media. | Storage/partition choices may delete data; not identical to Reset. |

Today is a **theory introduction**. Students will explore practical deployment and recovery on appropriate lab systems in later classes. Do not deliberately damage or reset today's existing assignment VMs.

Self-check

## 11. Review questions and model answers

1. What does .ps1 mean?

A plain-text PowerShell script file. It stores commands and optional logic that can be executed repeatedly.

2. Does installing PowerShell 7 replace Windows PowerShell 5.1?

No. They install side by side. Start PowerShell 7 with `pwsh` and Windows PowerShell 5.1 with `powershell.exe`.

3. What is the difference between Bypass and Process?

Bypass is an execution-policy *mode*; Process is a *scope* that applies to the current PowerShell process.

4. Why isn't a successful TCP 5985 test proof that remote login will work?

It confirms port reachability, not a valid user account or authorization to execute commands.

5. For a local admin on remote computer STAFFPC, which username format is clear?

`STAFFPC\itadmin`, using the target computer's actual hostname and a backslash.

6. Is localhost a wildcard meaning any remote computer?

No. localhost refers to the local host context; it should not be used to explain “any computer.”

7. What is PATH used for?

It contains directories searched when resolving executable programs by name, subject to shell-specific command-resolution rules.

8. Why might PuTTY run for itadmin but fail for learner01?

The folder containing `putty.exe` may be in itadmin's User PATH but not in Jordan's inherited environment or System PATH.

9. Why is a script using $env:USERPROFILE more portable than C:\Users\itadmin?

It reads the signed-in user's environment instead of relying on a single hard-coded account folder.

10. A PC starts failing after an update. What's a reasonable first response?

Confirm the exact symptoms, protect data, check evidence of the update, and consider WinRE tools such as uninstalling updates rather than immediately choosing Reset.

11. Should PATH contain `C:\WindowsLab\Tools` or `C:\WindowsLab\Tools\putty.exe`?

Add the folder `C:\WindowsLab\Tools`, not the filename. The command shell then looks in that folder for `putty.exe`.

12. Why might the old terminal still say “not recognized” after you changed PATH?

It may have inherited an earlier environment. Close it and open a new terminal. If needed, sign out and in again.

13. Which command is clearer for finding PuTTY inside PowerShell?

`where.exe putty`. In PowerShell, `where` can refer to the `Where-Object` alias.

Coming next

## 12. Wednesday, December 2: Bare-metal Windows 11 installation

Bring a USB flash drive you can erase.

Students will create Windows 11 installation media using Rufus and perform an attended installation on approved physical lab workstations. They will begin a **professional technician installation report** documenting equipment identification, edition/install decisions, disk configuration, drivers and updates, network setup, verification tests, issues encountered and resolutions.

This report directly supports the official documentation learning outcome. Later classes cover Windows backup/protection and hands-on recovery, followed by review before the **Wednesday, December 16 final exam**.

### Authoritative reference links

**New PATH reading:** [TU Delft TeachBooks — Environment Variables (Windows)](https://teachbooks.io/learn-programming/install/common/env_vars_windows.html) (supplemental reading for slides 15–23).

* [Microsoft: Install PowerShell on Windows](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows)
* [Microsoft: Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
* [Microsoft: about\_Remote\_Troubleshooting](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_remote_troubleshooting)
* [Microsoft: Windows Remote Management configuration and local username syntax](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management)
* [Microsoft: Windows Recovery Environment](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-recovery-environment--windows-re--technical-reference)
* [PuTTY official downloads](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* [ScriptRunner ActionPacks](https://github.com/scriptrunner/ActionPacks)

Prepared for  classroom study. Screenshots and IPs are illustrative of your lab; do not copy example IP addresses blindly to other students' VMs. Classroom material: instructor-developed with GenAI assistance and instructor review.

