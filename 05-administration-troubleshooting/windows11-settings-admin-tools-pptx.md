# Windows11 Settings Admin Tools

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Getting to know
Windows 11

Settings, Control Panel and administrative tools

Remote work-along ·

1

## Slide 2

Today’s work-along

0–10 min

Connect and confirm the correct VM

10–35 min

Modern Settings and a basic system record

35–50 min

Control Panel and Windows Tools

50–60 min

Break

60–85 min

Task Manager, Computer Management and Services

85–110 min

A small NTFS permissions lab

110–120 min

Tool selection and exit check

Watch the demonstration, repeat the task, then compare what you found.

2

## Slide 3

Which window answers the question?

Settings

Everyday configuration

Examples: display, updates, installed apps and network settings. Start here for most ordinary configuration tasks.

Control Panel

Established Windows controls

Examples: Programs and Features and Power Options. Some items open older dialogs. Others lead back to Settings.

Administrative tools

System inspection and management

Examples: Task Manager and Computer Management. These expose processes, local accounts, volumes and services.

Choose the tool for the task. Windows has several entry points into the same system.

3

## Slide 4

The correct computer

Proxmox > your Windows 11 VM > Console

Why it matters

The browser runs on your own computer. The Windows desktop inside the console belongs to your VM.

01

Connect

Open your assigned VM and sign in with your usual administrator account.

02

Check

Open Start inside the VM. Keep all class activity in that Windows desktop.

03

Prepare

Keep a short notes document for your findings. Use mouse navigation if a keyboard shortcut affects your own computer.

Checkpoint: everyone can reach their VM’s Windows desktop.

4

## Slide 5

Modern Settings

A first stop for configuration and system information

Explore the categories.
Use search when a setting moves.

5

## Slide 6

System > About

Find the device name and installed RAM. Scroll to Windows specifications for the edition, version and OS build.

Microsoft example screenshot. Your VM’s values will differ.

Record your own values. Do not copy the example shown here.

6

## Slide 7

A useful system record

Settings > System > About

Why it matters

A support request becomes easier to investigate when it identifies the computer and its Windows installation.

01

Identify

Record the device name and Windows edition.

02

Describe

Record the Windows version, OS build and installed RAM.

03

Interpret

These are the resources and installation visible to this VM. They do not describe the entire Proxmox host.

Checkpoint: explain the difference between Windows edition and installed RAM.

7

## Slide 8

Display and accessibility

Settings > System > Display

Why it matters

Resolution controls the pixel dimensions of the desktop. Scale changes the size of text and other interface elements.

01

Locate

Find Display resolution and Scale. Record the current values.

02

Explore

Visit Accessibility > Text size. Compare its purpose with display scaling.

03

Discuss

Explain which setting might help someone who finds text too small. Keep the working console layout during class.

Checkpoint: name the setting you would try for small text.

8

## Slide 9

Storage: capacity, used space and free space

Open System > Storage. For the view shown, use Advanced storage settings > Storage used on other drives.

Microsoft example: Storage used on other drives.

Record free space on C:. RAM and storage measure different resources.

9

## Slide 10

Network settings in the VM

Settings > Network & internet > Ethernet

Why it matters

The guest needs its assigned network configuration to communicate. Today we inspect the settings already configured in the lab.

01

Find

Select the active Ethernet connection and locate its IPv4 details.

02

Record

Note the assigned IPv4 address, gateway and DNS server. Compare them with your own class network allocation.

03

Check

Locate IP assignment and DNS server assignment. Observe whether each uses manual configuration.

Checkpoint: identify your VM’s IPv4 address without changing it.

10

## Slide 11

Updates and installed applications

Settings > Windows Update

Why it matters

An administrator checks the current condition before deciding what action to take.

01

Observe

Read the update status and note whether Windows requests a restart. Open Update history to see recorded updates.

02

Locate

Open Apps > Installed apps. Find an application you recognize and inspect its available options.

03

Decide

Discuss why updates, restarts and uninstallations should be planned during a remote support session.

Checkpoint: report the update status and one installed application.

11

## Slide 12

Settings and Control Panel

Settings

Start > Settings

Search for a setting by name. Categories organize the modern configuration experience. Use Apps > Installed apps to browse software.

Control Panel

Start > search Control Panel

Switch View by between Category and Large icons. Categories group related tasks. Icon views expose individual applets.

Try both interfaces. A link may open a different Windows configuration window.

12

## Slide 13

Control Panel: a short discovery task

Control Panel > View by > Large icons

Why it matters

Recognizing familiar applets helps you follow support instructions that still refer to Control Panel.

01

Applications

Open Programs and Features. Locate an installed desktop program, if one appears. Close the window without uninstalling it.

02

Networking

Open Network and Sharing Center. Find the active connection and its connection details.

03

Power

Open Power Options. Identify the current plan or available controls. Options vary by device and configuration.

Checkpoint: describe one difference between Installed apps and Programs and Features.

13

## Slide 14

Administrative tools

A closer look at what Windows is doing

Ten-minute break first.
Leave the VM running.

14

## Slide 15

Windows Tools and Task Manager

Control Panel > Windows Tools

Why it matters

Windows Tools collects administrative utilities. Task Manager gives a quick view of running applications and resource activity.

01

Browse

Open Windows Tools. Find Computer Management and Services. We will use them shortly.

02

Open

Right-click Start inside the VM and choose Task Manager.

03

Inspect

Select Processes. Locate CPU and Memory columns. Observe the values before taking action.

Checkpoint: locate a running application and its resource use.

15

## Slide 16

Task Manager: a controlled observation

Task Manager > Processes and Performance

Why it matters

A process is a running instance of software. CPU and memory readings help describe current activity.

01

Observe

Open Notepad inside the VM, then locate it under Processes.

02

Compare

Open Performance and inspect CPU and Memory. Watch the readings change as you switch between applications.

03

Close

Close Notepad normally. Return to Processes and check whether its entry disappears.

Checkpoint: explain what changed and which tool showed it.

16

## Slide 17

Computer Management

Right-click Start > Computer Management

Why it matters

This console gathers several management tools in one window. The tree on the left selects the tool displayed in the main pane.

01

Accounts

Expand System Tools > Local Users and Groups > Users. Identify your normal account.

02

Storage

Select Storage > Disk Management. Locate the C: volume and its file system.

03

Services

Locate Services and Applications > Services. Notice that the same tool is also available separately.

Checkpoint: locate your user account and the C: volume.

17

## Slide 18

An account and a group

Account

A sign-in identity

Your account identifies you to Windows. Files and applications run in a user context. An administrator account can approve tasks that require elevation.

Group

A collection of accounts

Users and Administrators are examples. Windows can grant permissions to a group so its members receive that access.

In Computer Management, inspect your account’s Member Of tab. Leave it unchanged.

18

## Slide 19

Services: background work

Computer Management > Services and Applications > Services

Why it matters

A service performs work in the background. Status describes its current state. Startup type describes how Windows starts it.

01

Locate

Find Windows Update in the Services list. Read Status and Startup Type.

02

Inspect

Open its Properties. Read the description and the General tab, then choose Cancel.

03

Explain

A stopped service is not automatically a fault. Some services run only when Windows needs them.

Checkpoint: distinguish current status from startup type.

19

## Slide 20

A first look at NTFS

The file system that stores files and supports access permissions

Mini-lab: inspect a folder,
then add one explicit permission.

20

## Slide 21

NTFS and permissions

NTFS

New Technology File System

Windows uses NTFS to organize files on a volume. NTFS supports security information on individual files and folders. Confirm C: > Properties > General shows NTFS.

Permission entry

Who may do what

A principal is a user or group named in an entry. Read allows viewing content. Modify allows ordinary editing and deletion. Full control also includes permission management.

Proxmox supplies the virtual disk. Windows manages NTFS and access inside the VM.

21

## Slide 22

Mini-lab 1: a practice folder

File Explorer > This PC > Local Disk (C:)

Why it matters

We will use a new folder with no important data. Existing Windows and profile folders stay outside this exercise.

01

Create

As your normal administrator, create C:\NTFSFirstLook. If it already exists, use a fresh name such as NTFSFirstLook2.

02

Inspect

Right-click the new folder > Properties > Security > Advanced. Read the permission entries and the Inherited from column.

03

Record

Note one principal, its permission and whether that entry is inherited. Leave inheritance enabled.

Checkpoint: your practice folder exists and you can explain one permission entry.

22

## Slide 23

Mini-lab 2: your account as a principal

Advanced Security Settings > Add > Select a principal

Why it matters

An explicit entry names the account directly on this folder. Adding Read alone would not cancel broader access received through groups.

01

Select

Choose the local computer under Locations if needed. Enter your actual signed-in account name, then Check Names and OK.

02

Set

Choose Allow and Full control. Set Applies to: This folder, subfolders and files.

03

Save

Choose OK, then Apply. Keep all existing entries. If the same explicit entry already exists, inspect it instead of adding a duplicate.

Checkpoint: identify your own explicit entry in the permission list.

23

## Slide 24

Mini-lab 3: a simple verification

C:\NTFSFirstLook

Why it matters

Successful administration includes checking the result. A saved permissions dialog alone does not prove the intended access.

01

Create

Open Notepad and save a short sentence as notice.txt inside the practice folder.

02

Verify

Close and reopen the file. Add another sentence, save, then reopen to confirm the change.

03

Capture

Record the folder’s explicit account entry and the successful file test. Leave the file for the instructor to review.

This proves your account can work in the folder. It does not prove other users are blocked.

24

## Slide 25

Which tool would you choose?

01

A user cannot read the text comfortably.

02

You need the computer’s Windows edition and RAM.

03

You want to see which app is using memory.

04

You need to inspect the local user accounts.

05

You need to inspect who can access a folder.

Give the tool, where to open it, and what you would look for.

25

## Slide 26

Your first administration record

Before you finish, record the Windows edition, device name, RAM, free space on C: and IPv4 address.

One observation

Name a process or service you inspected and what you learned.

One completed task

Show your NTFSFirstLook permission entry and the saved notice.txt file.

Next lesson: group-based permissions and separate reader/editor tests.

26

## Slide 27

References: Windows interfaces

Exploring Windows Settings

https://support.microsoft.com/en-US/Windows/Experience/exploring-windows-settings

Find information about your Windows device

https://support.microsoft.com/en-au/windows/experience/find-information-about-your-windows-device

System configuration tools in Windows

https://support.microsoft.com/en-us/windows/experience/system-configuration-tools-in-windows

Windows Tools

https://learn.microsoft.com/en-us/windows/client-management/client-tools/administrative-tools-in-windows

Change screen resolution and layout

https://support.microsoft.com/en-us/windows/hardware/display-graphics/change-your-screen-resolution-and-layout-in-windows

Essential network settings and tasks

https://support.microsoft.com/en-us/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows

Microsoft sources accessed . GenAI artwork is conceptual. Screenshots are Microsoft examples.

27

## Slide 28

References: administration and NTFS

Task Manager and process performance

https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager

About Services

https://learn.microsoft.com/en-us/windows/win32/services/about-services

Install Windows Updates

https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/install-windows-updates

Uninstall or remove apps and programs

https://support.microsoft.com/en-gb/windows/uninstall-or-remove-apps-and-programs-in-windows-4b55f974-2cc6-2d2b-d092-5905080eaf98

NTFS overview

https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview

Access control overview

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control

Local accounts

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts

File permission definitions (icacls reference)

https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls

Microsoft sources accessed . GenAI artwork is conceptual. Screenshots are Microsoft examples.

28
