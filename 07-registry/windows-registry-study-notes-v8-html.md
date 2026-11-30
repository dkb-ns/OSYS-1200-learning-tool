# Windows Registry  Study Notes V8

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Windows Registry: Under the Hood

Extended  study notes and practical Windows 11 workshop. Every change follows **Identify → Back up → Change → Verify → Document → Restore**.

**Jump to a section**

[Fundamentals](#fundamentals)[Lab A · Export/import](#laba)[Lab B · Themes](#labb)[Lab C · Clock seconds](#labc)[Optional Lab D](#labd)[Startup](#startup)[Investigations](#investigate)[Support ticket](#ticket)[Slide notes](#slides)

## 1. What is the Windows Registry?

Microsoft defines the Registry as “a system-defined database in which applications and system components store and retrieve configuration data.” It stores many settings used by Windows, users, drivers, services and applications. It is not a folder of ordinary documents and it is not the same as an executable file.

**Car analogy:** Windows Settings and Control Panel are the dashboard controls. Registry Editor is a lower-level configuration tool for technicians—the under-the-hood view. Prefer supported Settings interfaces when available.

### Key versus value

A **key** resembles a folder. A **value** is a named setting inside that key, and its **data** is the stored information.

### HKCU versus HKLM

`HKEY_CURRENT_USER` contains settings for the signed-in user. `HKEY_LOCAL_MACHINE` contains machine-wide configuration.

### Common types

| Type | Meaning |
| --- | --- |
| REG\_SZ | Text/string, such as an application name or executable path |
| REG\_DWORD | 32-bit integer, often used for switches such as 0 and 1 |
| REG\_EXPAND\_SZ | Text that can contain expandable variables such as `%SystemRoot%` |
| REG\_BINARY | Binary data |
| REG\_MULTI\_SZ | Multiple strings |

**Navigation shortcut:** Open `regedit`, paste the entire Registry path in the address bar, then press Enter. Items in the right pane are values, not subkeys.

**Before editing:** Registry Editor has no normal Undo or Save workflow. Changes take effect when applied, but Explorer may need restarting to read them. Always record the original value and keep the exported backup.

## 2. Lab A — Edit an exported .reg file and see Windows change

**Scenario:** The employee cannot tell if a document is `report.txt` or `report.exe` because extensions are hidden. You will use a `.reg` file to update the real Windows setting and then undo your change.

**Complete key path (paste into regedit):**

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
```

In the **right pane**, locate the `HideFileExt` `REG_DWORD` value. **0 = show extensions; 1 = hide extensions.**

1. **Identify.** Open a folder containing `report.txt`. Record whether the file appears with its extension. Check the current `HideFileExt` data.
2. **Back up.** Right-click **Advanced** in the left pane → **Export**. Save `Explorer-Advanced-Before.reg` on the Desktop. This export includes the entire Advanced key.
3. **Inspect and edit.** Right-click your exported file → **Edit** (or **Show more options → Edit**) to open Notepad. Find the exact line for `HideFileExt`. To show extensions, set it to `"HideFileExt"=dword:00000000`; to hide them, use `"HideFileExt"=dword:00000001`. Choose the opposite of the starting state so there is an observable change.
4. **Save another file.** Save the modified text as `Explorer-Advanced-Edited.reg`, preserving the `.reg` extension and the original Registry export header. Do not change unrelated values.
5. **Import.** In Registry Editor, select **File → Import** and choose `Explorer-Advanced-Edited.reg`. Confirm success and recheck the live `HideFileExt` value.
6. **Apply.** Press **Ctrl + Shift + Esc → Task Manager → Processes → Windows Explorer → Restart**. Simply closing File Explorer did not work on the instructor VM.
7. **Verify.** Inspect the same file. Its name should now show or hide `.txt` according to your value.
8. **Restore.** Import `Explorer-Advanced-Before.reg`, restart Windows Explorer again, and confirm the starting behaviour returns.

**Important:** Importing a `.reg` file merges and overwrites its listed values. It is not a full machine backup and does not automatically remove values created after the export. Never double-click an untrusted `.reg` file.

## 3. Lab B — Windows Light and Dark mode

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize
```

| REG\_DWORD | 0 | 1 |
| --- | --- | --- |
| AppsUseLightTheme | Dark supported applications | Light supported applications |
| SystemUsesLightTheme | Dark Start/taskbar elements | Light Start/taskbar elements |

1. Record both current values; export the **Personalize** key.
2. Change only `AppsUseLightTheme`. Observe Settings or File Explorer; some applications may need reopening.
3. Change only `SystemUsesLightTheme`. Observe Start and the taskbar. You may see a mixed theme.
4. If the interface does not update, restart Explorer through Task Manager or sign out and back in.
5. Restore the two original values and verify.

Registry Editor itself may remain light even when supported Windows UI is dark.

## 4. Lab C — Create a missing value: taskbar seconds

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
```

This is a useful case where the **key exists** but the documented **value does not**. The instructor tested the example successfully on the Staff PC VM.

1. Check for `ShowSecondsInSystemClock` in the **right pane**.
2. Record whether it exists, and export the Advanced key before editing.
3. If missing: right-click blank space in the **right pane** → **New → DWORD (32-bit) Value**.
4. Name it exactly `ShowSecondsInSystemClock`.
5. Set value data to `1` to request seconds on the taskbar clock.
6. Observe the clock. Restart Windows Explorer through Task Manager if necessary. Confirm your own Windows build supports the behaviour.
7. If the value did not exist originally, delete only the value you created. Otherwise restore its original value. Verify.

Related Windows 11 taskbar Settings controls may also manage this behaviour. The precise UI varies by build.

## 5. Optional Lab D — Show a hidden test file

This is separate from file extensions. A file can be hidden whether or not its `.txt` suffix is displayed.

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
```

Find `Hidden` in the **right pane**. It is a **REG\_DWORD value**, not a subkey: **1 = show hidden files**, **2 = do not show hidden files**.

1. Create `C:\Temp\RegistryPractice.txt` and set its file Properties → Hidden attribute.
2. Export the Advanced key; record the original `Hidden` value.
3. Set `Hidden = 1` and restart Windows Explorer in Task Manager.
4. Verify the file becomes visible (it may look faded).
5. Restore the original value and restart Explorer again.

Do not change `ShowSuperHidden`, which controls protected operating-system files.

## 6. Startup programs and security

Programs can launch at sign-in through Registry Run values, Startup folders, scheduled tasks and other mechanisms. A Run entry is **not automatically malware**.

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

### Optional live Notepad demo

1. Export the HKCU Run key if it already exists; note all existing entries.
2. In the right pane create a **String Value (REG\_SZ)** called `-Notepad` with data `notepad.exe`.
3. Sign out and back in; Notepad should open automatically.
4. Delete **only** `-Notepad`, sign out and back in, and confirm it does not relaunch.

**Help-desk scenario:** An employee says an unknown application opens on sign-in. Inspect Task Manager → Startup apps, both Run locations, Startup folders and Task Scheduler. Verify the executable location and digital signature; do not assume a value is malicious merely because its name is unfamiliar.

[Microsoft Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) can help identify startup entries across many locations.

## 7. Read-only technician investigations

**Read-only is an instruction:** open, inspect and record existing entries, but do not edit, delete or create values. Each task compares Registry information with a familiar Windows tool.

### Task 1 — Which software version is installed?

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
```

Expand an application subkey. Find `DisplayName`, `DisplayVersion` and `Publisher` if present. Compare with Settings → Apps → Installed apps. Some 32-bit software uses `HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall`.

### Task 2 — How is Print Spooler configured?

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Spooler
```

Read `DisplayName`, `ImagePath` and `Start` where present. Open `services.msc` and compare the Print Spooler name and startup configuration. Do not change the Registry values.

### Task 3 — Which Windows build is installed?

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion
```

Inspect `DisplayVersion`, `CurrentBuild` and `UBR`, then open `winver`. Some Registry `ProductName` values may still say Windows 10 on Windows 11, so do not rely on that field alone.

### Task 4 — Which applications launch at sign-in?

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
```

Read existing value names and executable paths; compare with Task Manager → Startup apps. Do not disable anything during this task.

## 8. Document it like a support ticket

**What are we doing?** We are practising the short technician record you'd create after handling a real help-desk request. You do not need to open a GLPI ticket; simply use the example as a model.

**Issue:** User cannot distinguish report.txt from similarly named files.

**Device/user:** Staff PC / itadmin.

**Registry location:** `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`.

**Value and change:** `HideFileExt` — original 1, changed to 0.

**Backup:** `Desktop\Explorer-Advanced-Before.reg`.

**Action/verification:** Imported reviewed edited .reg file, restarted Windows Explorer through Task Manager, saw `report.txt`.

**Rollback:** Imported the original .reg file, restarted Explorer, and confirmed starting behaviour returned.

**Status:** Verified / Resolved.

## 9. PowerShell, Group Policy, and Intune

PowerShell can inspect Registry values using `HKCU:` or `HKLM:` provider paths. These examples read configuration; they do not change it.

```
$path = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced'
Get-ItemProperty -Path $path -Name HideFileExt
```

**Registry Editor:** manual configuration or troubleshooting on one PC. **Group Policy (GPO):** centrally manage settings for many domain-connected users or computers. **Microsoft Intune:** cloud-based management of devices, apps and configuration. Supported management methods are generally preferred over manual Registry changes at scale.

## 10. Slide-by-slide reference

These expandable outlines mirror the classroom PowerPoint. Follow the detailed lab instructions above for copyable paths and complete verification steps.

Slide 01: Windows Registry: Under the Hood

The dashboard is for drivers.
Under the hood is for technicians.
BACK UP → CHANGE
VERIFY → DOCUMENT → RESTORE

Slide 02: What is the Registry?

“The registry is a system-defined database in which applications and system components store and retrieve configuration data.”
In plain English
Windows and applications keep many settings here so they can find them again later.
Microsoft Learn · Windows Registry overview

Slide 03: What does it actually store?

YOUR SETTINGS
Appearance, Explorer preferences and per-user state
APPLICATIONS
Installation details and application configuration
WINDOWS SERVICES
Service startup types and program paths
SYSTEM INFORMATION
OS build details and hardware-related settings

Slide 04: Dashboard controls vs. under the hood

Windows Settings / Control Panel
Registry Editor / regedit

Slide 05: Open Registry Editor — follow along

DO THIS
1 Press Win + R
2 Type regedit
3 Approve UAC if prompted
4 Identify the left tree and right value pane
PRO TIP · Paste a full key path

Slide 06: Five roots. Two matter most today.

HKCU
HKEY\_CURRENT\_USER
Settings for the signed-in user
HKLM
HKEY\_LOCAL\_MACHINE
Computer-wide configuration
Also visible: HKCR · HKU · HKCC

Slide 07: Key → value name → type → data

LOOK AT THE
RIGHT PANE
Name
What setting?

Type
What kind of data?

Data
What is stored?

Slide 08: A key is a container. A value is a setting.

REAL REGISTRY SCREENSHOT
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
READ THE SCREEN
LEFT PANE
Advanced = key

RIGHT PANE
HideFileExt = value name
REG\_DWORD = data type
1 or 0 = data
A key is LIKE a folder, but it belongs to the Registry, not the file system.

Slide 09: Six steps for every Registry change

Use the same workflow on every lab and in a help-desk ticket.
01 IDENTIFY + BACK UP
What does the user want changed?
Find the exact key and value.
Record the original data.
Export the relevant key before editing.
02 CHANGE + VERIFY
Change ONLY the intended value.
Restart Explorer or sign out when required.
Observe Windows behavior, not just the Registry data.
03 DOCUMENT + RESTORE
Write the problem, key, old/new values, backup filename, and proof.
Restore the original value or import the reviewed backup.
Verify the original behavior returns.

Slide 10: LAB A · What are we changing—and why?

FILE EXTENSIONS
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
THE PROBLEM
An employee receives a file named report.
Is it report.txt or report.exe?

Show filename extensions so the technician can see the actual file type.
THE REAL REGISTRY VALUE
Value name: HideFileExt
Type: REG\_DWORD

1 = hide known extensions
0 = show extensions

This is a CURRENT-USER setting.
Expected visible result: File Explorer changes from report to report.txt.

Slide 11: LAB A · Export the Explorer settings

We will edit the exported .reg file, then import it to make a visible Windows change.
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
1 FIND THE VALUE
Paste the complete path above into regedit.
In the RIGHT pane, locate HideFileExt (REG\_DWORD).
Record the current value: 1 = hide, 0 = show.
2 EXPORT
Right-click Advanced in the LEFT pane → Export.
Save as Explorer-Advanced-Before.reg on the Desktop.
Export saves the WHOLE Advanced key, not only HideFileExt.
3 INSPECT
Right-click the saved .reg file → Edit (or Show more options → Edit).
Open it in Notepad.
Find the line "HideFileExt"=dword:00000001 (or 00000000).
Do not double-click the .reg file yet: double-clicking can immediately import its contents after a warning.

Slide 12: LAB A · Edit the exported .reg file

Make an intentional edit to the backup copy—not the live Registry.
1 CHANGE THE TEXT
In Notepad, find the exact line for HideFileExt.
To SHOW extensions set:
"HideFileExt"=dword:00000000
To HIDE extensions set:
"HideFileExt"=dword:00000001
2 SAVE A COPY
Use File → Save As.
Choose All Files and UTF-16 Unicode where appropriate, retaining the .reg extension.
Name it Explorer-Advanced-Edited.reg.
Do not change other entries.
3 WHAT TO EXPECT
Notepad only changes the .reg FILE on disk.
Windows appearance will NOT change until you import the file and restart Windows Explorer.
Your original backup stays untouched.
Instructor: the initial value varies by VM. Choose the opposite value to produce a visible change.

Slide 13: LAB A · Import and see the result

Your edited .reg file becomes a real Windows configuration change.
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
1 IMPORT
In Registry Editor choose File → Import.
Select Explorer-Advanced-Edited.reg.
Confirm the success message.
Check the live HideFileExt value in the right pane.
2 RESTART EXPLORER
Ctrl + Shift + Esc → Task Manager → Processes.
Right-click Windows Explorer → Restart.
Closing the File Explorer window alone did NOT work in our Staff PC VM.
3 VERIFY
Open File Explorer and inspect report.txt.
HideFileExt = 0: .txt is visible.
HideFileExt = 1: .txt is hidden.
If there is no change, verify the live value and restart Explorer again.

Slide 14: LAB A · Restore and prove you can roll back

Undo the visual change using your ORIGINAL exported file.
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
1 IMPORT ORIGINAL
Registry Editor → File → Import.
Choose Explorer-Advanced-Before.reg (not the edited copy).
Confirm it imported successfully.
2 APPLY + VERIFY
Restart Windows Explorer using Task Manager again.
Reopen File Explorer.
The file-extension display should match your starting state.
3 IMPORTANT LIMITATION
Import MERGES saved values; it does not necessarily delete new entries added afterward.
This import also restores other saved Explorer Advanced values.
A .reg file is not a whole-PC backup.

Slide 15: LAB B — one key, two different themes

REG\_DWORD 0 vs 1
AppsUseLightTheme
0 = dark apps 1 = light apps

SystemUsesLightTheme
0 = dark Windows UI
1 = light Windows UI

Slide 16: LAB B · Two DWORDs, two separate effects

HANDS-ON
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize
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
0 = DARK • 1 = LIGHT • Some apps ignore Windows theme; Registry Editor may stay white.

Slide 17: LAB B — what exactly changes?

OBSERVE
Change one value at a time.

Watch Start / taskbar for system theme.

Watch supported apps for app theme.

Restore BOTH original values.

Slide 18: LAB C · What if the documented value is MISSING?

MISSING VALUE
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
WHAT IS MISSING?
The Advanced KEY exists.

No clock-seconds value is listed here.

That means we CREATE A VALUE, not a new key.
Screenshot from our Staff PC: the documented value was genuinely missing.

Slide 19: LAB C · Create ShowSecondsInSystemClock

NEW DWORD VALUE
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
CREATE THE MISSING VALUE
1. Export Advanced (if not already backed up).
2. Right-click EMPTY SPACE in RIGHT pane.
3. New → DWORD (32-bit) Value.
4. Name: ShowSecondsInSystemClock
5. Double-click → Value data = 1.
WHY DWORD (32-bit)?
The value type is REG\_DWORD even on 64-bit Windows.

0 = seconds off
1 = seconds on

Use exactly the name shown. Spelling matters.
Creating a missing value is a routine real-world scenario—only when instructions are trusted and build-appropriate.

Slide 20: LAB C · Verify seconds and reverse the edit

VISIBLE RESULT
BEFORE · SECONDS HIDDEN
10:45 AM
AFTER · SECONDS VISIBLE
10:45:32 AM
APPLY + VERIFY
Look at the taskbar clock; if necessary restart Windows Explorer in Task Manager.
ROLL BACK CORRECTLY
If the value was ABSENT before the lab, delete only the value you created. Otherwise restore its original data.
Clock examples are illustrative; the Registry change itself was tested successfully on the Staff PC.

Slide 21: Hidden files vs. filename extensions

These are DIFFERENT settings: one shows the file; the other shows the suffix.
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
HideFileExt — REG\_DWORD
0 = show file extensions
1 = hide file extensions

Example: report.txt ↔ report
Hidden — REG\_DWORD
1 = SHOW hidden files
2 = HIDE hidden files

Look in the RIGHT pane for a VALUE named Hidden (it is NOT a subkey).
ShowSuperHidden
Controls protected operating-system files and is different from Hidden.
DO NOT change it in this introductory lab.
After changing Hidden or HideFileExt, use Task Manager → Windows Explorer → Restart to apply on our VM.

Slide 22: OPTIONAL LAB D · Reveal a hidden test file

Only attempt this if the core labs are complete.
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
1 PREPARE
Create C:\Temp\RegistryPractice.txt (create C:\Temp first if needed).
Right-click the FILE → Properties → Hidden → Apply.
In File Explorer verify it is not shown when Hidden = 2.
2 CHANGE + APPLY
Paste the path above into Registry Editor.
RIGHT pane → double-click Hidden (REG\_DWORD).
Record original data; export Advanced if necessary.
Set Hidden = 1 to show hidden items.
Task Manager → Windows Explorer → Restart.
3 VERIFY + RESTORE
The test file should appear, often with a faded icon.
Hidden = 2 hides it again.
Restart Windows Explorer after restoring.
Do not touch ShowSuperHidden.

Slide 23: The Registry is a troubleshooting reference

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

Slide 24: Investigation lab: inspect, compare, document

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

Slide 25: LIVE DEMO · Why does Notepad open at sign-in?

Create a harmless startup entry, sign out, and observe Notepad opening automatically.

Then remove ONLY the value you created.
DEMO · THEN CLEAN UP
1 Paste the HKCU Run path shown below.
2 New → String Value (REG\_SZ).
3 Name: -Notepad
4 Data: notepad.exe
5 Sign out / sign in; verify Notepad.
6 Delete ONLY this value; verify after next sign-in.
Run entries may be legitimate or suspicious. This demo is safe; security investigations are on the next slide.
HKCU\Software\Microsoft\Windows\CurrentVersion\Run

Slide 26: Investigate suspicious startup entries safely

INVESTIGATION · READ ONLY
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Run
ILLUSTRATIVE EXAMPLE — NOT A SCREENSHOT OF REAL MALWARE
Name
Type
Data
CloudSync
REG\_SZ
C:\Users\Employee\AppData\Roaming\UnknownApp\updater.exe
TECHNICIAN QUESTION
Does the file path / publisher / context justify investigation?
DO NOT ASSUME
Run entries can be legitimate. Unknown is not proof of malware.
Check HKCU and HKLM Run; then use Task Manager / Microsoft Autoruns for more context.

Slide 27: Investigate software: where is the version?

READ-ONLY · TASK 1
HKEY\_LOCAL\_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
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

Slide 28: Investigate a service: compare two views

READ-ONLY · TASK 2
HKEY\_LOCAL\_MACHINE\SYSTEM\CurrentControlSet\Services\Spooler
REGISTRY EDITOR
1. Paste the Spooler path.
2. Find DisplayName (if present).
3. Inspect ImagePath.
4. Find Start (REG\_DWORD).
5. Record the values; edit NOTHING.
SERVICES CONSOLE
6. Win + R → services.msc.
7. Open Print Spooler.
8. Compare Startup type and service path.
9. Explain what matches and why.

Start 2=Auto, 3=Manual, 4=Disabled (simplified).
Do not modify any value under Services: this is a diagnostic exercise, not a repair task.

Slide 29: Find the Windows build in the Registry

READ-ONLY · TASK 3
HKEY\_LOCAL\_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion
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

Slide 30: Turn your findings into a support ticket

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

Slide 31: PowerShell: query the same Registry setting

POWERSHELL REGISTRY
HKEY\_CURRENT\_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
$path = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced'
Get-ItemProperty -Path $path -Name HideFileExt
READ ONLY
Get-ItemProperty returns the actual DWORD from the signed-in user’s Registry.
REMEMBER HKCU:
PowerShell requires the colon in HKCU:\ — unlike the Registry Editor address bar.
We already edited this real setting using Regedit. PowerShell lets us inspect it faster.

Slide 32: One device versus an entire managed fleet

GROUP POLICY + INTUNE
The same configuration goal — but the management tool depends on scale.
REGISTRY EDITOR
One Windows PC
GROUP POLICY (GPO)
Domain-managed devices
MICROSOFT INTUNE
Cloud-managed devices
GPO: central policies commonly used with Active Directory. Intune: cloud endpoint management.
Some managed settings are Registry-backed; not every policy is a direct Registry edit.
For our lab: use Regedit on your own VM. In organizations: prefer supported centralized policies.

Slide 33: Six-step Registry technician checklist

Use this process to evaluate any Registry tweak.
IDENTIFY + BACK UP
1 Identify the exact setting and reason.
2 Back up the key and record original data.
CHANGE + VERIFY
3 Change only the intended value.
4 Verify actual Windows behavior; restart Explorer when required.
DOCUMENT + RESTORE
5 Document path, values, backup filename and proof.
6 Restore the original setting and verify it again.

Slide 34: Where can you explore Registry tweaks?

Optional resources · Read the explanation before using any tweak · Windows 11 VM only
ElevenForum — Windows 11 tutorials
Step-by-step guides; browse the Registry and export/import keys.
Winhelponline — Windows troubleshooting
Detailed explanations of Registry changes and .reg files.
MajorGeeks — Windows Tweaks
Large collection of tweaks; inspect examples, do not blindly execute downloads.
Microsoft Learn — Registry fundamentals
Authoritative reference for structure, limitations, and correct procedures.
Click a resource title to open its website • Materials may include older Windows versions; verify Windows 11 compatibility.

Slide 35: How to evaluate a Registry hack safely

A website is a starting point—not permission to import an unknown .reg file
READ
What exact Windows version and key does it change?
CHECK
Does it alter HKCU or HKLM? What permissions are required?
PROTECT
Export the specific key; record original data; snapshot VM if warranted.
TEST
Change only one item on the disposable Staff PC VM.
PROVE
Observe the expected effect; document; return to the original state.
AVOID: Registry cleaners, disabling security, unreviewed downloads, boot changes and unknown startup entries. Remove lab-created entries.

## Microsoft references and further reading

* [Windows Registry overview](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry)
* [Structure of the Registry](https://learn.microsoft.com/en-us/windows/win32/sysinfo/structure-of-the-registry)
* [reg export](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-export) and [reg import](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-import)
* [Working with Registry Keys in PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/samples/working-with-registry-keys)
* [Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns)

**Optional Windows 11 tutorials:** [ElevenForum](https://www.elevenforum.com/), [Winhelponline](https://www.winhelponline.com/), and [MajorGeeks](https://www.majorgeeks.com/). Review every proposed change before trying it on a disposable VM.

Instructional materials prepared with generative AI assistance and subject to instructor review. Check commands and build-specific behavior on your classroom VM.

