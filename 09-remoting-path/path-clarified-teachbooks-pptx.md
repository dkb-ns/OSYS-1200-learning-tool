# Nov27 PATH Clarified TeachBooks

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Three jobs.
One Windows technician.

1. Run a script safely

2. Help Windows find an application

3. Decide how to recover Windows

Technician Alex helps Jordan through three realistic support problems.

1

## Slide 2

LESSON ROADMAP

105 minutes of instruction + 15-minute break

This is a focused session: finish PowerShell, teach PATH, then introduce startup recovery.

01

PowerShell

30 min

02

Environment variables

30 min

Break

15 min

03

Startup troubleshooting

45 min

Wednesday connection

Bring a USB flash drive: Rufus → bare-metal Windows 11 installation → professional technician report.

2

## Slide 3

POWERSHELL  /  30 MINUTES

Two shells can exist on the same Windows PC

The same language, but different runtimes and module compatibility.

WINDOWS POWERSHELL 5.1

POWERSHELL 7

Windows PowerShell 5.1 • illustrative version check

PowerShell 7 • illustrative version check

powershell.exe  •  included in Windows

pwsh.exe  •  modern PowerShell

Some older Windows modules require 5.1; test scripts before migrating.

THEORY

3

PS> $PSVersionTable.PSVersion
Major  Minor
5      1

PS> $PSVersionTable.PSVersion
Major  Minor
7      x

## Slide 4

POWERSHELL / INSTRUCTOR DEMO

Install PowerShell 7 beside Windows PowerShell 5.1

Use WinGet for the latest stable 7.x release; Windows PowerShell 5.1 remains installed.

INSTRUCTOR DEMO

WINDOWS POWERSHELL 5.1 → NEW TERMINAL → POWERSHELL 7

winget install --id Microsoft.PowerShell -e --source winget

pwsh
$PSVersionTable.PSVersion

WHERE TO RUN

1   Windows PowerShell 5.1
     (Administrator)

2   Open a NEW terminal

3   Launch pwsh and verify

Copy the entire dark code block. Execute the install first, then open a new terminal before running pwsh.

4

## Slide 5

POWERSHELL

What is a PowerShell script (.ps1)?

A .ps1 file saves PowerShell commands as plain text. Run it later to repeat the same task.

INTERACTIVE

Windows PowerShell  •  classroom demonstration

SAVE AS  StaffReport.ps1

Windows PowerShell  •  classroom demonstration

Save as StaffReport.ps1  •  Run:  .\StaffReport.ps1

INSTRUCTOR DEMO

5

Get-Date
Get-Service Spooler

Get-Date
Get-Service Spooler

## Slide 6

POWERSHELL  /  STUDENT RESOURCE

Explore real PowerShell scripts

ScriptRunner publishes a public gallery of PowerShell script examples for IT administrators.

STUDENT RESOURCE

PS1

PUBLIC SCRIPT REPOSITORY

ScriptRunner ActionPacks

github.com/scriptrunner/ActionPacks

ScriptRunner script library (browse by topic)

PowerShell examples for common Windows, Microsoft 365 and infrastructure administration tasks.

BEFORE YOU RUN A SCRIPT

1

Find an example

Choose a task that matches your goal

2

Read the code

Identify what commands will change

3

Test in the lab

Verify on a VM before production

Student rule: inspect and understand any downloaded script before you execute it.

6

## Slide 7

POWERSHELL

Execution policy: why does my script get blocked?

Five policy modes: script-loading rules. Process is a separate SCOPE, not a policy.

THEORY

7

Restricted

Does not run .ps1 scripts; interactive commands still work.

AllSigned

Every script must be signed by a trusted publisher.

RemoteSigned

Locally written scripts run; internet-downloaded scripts need signing or unblocking.

Unrestricted

Unsigned scripts run; Windows may warn before files from the internet.

Bypass

No script policy blocks or prompts. Use narrowly for reviewed scripts.

Practical distinction: Bypass = policy mode     •     Process = how long / where it applies

## Slide 8

POWERSHELL / INSTRUCTOR DEMO

Temporarily allow a trusted script — then restore

A Process-scoped override lasts only in this PowerShell session (unless Group Policy takes precedence).

INSTRUCTOR DEMO

ONE SELECTABLE COMMAND BLOCK • WINDOWS POWERSHELL

Get-ExecutionPolicy -List
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\StaffReport.ps1
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Undefined
Get-ExecutionPolicy -List

SCOPE MATTERS

Process
Current terminal only

CurrentUser
Persists for one user

LocalMachine
Persists for this PC

Close the shell to discard Process policy • Never use Bypass on untrusted scripts

8

## Slide 9

POWERSHELL

Final demonstration: “Where does this run?”

Instructor-only demo: Jump Box connects to Staff PC. No WinGet or app installation.

JUMP BOX

10.250.65.21

Start the session

WinRM  /  TCP 5985

STAFF PC

10.250.65.20

Runs remote commands

Enter-PSSession  →  hostname  →  Exit-PSSession

INSTRUCTOR DEMO

9

## Slide 10

POWERSHELL  /  INSTRUCTOR DEMO

STEP 1 — STAFF PC: allow incoming PowerShell

Run in Windows PowerShell 5.1 AS ADMINISTRATOR on the Staff PC, 10.250.65.20.

Windows PowerShell 5.1  •  Administrator

PRECHECK: Use Private or Domain network. If Public, STOP and inspect; do not blindly change it.

INSTRUCTOR DEMO

10

hostname
Get-NetConnectionProfile
Enable-PSRemoting -Force
Get-Service WinRM
Get-NetTCPConnection -LocalPort 5985 -State Listen

## Slide 11

POWERSHELL  /  INSTRUCTOR DEMO

STEP 2 — JUMP BOX: check the remote connection

Run in Windows PowerShell 5.1 AS ADMINISTRATOR on the Jump Box, 10.250.65.21.

Windows PowerShell 5.1  •  Administrator

CHECK: TCP port 5985 succeeds; Test-WSMan returns information before you connect.

INSTRUCTOR DEMO

11

Start-Service WinRM
$target = '10.250.65.20'
Test-NetConnection $target -Port 5985
Set-Item WSMan:\localhost\Client\TrustedHosts -Value $target -Concatenate -Force
Test-WSMan $target

## Slide 12

POWERSHELL  /  INSTRUCTOR DEMO

STEP 3 — JUMP BOX: enter, verify, exit

Start on Jump Box. Commands after Enter-PSSession run ON THE STAFF PC.

Windows PowerShell 5.1  •  Administrator

JUMP BOX

STAFF PC

Exit-PSSession returns to Jump Box

Credentials: enter STAFF-PC-NAME\itadmin and that account’s password.

INSTRUCTOR DEMO

12

$cred = Get-Credential
Enter-PSSession -ComputerName $target -Credential $cred
hostname
whoami
Get-Service -Name Spooler
Exit-PSSession
hostname

## Slide 13

FRIDAY  •  NOV 27, 2026

13

POWERSHELL  /  INSTRUCTOR DEMO

Credential prompt: which account is signing in?

The Jump Box asks for credentials that the REMOTE Staff PC can validate.

INSTRUCTOR DEMO

USE A BACKSLASH  \

STAFFPC\itadmin

Local account on the remote Staff PC

CORP\itadmin

Domain account (when domain-joined)

Screenshot shows: localhost\itadmin

Not a wildcard. Use the target PC name.

Tip: run  hostname  on the Staff PC first.

## Slide 14

ENVIRONMENT VARIABLES  /  30 MINUTES

PuTTY is on disk. Why does “putty” fail?

One application, two ways to launch it — and one missing search path.

SYMPTOM

'putty' is not recognized...

EVIDENCE

C:\WindowsLab\Tools\putty.exe

The executable opens when its full path is provided.

THEORY

14

## Slide 15

ENVIRONMENT VARIABLES / THEORY

What is an environment variable?

A named setting that gives a program information about this Windows session.

THEORY

15

THINK: NAME → VALUE

USERPROFILE

→

C:\Users\itadmin

TEMP

→

Current user’s Temp folder

PATH

→

List of folders to search

WHAT PROGRAMS DO WITH THEM

1

Windows supplies a name and value.

2

The program reads the value when it starts.

3

It uses the correct folder or setting without guessing.

Important: PATH is ONE special environment variable; not all variables are PATH.

## Slide 16

ENVIRONMENT VARIABLES / THEORY

Why developers and technicians use variables

The same script should work for more than one Windows account.

THEORY

16

HARDCODED: ASSUMES ONE USER

$folder = 'C:\Users\itadmin'

Works only if the assumed folder exists and is the right one.

PORTABLE: ASK WINDOWS

$folder = $env:USERPROFILE

Windows supplies the current account’s profile path.

CMD:  echo %USERPROFILE%       PowerShell:  $env:USERPROFILE

## Slide 17

ENVIRONMENT VARIABLES / THEORY

PATH is Windows’ address book of FOLDERS

When you type a program name, the shell checks the folders listed in PATH.

THEORY

17

THE LIST OF PLACES TO LOOK

▣

C:\Windows\System32

▣

C:\Windows

▣

C:\WindowsLab\Tools

A list of directories separated by semicolons ( ; )

THE IMPORTANT DISTINCTION

PATH contains:

C:\WindowsLab\Tools

NOT the program file:

C:\WindowsLab\Tools\putty.exe

Add the FOLDER that holds putty.exe — not the name of the EXE.

## Slide 18

ENVIRONMENT VARIABLES / THEORY

“putty” fails, but the full path works — why?

Windows can run the EXE. The missing piece is the folder lookup.

THEORY

18

BEFORE: FOLDER NOT IN PATH

C:\> putty
'putty' is not recognized...

Windows does not know which folder contains putty.exe.

AFTER: FOLDER ADDED TO PATH

C:\> where putty
C:\WindowsLab\Tools\putty.exe

Typing putty now finds the EXE in a folder on PATH.

Even BEFORE updating PATH, the full filename works: C:\WindowsLab\Tools\putty.exe

## Slide 19

ENVIRONMENT VARIABLES / THEORY

User PATH vs. System PATH: who can launch PuTTY?

The same Windows 11 PC can give two signed-in users different results.

THEORY

19

USER PATH — ITADMIN ONLY

User PATH  →  C:\WindowsLab\Tools

itadmin

PuTTY found ✓

learner01

Not found ✕

SYSTEM PATH — BOTH ACCOUNTS

System PATH  →  C:\WindowsLab\Tools

itadmin

PuTTY found ✓

learner01

PuTTY found ✓

Normal recommendation: use User PATH unless every user needs the tool.
We use System PATH later ONLY to prove the difference.

## Slide 20

ENVIRONMENT VARIABLES / INSTRUCTOR DEMO

How to add a folder to PATH (Windows GUI)

Find the folder first. Add one new PATH entry. Then verify it in a NEW terminal.

INSTRUCTOR DEMO

20

1

FIND THE FOLDER

File Explorer → C:\WindowsLab\Tools

Copy the folder path from the address bar.

2

EDIT USER PATH

Start → Edit environment variables
for your account
Path → Edit → New

Paste the folder, not putty.exe. Do not overwrite existing rows.

3

REOPEN & TEST

Close Command Prompt. Open a new one.
where putty

Success prints the full putty.exe location.

IMPORTANT: The current terminal may keep the OLD PATH. Close it and open a NEW one.

## Slide 21

HANDS-ON LAB  •  PHASE 1

PuTTY works for IT, but not for Jordan

Use your existing Staff PC: do not create another VM.

1

Save the standalone EXE

C:\WindowsLab\Tools\putty.exe

2

Test without PATH

putty → not recognized

3

Test the full path

C:\WindowsLab\Tools\putty.exe

4

Add USER Path for itadmin

C:\WindowsLab\Tools

Checkpoint: new shell → where putty → PuTTY opens for itadmin.

STUDENT HANDS-ON

21

## Slide 22

HANDS-ON LAB  •  PHASE 2

Same computer. Different user. Different result.

Prove the difference between User PATH and System PATH.

Jordan  /  learner01

Before System PATH

Command Prompt

C:\> where putty

INFO: Could not find files

Jordan  /  learner01

After System PATH

Command Prompt

C:\> where putty

C:\WindowsLab\Tools\putty.exe

As itadmin: remove your User PATH entry, then add the same folder to System PATH.

STUDENT HANDS-ON

22

## Slide 23

ENVIRONMENT VARIABLES / RECAP

If it still says “not recognized”…

Use this checklist before changing any more settings.

INSTRUCTOR DEMO

23

FRIDAY / NOV 27, 2026

1

Is putty.exe actually present?

Check C:\WindowsLab\Tools in File Explorer.

2

Did you add the FOLDER to PATH?

Add C:\WindowsLab\Tools, not putty.exe.

3

Is it the right User/System PATH?

itadmin User PATH does not apply to learner01.

4

Did you open a NEW terminal?

Old Command Prompt / PowerShell windows may have stale PATH.

CMD:  where putty
PS:   where.exe putty

## Slide 24

15-minute break

When you return:

A staff PC refuses to boot.

What is your FIRST move as the technician?

24

## Slide 25

STARTUP TROUBLESHOOTING  /  45 MINUTES

“My Windows PC will not start.” What do you ask?

Different symptoms point to different stages of the boot process.

Power / display

Does the PC turn on? Any logo or display?

Boot process

Does it reach the Windows logo or spinning dots?

Sign-in / desktop

Can the user sign in? Does the issue occur afterward?

THEORY

25

## Slide 26

STARTUP TROUBLESHOOTING

Follow the boot: where did it stop?

Understanding the stage helps you choose the next tool instead of guessing.

1

POWER

Fans, lights, display

2

UEFI / BIOS

Hardware + boot choice

3

BOOT MANAGER

Find the Windows loader

4

WINDOWS

Kernel and drivers

5

SIGN-IN

User profile and desktop

A Windows RE repair tool is not the correct response to every startup problem.

THEORY

26

## Slide 27

STARTUP TROUBLESHOOTING

How to enter Windows Recovery Environment

WinRE provides repair and diagnostic choices outside normal Windows.

WHEN WINDOWS STILL OPENS

Shift + Restart

or Settings → System → Recovery → Advanced startup

WHEN IT WILL NOT START

Recovery / install media

Boot from approved media and choose a recovery path rather than installing.

TODAY: Navigate and discuss. Do not run Reset or delete partitions.

THEORY

27

## Slide 28

WINDOWS RE

Troubleshoot → Advanced options

A guided look at the tools that can change the outcome.

CHOOSE AN OPTION

Continue

Troubleshoot

ADVANCED OPTIONS

Startup Repair

Boot/startup failures

Startup Settings

Safe Mode

Uninstall Updates

After problematic update

System Restore

Roll back to restore point

Choose a tool because it fits the symptom — not because it appears first.

THEORY

28

## Slide 29

CHOOSE THE LEAST DESTRUCTIVE TOOL

What happened immediately before the failure?

A technician chooses the first reasonable diagnostic or recovery action.

Windows starts only in Safe Mode

Investigate drivers, services, startup apps

Boot failure without recent change

Consider Startup Repair

Problem began after Windows Update

Consider Uninstall Updates

System change and restore point exists

Consider System Restore

THEORY

29

## Slide 30

DESTRUCTIVE CHOICES: UNDERSTAND THE DATA RISK

Reset is not the same as a clean USB installation

Explain the differences now; perform installation on physical racks Wednesday.

RESET — KEEP FILES

Reinstalls Windows, keeps personal files; removes apps and resets many settings.

RESET — REMOVE ALL

Reinstalls Windows and removes personal files, apps and settings.

CLEAN INSTALL — USB

Installs Windows from media; selected partition/disk choices can erase existing data.

Always check backups and BitLocker recovery information before recovery actions.

THEORY

30

## Slide 31

EXIT CHALLENGE

Three support calls. Choose your first action.

Discuss why an option fits — and what you must protect before changing anything.

A

Windows fails before sign-in. No recent changes.

Investigate the boot stage; consider Startup Repair.

B

A recent update was followed by repeated startup errors.

Consider Uninstall Updates in WinRE.

C

A new driver caused instability, but Safe Mode works.

Use Safe Mode to investigate driver/startup changes.

CLASS DISCUSSION

31

## Slide 32

WEDNESDAY PREVIEW  /  DEC 2

Your first bare-metal Windows 11 installation

Bring a flash drive you can erase. Windows Setup is next — recovery practice comes later.

1

USB

Rufus + approved Windows ISO

2

BOOT

UEFI boot selection

3

INSTALL

Choose disk / Windows edition

4

VERIFY

Drivers, network, updates

5

REPORT

Professional technician record

USB: 8 GB or larger, disposable — Rufus erases it. Use only the approved rack PC.

PREVIEW

32

## Slide 33

INSTRUCTOR / SOURCES

Official references and classroom notes

Reference links for the underlying Windows behaviours and recovery options.

1

PowerShell: Windows PowerShell 5.1 to PowerShell 7 migration — Microsoft Learn

2

PowerShell: Windows PowerShell execution policy guidance — Microsoft Learn

3

Windows Recovery Environment and Startup Repair — Microsoft Support

4

Reset your PC and Recovery options in Windows — Microsoft Support

5

PuTTY executable — official Simon Tatham PuTTY distribution site

6

AI-generated instructional material — instructor review required before distribution.

REFERENCES

33

7  •  TU Delft TeachBooks — Environment Variables (Windows)  [PATH explanation + GUI]
