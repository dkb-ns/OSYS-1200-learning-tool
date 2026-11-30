# Week2 Know Your Windows PC

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Know Your Windows PC

Windows version • hardware • installed components • activation • updates

Today: learn how to identify exactly what you are working with before you troubleshoot or change a Windows computer.

Class 2 • Sept. 16, 2026 • 2 hours

## Slide 2

Someone hands you this computer…

“You are now responsible for supporting this PC.”

What would you want to know before changing anything?

Windows version and edition
Processor, RAM, storage and graphics
Installed devices and driver problems
Activation and update status
Basic security readiness

## Slide 3

Hardware primer video

Play the 13-minute computer hardware primer video.

Listen for the core components: CPU, RAM, storage, GPU, motherboard/firmware and network adapter.
After the video, we will use Windows tools to find those same components inside the operating system.

Bridge question: “How does Windows know what hardware is inside the computer?”

## Slide 4

After the video: what did you notice?

CPU

Runs instructions

RAM

Short-term working memory

Storage

Long-term data and OS

GPU

Graphics/video processing

Firmware

Starts the machine before Windows

Network adapter

Connects the PC to the network

Teaching point: hardware is physical, but Windows gives us tools to identify and manage it.

## Slide 5

First check: what Windows am I running?

Settings path

Settings → System → About

Quick command

Win + R → winver

Find these items:

Edition
Version
OS build
System type
Device name

Activity: students check their own PC and record what they find.

## Slide 6

Version vs edition vs build

Edition

The feature set: Home, Pro, Education or Enterprise.

Version

The Windows release installed, such as a feature release.

Build

The specific update/build level installed on that computer.

Simple rule: edition tells you what capabilities exist; version/build tells you what release/update level is installed.

## Slide 7

Windows 11 editions: choose by use case

The edition controls which Windows features and management options are available.

Home
Consumer/home devices. Basic Windows experience; fewer business-management features.

Pro
Small business and technician use. Adds admin features such as BitLocker, Hyper-V, Remote Desktop host and policy tools.

Education / Enterprise
Managed school or organization devices. More advanced security, deployment and management options.

Specialty editions
Pro for Workstations supports high-end workstation hardware. IoT Enterprise supports fixed-purpose devices such as kiosks, POS and industrial systems.

Intro-course focus: compare Home vs Pro/Education/Enterprise. Ask: what management features do we gain, and does the device need them?

Quick discussion: Which edition would you expect on a home laptop, a small-business laptop, and a school-managed lab PC?

## Slide 8

System Information: msinfo32

Win + R → msinfo32

System Manufacturer and System Model
Processor and Installed Physical Memory
BIOS Version/Date and BIOS Mode
Secure Boot State
Windows directory, locale and system name

One command gives an administrator a huge system inventory.

## Slide 9

Task Manager is more than “End Task”

Ctrl + Shift + Esc → Performance

CPU

Name, speed, cores

Memory

Installed and in use

Disk

Storage activity

Wi‑Fi/Ethernet

Network activity

GPU

Graphics adapter

Question: how much RAM is installed, and how much is currently being used?

## Slide 10

Device Manager: what hardware does Windows see?

Display adapters
Disk drives
Network adapters
Sound, video and game controllers
Bluetooth and USB controllers
Storage controllers

Device Manager answers: “What hardware has Windows detected, and are there obvious driver/device issues?”

Demo: open Device Manager and expand a few categories. Do not uninstall or disable anything.

## Slide 11

Look for warning signs

Yellow warning icon

Possible device or driver problem.

Disabled device

Device exists but is not currently enabled.

Unknown device

Windows detected hardware but cannot identify/configure it properly.

Support habit: warning signs do not tell the whole story. They tell you where to investigate first.

## Slide 12

Is Windows activated?

Settings → System → Activation

Check the activation state.
Confirm the installed edition.
Record evidence before assuming the problem is hardware or software.

Keep licensing theory light today: the practical support question is “Is this installation activated, and what edition is it?”

## Slide 13

Is Windows up to date?

Settings → Windows Update

Current update status
Update history
Optional updates
Driver updates
Restart pending?

Scenario: “My computer started acting strange yesterday.” Why might Update History be useful?

## Slide 14

Basic security information

Windows Security

Check overall device security status and protection areas.

Secure Boot

Helps prevent unauthorized software from loading before Windows.

TPM

Hardware security component used to protect keys and support security features.

Quick checks: Windows Security → Device Security • msinfo32 → Secure Boot State • tpm.msc

## Slide 15

Instructor demo: inventory one PC

1. winver

2. Settings → About

3. msinfo32

4. Task Manager → Performance

5. Device Manager

6. Activation + Windows Update

7. Windows Security

Think out loud: “What did I check? What did I find? What would I recommend?”

## Slide 16

Student hands-on: Windows PC system audit

Complete the inventory for your lab PC. Do not change major settings.

Item

What did you find?

Computer name / model

Windows edition / version / build

CPU / RAM / storage

Graphics / network adapter

BIOS mode / Secure Boot / TPM

Activation / update status

## Slide 17

Technician challenge

Imagine this PC is being assigned to a new employee.

Is there anything that concerns you?
Is there anything you would update or investigate?
What information would you record in the support ticket?

Report back: one finding, one concern, one recommendation.

## Slide 18

Wrap-up and Friday bridge

Today’s core idea:

Before you troubleshoot or change a Windows computer, find out what you are actually working with.

You checked Windows version/edition/build.
You identified hardware and installed devices.
You checked activation, updates and basic security information.

Friday remote: Windows administration tools. Next Wednesday: Installing Windows 11 in VMWare
