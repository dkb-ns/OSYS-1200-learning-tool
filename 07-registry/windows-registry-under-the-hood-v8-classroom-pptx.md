# Windows Registry Under the Hood V8 CLASSROOM

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

PRACTICAL WORKSHOP  /  CLASSROOM LESSON

Windows Registry: Under the Hood

01

The dashboard is for drivers.
Under the hood is for technicians.

BACK UP  →  CHANGE
VERIFY  →  DOCUMENT  →  RESTORE

01

## Slide 2

What is the Registry?

02

“The registry is a system-defined database in which applications and system components store and retrieve configuration data.”

In plain English

Windows and applications keep many settings here so they can find them again later.

Microsoft Learn · Windows Registry overview

02

## Slide 3

What does it actually store?

03

YOUR SETTINGS

Appearance, Explorer preferences and per-user state

APPLICATIONS

Installation details and application configuration

WINDOWS SERVICES

Service startup types and program paths

SYSTEM INFORMATION

OS build details and hardware-related settings

03

## Slide 4

Dashboard controls vs. under the hood

04

Windows Settings / Control Panel

Registry Editor / regedit

04

## Slide 5

Open Registry Editor — follow along

05

DO THIS

1   Press Win + R
2   Type regedit
3   Approve UAC if prompted
4   Identify the left tree and right value pane

PRO TIP  ·  Paste a full key path

05

## Slide 6

Five roots. Two matter most today.

06

HKCU

HKEY_CURRENT_USER
Settings for the signed-in user

HKLM

HKEY_LOCAL_MACHINE
Computer-wide configuration

Also visible: HKCR · HKU · HKCC

## Slide 7

Key → value name → type → data

07

LOOK AT THE
RIGHT PANE

Name
What setting?

Type
What kind of data?

Data
What is stored?

## Slide 8

A key is a container. A value is a setting.

REAL REGISTRY SCREENSHOT

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

READ THE SCREEN

LEFT PANE
Advanced = key

RIGHT PANE
HideFileExt = value name
REG_DWORD = data type
1 or 0 = data

A key is LIKE a folder, but it belongs to the Registry, not the file system.

08

## Slide 9

Six steps for every Registry change

Use the same workflow on every lab and in a help-desk ticket.

01  IDENTIFY + BACK UP

What does the user want changed?
Find the exact key and value.
Record the original data.
Export the relevant key before editing.

02  CHANGE + VERIFY

Change ONLY the intended value.
Restart Explorer or sign out when required.
Observe Windows behavior, not just the Registry data.

03  DOCUMENT + RESTORE

Write the problem, key, old/new values, backup filename, and proof.
Restore the original value or import the reviewed backup.
Verify the original behavior returns.

09

## Slide 10

LAB A · What are we changing—and why?

FILE EXTENSIONS

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

THE PROBLEM

An employee receives a file named report.
Is it report.txt or report.exe?

Show filename extensions so the technician can see the actual file type.

THE REAL REGISTRY VALUE

Value name: HideFileExt
Type: REG_DWORD

1 = hide known extensions
0 = show extensions

This is a CURRENT-USER setting.

Expected visible result: File Explorer changes from report to report.txt.

10

## Slide 11

LAB A · Export the Explorer settings

We will edit the exported .reg file, then import it to make a visible Windows change.

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

1  FIND THE VALUE

Paste the complete path above into regedit.
In the RIGHT pane, locate HideFileExt (REG_DWORD).
Record the current value: 1 = hide, 0 = show.

2  EXPORT

Right-click Advanced in the LEFT pane → Export.
Save as Explorer-Advanced-Before.reg on the Desktop.
Export saves the WHOLE Advanced key, not only HideFileExt.

3  INSPECT

Right-click the saved .reg file → Edit (or Show more options → Edit).
Open it in Notepad.
Find the line "HideFileExt"=dword:00000001 (or 00000000).

Do not double-click the .reg file yet: double-clicking can immediately import its contents after a warning.

11

## Slide 12

LAB A · Edit the exported .reg file

Make an intentional edit to the backup copy—not the live Registry.

1  CHANGE THE TEXT

In Notepad, find the exact line for HideFileExt.
To SHOW extensions set:
"HideFileExt"=dword:00000000
To HIDE extensions set:
"HideFileExt"=dword:00000001

2  SAVE A COPY

Use File → Save As.
Choose All Files and UTF-16 Unicode where appropriate, retaining the .reg extension.
Name it Explorer-Advanced-Edited.reg.
Do not change other entries.

3  WHAT TO EXPECT

Notepad only changes the .reg FILE on disk.
Windows appearance will NOT change until you import the file and restart Windows Explorer.
Your original backup stays untouched.

Instructor: the initial value varies by VM. Choose the opposite value to produce a visible change.

12

## Slide 13

LAB A · Import and see the result

Your edited .reg file becomes a real Windows configuration change.

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

1  IMPORT

In Registry Editor choose File → Import.
Select Explorer-Advanced-Edited.reg.
Confirm the success message.
Check the live HideFileExt value in the right pane.

2  RESTART EXPLORER

Ctrl + Shift + Esc → Task Manager → Processes.
Right-click Windows Explorer → Restart.
Closing the File Explorer window alone did NOT work in our Staff PC VM.

3  VERIFY

Open File Explorer and inspect report.txt.
HideFileExt = 0: .txt is visible.
HideFileExt = 1: .txt is hidden.
If there is no change, verify the live value and restart Explorer again.

13

## Slide 14

LAB A · Restore and prove you can roll back

Undo the visual change using your ORIGINAL exported file.

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

1  IMPORT ORIGINAL

Registry Editor → File → Import.
Choose Explorer-Advanced-Before.reg (not the edited copy).
Confirm it imported successfully.

2  APPLY + VERIFY

Restart Windows Explorer using Task Manager again.
Reopen File Explorer.
The file-extension display should match your starting state.

3  IMPORTANT LIMITATION

Import MERGES saved values; it does not necessarily delete new entries added afterward.
This import also restores other saved Explorer Advanced values.
A .reg file is not a whole-PC backup.

14

## Slide 15

LAB B — one key, two different themes

15

REG_DWORD  0 vs 1

AppsUseLightTheme
0 = dark apps   1 = light apps

SystemUsesLightTheme
0 = dark Windows UI
1 = light Windows UI

## Slide 16

LAB B · Two DWORDs, two separate effects

HANDS-ON

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize

APPS (FIRST)

1. Export the Personalize key.
2. Record original values.
3. Change AppsUseLightTheme: 1 ⇄ 0.
4. Inspect Settings / File Explorer.
5. Restore its original value.

WINDOWS UI (SECOND)

6. Change SystemUsesLightTheme: 1 ⇄ 0.
7. Open Start menu; inspect taskbar.
8. If needed, restart Explorer.
9. Restore its original value.
10. Verify both parts of Windows.

0 = DARK  •  1 = LIGHT  •  Some apps ignore Windows theme; Registry Editor may stay white.

16

## Slide 17

LAB B — what exactly changes?

17

OBSERVE

Change one value at a time.

Watch Start / taskbar for system theme.

Watch supported apps for app theme.

Restore BOTH original values.

## Slide 18

LAB C · What if the documented value is MISSING?

MISSING VALUE

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

WHAT IS MISSING?

The Advanced KEY exists.

No clock-seconds value is listed here.

That means we CREATE A VALUE, not a new key.

Screenshot from our Staff PC: the documented value was genuinely missing.

18

## Slide 19

LAB C · Create ShowSecondsInSystemClock

NEW DWORD VALUE

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

CREATE THE MISSING VALUE

1. Export Advanced (if not already backed up).
2. Right-click EMPTY SPACE in RIGHT pane.
3. New → DWORD (32-bit) Value.
4. Name: ShowSecondsInSystemClock
5. Double-click → Value data = 1.

WHY DWORD (32-bit)?

The value type is REG_DWORD even on 64-bit Windows.

0 = seconds off
1 = seconds on

Use exactly the name shown. Spelling matters.

Creating a missing value is a routine real-world scenario—only when instructions are trusted and build-appropriate.

19

## Slide 20

LAB C · Verify seconds and reverse the edit

VISIBLE RESULT

BEFORE  ·  SECONDS HIDDEN

10:45 AM

AFTER  ·  SECONDS VISIBLE

10:45:32 AM

APPLY + VERIFY

Look at the taskbar clock; if necessary restart Windows Explorer in Task Manager.

ROLL BACK CORRECTLY

If the value was ABSENT before the lab, delete only the value you created. Otherwise restore its original data.

Clock examples are illustrative; the Registry change itself was tested successfully on the Staff PC.

20

## Slide 21

Hidden files vs. filename extensions

These are DIFFERENT settings: one shows the file; the other shows the suffix.

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

HideFileExt — REG_DWORD

0 = show file extensions
1 = hide file extensions

Example: report.txt ↔ report

Hidden — REG_DWORD

1 = SHOW hidden files
2 = HIDE hidden files

Look in the RIGHT pane for a VALUE named Hidden (it is NOT a subkey).

ShowSuperHidden

Controls protected operating-system files and is different from Hidden.
DO NOT change it in this introductory lab.

After changing Hidden or HideFileExt, use Task Manager → Windows Explorer → Restart to apply on our VM.

21

## Slide 22

OPTIONAL LAB D · Reveal a hidden test file

Only attempt this if the core labs are complete.

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

1  PREPARE

Create C:\Temp\RegistryPractice.txt (create C:\Temp first if needed).
Right-click the FILE → Properties → Hidden → Apply.
In File Explorer verify it is not shown when Hidden = 2.

2  CHANGE + APPLY

Paste the path above into Registry Editor.
RIGHT pane → double-click Hidden (REG_DWORD).
Record original data; export Advanced if necessary.
Set Hidden = 1 to show hidden items.
Task Manager → Windows Explorer → Restart.

3  VERIFY + RESTORE

The test file should appear, often with a faded icon.
Hidden = 2 hides it again.
Restart Windows Explorer after restoring.
Do not touch ShowSuperHidden.

22

## Slide 23

The Registry is a troubleshooting reference

These locations help answer specific support questions; we are NOT changing them.

STARTUP / RUN

Why does something launch when a user signs in?
Inspect Run keys. Compare with Task Manager → Startup apps.

INSTALLED SOFTWARE

Which product and version is installed?
Inspect Uninstall keys. Compare with Settings → Apps.

SERVICES + WINDOWS BUILD

How is Print Spooler configured? Compare with services.msc.
Which Windows build is installed? Compare CurrentVersion with winver.

23

## Slide 24

Investigation lab: inspect, compare, document

“Read-only” means a TASK INSTRUCTION, not a special Registry mode.

DO THIS

1. Paste the exact path from the next slide into regedit.
2. Select the named item in the LEFT tree.
3. Read value Name / Type / Data on the RIGHT.
4. Compare against the named Windows GUI tool.

DO NOT DO THIS

Do not create, rename, delete, or edit a value in these investigations.
Do not disable services or startup software.
Do not import Registry files or open unfamiliar executables.

WRITE DOWN

Answer the specific technician question for each task.
Record the key path, value name, value data, and what the matching Windows tool showed.

24

## Slide 25

LIVE DEMO · Why does Notepad open at sign-in?

25

Create a harmless startup entry, sign out, and observe Notepad opening automatically.

Then remove ONLY the value you created.

DEMO · THEN CLEAN UP

1  Paste the HKCU Run path shown below.
2  New → String Value (REG_SZ).
3  Name: -Notepad
4  Data: notepad.exe
5  Sign out / sign in; verify Notepad.
6  Delete ONLY this value; verify after next sign-in.

Run entries may be legitimate or suspicious. This demo is safe; security investigations are on the next slide.

HKCU\Software\Microsoft\Windows\CurrentVersion\Run

## Slide 26

Investigate suspicious startup entries safely

INVESTIGATION · READ ONLY

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run

ILLUSTRATIVE EXAMPLE — NOT A SCREENSHOT OF REAL MALWARE

Name

Type

Data

CloudSync

REG_SZ

C:\Users\Employee\AppData\Roaming\UnknownApp\updater.exe

TECHNICIAN QUESTION

Does the file path / publisher / context justify investigation?

DO NOT ASSUME

Run entries can be legitimate. Unknown is not proof of malware.

Check HKCU and HKLM Run; then use Task Manager / Microsoft Autoruns for more context.

26

## Slide 27

Investigate software: where is the version?

READ-ONLY · TASK 1

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall

PASTE → EXPAND → READ

1. Paste path into Registry Editor.
2. Expand Uninstall in LEFT pane.
3. Select a GUID / application subkey.
4. Locate DisplayName, DisplayVersion and Publisher (if present).
5. Record an installed application and its version.

IF YOU DO NOT FIND AN APP

Check these other common locations:

HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall

HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall

Read only. Not every app writes the same fields or appears in the same location.

27

## Slide 28

Investigate a service: compare two views

READ-ONLY · TASK 2

HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Spooler

REGISTRY EDITOR

1. Paste the Spooler path.
2. Find DisplayName (if present).
3. Inspect ImagePath.
4. Find Start (REG_DWORD).
5. Record the values; edit NOTHING.

SERVICES CONSOLE

6. Win + R → services.msc.
7. Open Print Spooler.
8. Compare Startup type and service path.
9. Explain what matches and why.

Start 2=Auto, 3=Manual, 4=Disabled (simplified).

Do not modify any value under Services: this is a diagnostic exercise, not a repair task.

28

## Slide 29

Find the Windows build in the Registry

READ-ONLY · TASK 3

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion

COPY THIS INVESTIGATION

1. Paste the path.
2. Locate DisplayVersion.
3. Locate CurrentBuild.
4. Locate UBR, if present.
5. Write down the exact version/build values.

COMPARE AGAINST WINDOWS

Win + R → winver.

Does the Windows build match?

This is useful when checking software compatibility, update levels and help-desk reports.

Note: ProductName may still say Windows 10 on Windows 11. Use winver + CurrentBuild + UBR for verification.

29

## Slide 30

Turn your findings into a support ticket

This is the same short record a help-desk technician would write after a configuration change.

USER REPORT

“File extensions are hidden. I cannot easily tell a document from an executable.”

DEVICE: Staff PC
USER: itadmin
ISSUE: File extensions not visible

TECHNICIAN ACTION

KEY: HKCU\...\Explorer\Advanced
VALUE: HideFileExt
OLD → NEW: 1 → 0
BACKUP: Desktop\Explorer-Advanced-Before.reg
ACTION: Imported edited .reg file and restarted Explorer

VERIFICATION + CLOSE

RESULT: report changed to report.txt in File Explorer.
RESTORE: Imported original .reg, restarted Explorer, checked original view.
TICKET STATUS: Resolved / verified
No production ticket required; this is a classroom example.

30

## Slide 31

PowerShell: query the same Registry setting

POWERSHELL REGISTRY

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced

$path = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced'
Get-ItemProperty -Path $path -Name HideFileExt

READ ONLY

Get-ItemProperty returns the actual DWORD from the signed-in user’s Registry.

REMEMBER HKCU:

PowerShell requires the colon in HKCU:\ — unlike the Registry Editor address bar.

We already edited this real setting using Regedit. PowerShell lets us inspect it faster.

31

## Slide 32

One device versus an entire managed fleet

GROUP POLICY + INTUNE

The same configuration goal — but the management tool depends on scale.

REGISTRY EDITOR

One Windows PC

GROUP POLICY (GPO)

Domain-managed devices

MICROSOFT INTUNE

Cloud-managed devices

GPO: central policies commonly used with Active Directory.     Intune: cloud endpoint management.
Some managed settings are Registry-backed; not every policy is a direct Registry edit.

For our lab: use Regedit on your own VM. In organizations: prefer supported centralized policies.

32

## Slide 33

Six-step Registry technician checklist

Use this process to evaluate any Registry tweak.

IDENTIFY + BACK UP

1  Identify the exact setting and reason.
2  Back up the key and record original data.

CHANGE + VERIFY

3  Change only the intended value.
4  Verify actual Windows behavior; restart Explorer when required.

DOCUMENT + RESTORE

5  Document path, values, backup filename and proof.
6  Restore the original setting and verify it again.

33

## Slide 34

Where can you explore Registry tweaks?

Optional resources · Read the explanation before using any tweak · Windows 11 VM only

34

01

ElevenForum — Windows 11 tutorials

Step-by-step guides; browse the Registry and export/import keys.

02

Winhelponline — Windows troubleshooting

Detailed explanations of Registry changes and .reg files.

03

MajorGeeks — Windows Tweaks

Large collection of tweaks; inspect examples, do not blindly execute downloads.

04

Microsoft Learn — Registry fundamentals

Authoritative reference for structure, limitations, and correct procedures.

Click a resource title to open its website  •  Materials may include older Windows versions; verify Windows 11 compatibility.

## Slide 35

How to evaluate a Registry hack safely

A website is a starting point—not permission to import an unknown .reg file

35

1

READ

What exact Windows version and key does it change?

2

CHECK

Does it alter HKCU or HKLM? What permissions are required?

3

PROTECT

Export the specific key; record original data; snapshot VM if warranted.

4

TEST

Change only one item on the disposable Staff PC VM.

5

PROVE

Observe the expected effect; document; return to the original state.

AVOID: Registry cleaners, disabling security, unreviewed downloads, boot changes and unknown startup entries. Remove lab-created entries.
