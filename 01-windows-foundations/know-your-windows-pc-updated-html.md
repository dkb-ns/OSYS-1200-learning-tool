# Week2 Know Your Windows PC  UPDATED

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Know Your Windows PC

**Focus:** Windows version, hardware, installed components, activation, updates, and basic security information.

Wednesday,  • Approx. 2 hours • In person

**AI Use Notice:** This learning resource was developed with assistance from generative AI and reviewed/curated by the instructor. Course outcomes, assessment expectations, and instructor direction remain authoritative.

## Learning goals

**1.** Identify the Windows edition, version, build, and system type.

**2.** Locate core hardware information such as CPU, RAM, storage, graphics, and network adapter.

**3.** Use common Windows tools: Settings, winver, msinfo32, Task Manager, Device Manager, Activation, Windows Update, and Windows Security.

**4.** Produce a short system-audit note with evidence and a recommendation.

## Opening scenario

### Someone hands you this computer…

**“You are now responsible for supporting this PC.”**

Before changing anything, what would you want to know?

* What Windows version and edition is installed?
* What hardware is inside?
* What devices/components does Windows see?
* Are there obvious driver problems?
* Is Windows activated and up to date?
* Is there basic security readiness information such as TPM or Secure Boot?

## Hardware primer video

### 17-minute computer hardware primer

Watch the instructor-provided video. Listen for these core components:

* CPU
* RAM
* Storage
* GPU
* Motherboard / firmware
* Network adapter

**Bridge question:** How does Windows know what hardware is inside the computer?

## After the video: what did you notice?

### CPU

Runs instructions.

### RAM

Short-term working memory.

### Storage

Long-term data and operating system storage.

### GPU

Graphics/video processing.

### Firmware

Starts the machine before Windows.

### Network adapter

Connects the PC to the network.

**Teaching point:** hardware is physical, but Windows gives us tools to identify and manage it.

## Check 1: What Windows am I running?

### Settings path

**Settings → System → About**

### Quick command

**Win + R → winver**

Find and record the **edition, version, OS build, system type, and device name**.

## Version vs. edition vs. build

| Term | Simple meaning |
| --- | --- |
| **Edition** | The Windows feature set, such as Home, Pro, Education, or Enterprise. |
| **Version** | The Windows release installed. |
| **Build** | The specific update/build level installed on that computer. |

**Simple rule:** edition tells you what capabilities exist; version/build tells you what release/update level is installed.

## Windows 11 editions: choose by use case

The **edition** controls which Windows features and management options are available. Different editions are designed for different types of users and devices.

### Home

Consumer and home devices. Provides the standard Windows experience, but with fewer business-management features.

### Pro

Common on small-business and technician systems. Adds administrative features such as BitLocker, Hyper-V, Remote Desktop host, and policy tools.

### Education / Enterprise

Designed for managed school or organizational devices. Includes more advanced security, deployment, and management capabilities.

### Specialty editions

**Pro for Workstations** supports high-end workstation hardware. **IoT Enterprise** is designed for fixed-purpose devices such as kiosks, POS systems, and industrial equipment.

**Intro-course focus:** compare Home vs. Pro/Education/Enterprise. Ask: what management features do we gain, and does the device actually need them?

### Quick discussion

Which edition would you expect on a home laptop?

Which edition would make sense on a small-business laptop?

Which edition would you expect on a school-managed lab PC?

## Check 2: System Information

### Open msinfo32

**Win + R → msinfo32**

Find the following:

* System Manufacturer and System Model
* Processor and Installed Physical Memory
* BIOS Version/Date and BIOS Mode
* Secure Boot State
* Windows directory, locale, and system name

## Check 3: Task Manager Performance

Open **Ctrl + Shift + Esc → Performance**.

### CPU

Name, speed, cores.

### Memory

Installed and in use.

### Disk

Storage activity.

### Wi‑Fi/Ethernet

Network activity.

### GPU

Graphics adapter.

Question: how much RAM is installed, and how much is currently being used?

## Check 4: Device Manager

Device Manager answers: **“What hardware has Windows detected, and are there obvious driver/device issues?”**

* Display adapters
* Disk drives
* Network adapters
* Sound, video and game controllers
* Bluetooth and USB controllers
* Storage controllers

**Safety:** expand categories and inspect devices, but do not uninstall or disable anything during this activity.

## Warning signs

### Yellow warning icon

Possible device or driver problem.

### Disabled device

Device exists but is not currently enabled.

### Unknown device

Windows detected hardware but cannot identify or configure it properly.

**Support habit:** warning signs do not tell the whole story. They tell you where to investigate first.

## Check 5: Activation

Open **Settings → System → Activation**.

* Check the activation state.
* Confirm the installed edition.
* Record evidence before assuming the problem is hardware or software.

## Check 6: Windows Update

Open **Settings → Windows Update**.

* Current update status
* Update history
* Optional updates
* Driver updates
* Restart pending?

### Quick scenario

“My computer started acting strange yesterday.”

Why might Update History be useful?

## Check 7: Basic security information

### Windows Security

Check overall device security status and protection areas.

### Secure Boot

Helps prevent unauthorized software from loading before Windows.

### TPM

Hardware security component used to protect keys and support security features.

Quick checks: **Windows Security → Device Security**, **msinfo32 → Secure Boot State**, and **tpm.msc**.

## Instructor demo: inventory one PC

1. winver
2. Settings → System → About
3. msinfo32
4. Task Manager → Performance
5. Device Manager
6. Activation + Windows Update
7. Windows Security

Model the thinking out loud: **“What did I check? What did I find? What would I recommend?”**

## Hands-on activity: Windows PC System Audit

### Task

Complete the inventory for your lab PC. Do not change major settings.

| Item | What did you find? |
| --- | --- |
| Computer name / model |  |
| Windows edition / version / build |  |
| CPU / RAM / storage |  |
| Graphics / network adapter |  |
| BIOS mode / Secure Boot / TPM |  |
| Activation / update status |  |

## Technician challenge

### Imagine this PC is being assigned to a new employee.

Is there anything that concerns you?

Is there anything you would update or investigate?

What information would you record in the support ticket?

**Report back:** one finding, one concern, one recommendation.

## Wrap-up and Friday bridge

**Core idea:** before you troubleshoot or change a Windows computer, find out what you are actually working with.

Today you checked Windows version/edition/build, identified hardware and installed devices, and checked activation, updates, and basic security information.

**Friday remote:** Windows administration tools. **Next Wednesday:** admin-tool scavenger hunt and support documentation activity.

