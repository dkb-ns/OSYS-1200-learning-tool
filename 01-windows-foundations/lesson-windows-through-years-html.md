# Week1 Lesson Windows Through Years

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

Powered by copilot

# What is an Operating System?

Today we move from simply **using Windows** to beginning to understand how Windows is **managed, monitored, secured, and supported**.

**Today's big question:**
What is actually happening underneath the Windows desktop?

## Learning goals

* Explain what an operating system does.
* Identify the major resources Windows manages.
* Describe the difference between a Windows user and a Windows administrator.
* Locate basic information about a Windows computer.
* Recognize several important Windows administrative tools.

## 1. What is an operating system?

An **operating system (OS)** is the software layer that manages the computer's hardware resources and provides services to users and applications.

User→ Applications→ Operating System→ Hardware

**Example:** When Microsoft Word saves a document, Word does not directly control the SSD. Windows handles the storage operation and manages access to the file system.

**Teams chat:**
Name one operating system other than Windows.

## 2. What does Windows manage?

**Processor**
Schedules processes and CPU time.

**Memory**
Allocates RAM to running programs.

**Storage**
Manages disks, volumes, files, and folders.

**Devices**
Works with hardware through drivers.

**Networking**
Provides network communication.

**Users**
Handles accounts and authentication.

**Security**
Controls access and permissions.

**Services**
Runs background system functions.

**Think about it:**
If several programs all want CPU time and memory at the same time, who decides how those resources are allocated?

## 3. User vs. administrator

Most people know how to **use** Windows. This course is about learning how to **administer** Windows.

| Typical Windows user | Windows administrator |
| --- | --- |
| Opens files | Manages file permissions |
| Logs in | Manages users and groups |
| Uses applications | Installs and configures applications |
| Saves files | Manages disks and volumes |
| Connects to a network | Troubleshoots network configuration |
| Notices the PC is slow | Investigates CPU, memory, disk, and network usage |
| Sees an error | Investigates logs |
| Uses Windows Update | Manages updates and security |

**Key idea:**
This course is about moving from the **left side of the table** to the **right side**.

## 4. Windows through the years — live browser tour

Before we explore Windows 11, we are going to take a quick trip through several generations of Windows. The goal is **not** to memorize release dates or Windows history. Instead, watch how the interface changes while many core operating-system ideas remain familiar.

**Big idea:**
The Windows interface has changed dramatically, but the operating system still has to manage applications, hardware, memory, storage, users, networking, and security.

### One browser simulator for most of the tour

**Win7 Simu** includes themes inspired by Windows 3.1, 95, 98, 2000, XP, Vista, 7, 8/8.1, 10, and 11. During the live class, open the simulator and use its **Personalize** options to move through the different Windows eras.

[**Launch Win7 Simu**](https://win7simu.visnalize.com/)   |   [View available themes](https://visnalize.com/win7simu/themes)

Note: Win7 Simu is a third-party educational/nostalgia simulator, not Microsoft Windows itself. Theme availability may vary and some optional themes/features may require premium access.

| Windows generation | What to notice during the demo | Browser option |
| --- | --- | --- |
| **Windows 3.1** 1992 | Program Manager instead of a Start menu, application groups, Control Panel, very different desktop organization. | [PCjs Windows 3.1](https://www.pcjs.org/software/pcx86/sys/windows/3.10/) [Win7 Simu theme](https://win7simu.visnalize.com/) |
| **Windows 95** 1995 | The arrival of the Start button and taskbar. Compare this layout with Windows 11. | [PCjs Windows 95](https://www.pcjs.org/software/pcx86/sys/windows/win95/4.00.950/debugger/) [Win7 Simu theme](https://win7simu.visnalize.com/) |
| **Windows 98** 1998 | Desktop, Start menu, taskbar, Internet integration, Control Panel, and the familiar late-1990s Windows experience. | [Desktop98](https://www.desktop98.com/) [Win7 Simu theme](https://win7simu.visnalize.com/) |
| **Windows 2000** 2000 | A more business-oriented Windows look. Notice the classic administrative style and the move toward the NT-based Windows family used today. | [Win7 Simu — Windows 2000 theme](https://win7simu.visnalize.com/) |
| **Windows XP** 2001 | The redesigned Start menu, Control Panel categories, user switching, and an interface many current administration concepts still resemble. | [Win7 Simu — Windows XP theme](https://win7simu.visnalize.com/) |
| **Windows Vista** 2007 | Aero interface, Start search, stronger security prompts such as UAC, and changes that carried into Windows 7. | [Win7 Simu — Windows Vista theme](https://win7simu.visnalize.com/) |
| **Windows 7** 2009 | Refined taskbar, Aero desktop, familiar Control Panel and administrative tools. Compare Computer Management with modern Windows. | [Win7 Simu — Windows 7](https://win7simu.visnalize.com/) |
| **Windows 8 / 8.1** 2012–2013 | The touch-focused Start screen and major interface shift. Ask why Microsoft may have designed Windows this way. | [Win7 Simu — Windows 8/8.1 theme](https://win7simu.visnalize.com/) |
| **Windows 10** 2015 | The Start menu returns and the modern Settings app becomes increasingly important alongside Control Panel. | [Win7 Simu — Windows 10 theme](https://win7simu.visnalize.com/) |
| **Windows 11** | Modern Settings-first interface, centered Start menu, and current Windows administration — while many older management tools still remain underneath. | **Your real Windows 11 computer** |

**Teams chat:**
Looking across these versions, what Windows ideas have survived for decades? What changed the most?

**Things to compare as we move through the versions:**

* How applications are launched
* Desktop, Start menu / Start screen, and taskbar
* Files and folders
* Control Panel versus Settings
* User accounts and security
* Device and system management
* How much of today's Windows still looks familiar underneath the newer interface

**Important:** Browser simulators are useful for comparing interfaces, but they are not full Windows installations. We will use real Windows systems and virtual machines when we need to practise actual administration.

**Transition to Windows 11:**
After the historical tour, return to your own Windows 11 computer. The question now becomes: *where did all of these administrative ideas end up in modern Windows?*

## 5. Live exploration: your own Windows computer

**Try it now:**
Open **Settings → System → About**.

Find the following:

* Device name
* Processor
* Installed RAM
* System type
* Windows edition
* Windows version

**Teams chat:**
How much RAM is installed in your computer?

## 6. Task Manager

Press **Ctrl + Shift + Esc** to open Task Manager.

Explore:

* **Processes** — which applications are running?
* **CPU** — how busy is the processor?
* **Memory** — how much RAM is in use?
* **Disk** — how active is storage?
* **Network** — is the system sending or receiving data?

**Try it:**
Click the **Memory** column. Which application is currently using the most memory?

## 7. The Windows administrator toolbox

Open **Computer Management**. You are not expected to understand all of these tools today. The goal is simply to see what is available.

**Event Viewer**
View system, application, and security events.

**Local Users and Groups**
Manage local accounts and groups.

**Device Manager**
View and manage installed hardware.

**Disk Management**
Manage disks, partitions, and volumes.

**Services**
View and manage background services.

**Task Manager**
Monitor running processes and system resources.

**Don't worry:**
You are not expected to know how to use all of these tools yet. We will return to them throughout the semester.

## 8. Practice activity

### Windows System Inventory

Complete the **Windows System Inventory** practice activity . You will identify key information about your own Windows system and explore one administrative tool you have not used before.

## 9. Resources

Required reference

### Microsoft Support — System configuration tools in Windows

Use this page as a reference for Settings, Task Manager, Computer Management, Event Viewer, System Information, and other built-in Windows tools.

[Open Microsoft Support](https://support.microsoft.com/en-us/windows/experience/system-configuration-tools-in-windows)

Recommended

### Microsoft Learn — Windows 11 overview for administrators

A current administrator-oriented overview of Windows 11, including security, deployment, servicing, apps, and device management.

[Open Microsoft Learn](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-overview)

Live class demo

### Win7 Simu — Windows versions through the years

The main browser simulator for our historical tour. Its available themes include Windows 3.1, 95, 98, 2000, XP, Vista, 7, 8/8.1, 10, and 11.

[Launch Win7 Simu](https://win7simu.visnalize.com/)   |   [View theme list](https://visnalize.com/win7simu/themes)

Authentic classic emulation

### PCjs — Windows 3.1 and Windows 95

PCjs emulates classic PC hardware in the browser and can boot historical Windows environments. Use it when you want something closer to the original system rather than only a visual recreation.

[Windows 3.1 on PCjs](https://www.pcjs.org/software/pcx86/sys/windows/3.10/)
[Windows 95 on PCjs](https://www.pcjs.org/software/pcx86/sys/windows/win95/4.00.950/debugger/)

Live class demo

### Desktop98 — Windows 98-style browser experience

A quick, highly visual way to demonstrate the late-1990s Windows desktop during a screen share.

[Launch Desktop98](https://www.desktop98.com/)

Optional video

### Techquickie — What is an Operating System as Fast As Possible

A short background video explaining the basic role of an operating system.

[Watch on YouTube](https://www.youtube.com/watch?v=pVzRTmdd9j0)

## 10. Before you leave

**You should now be able to answer:**

* What is an operating system?
* What resources does Windows manage?
* What is the difference between using Windows and administering Windows?
* Where can you find basic information about a Windows computer?
* What are Task Manager and Computer Management used for?

