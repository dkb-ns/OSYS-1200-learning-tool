# Week3 Virtualization VMware Windows11 VM UPDATED

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Virtualization & Your First Windows 11 VM

Today’s goal: understand virtualization, then create and install a Windows 11 VM in VMware.

## Slide 2

Today’s class plan

First hour: concepts + demo • Second hour: build and install the VM

1. Virtualization video
What is virtualization and why do IT people use it?
Virtualization Explained

2. Hypervisors
Type 1 vs Type 2 — where does VMware Workstation fit?

3. VMware basics
Interface, VM files, controls and keyboard shortcuts.

4. Build + install
Download Windows 11 ISO, create VM, install Windows 11, then snapshot.

Key idea: a VM lets us practice Windows installation safely on a software-defined computer.

## Slide 3

Virtualization primer video

Use the video to build shared vocabulary

Video: “Virtualization Explained”

Watch for these words:

Virtual machine

Host

Guest

Hypervisor

Isolation

Resources

After the video, we answer one practical question:

“How can one physical computer behave like several separate computers?”

Then we will use VMware Workstation to create one of those software-defined computers.

## Slide 4

Virtualization in one sentence

A VM is a computer built in software

Virtualization lets one physical computer run one or more separate computers in software.

Why this matters in
• Install Windows without risking the host PC
• Break, fix and rebuild safely
• Practice administration on a controlled machine
• Repeat the same lab setup for every student

## Slide 5

Physical PC vs virtual PC

Same ideas, different form

Physical computer | Virtual computer

CPU | Virtual CPU / cores

RAM | Virtual memory

SSD / HDD | Virtual disk file

Network adapter | Virtual network adapter

BIOS / UEFI | Virtual firmware

TPM | Virtual TPM

Teaching question: does Windows know these parts are virtual, or does it simply see “hardware”?

## Slide 6

Four words we need

Keep the vocabulary simple

Host
The physical computer running VMware.

Guest VM
The Windows 11 installed inside VMware is the guest VM.

Virtual machine
The software-defined computer.

Hypervisor
The software that provides and manages virtual hardware.

Today: the lab computer is the host. VMware Workstation is the hypervisor. Windows 11 will run inside the guest VM.

## Slide 7

Two common hypervisor models

Where is the hypervisor sitting?

Type 1 — Bare-metal

Virtual Machines

Hypervisor

Physical Hardware

Runs directly on server hardware. Examples: Proxmox VE, VMware ESXi.

Type 2 — Hosted

Virtual Machines

VMware Workstation

Windows Host OS

Physical Hardware

Runs as an application on a desktop/laptop OS. This is what we use today.

We are not covering nested virtualization today.

## Slide 8

VMware Workstation: what students need today

Create it • configure it • boot it

What we will use
• VM Library
• Create New Virtual Machine
• VM Settings
• Power On / Shut Down Guest
• CD/DVD ISO attachment
• Snapshot Manager

What we will save for later
• Clones
• Shared folders
• Detailed NAT vs bridged networking
• Advanced performance tuning
• Complex recovery scenarios

Today you need to know how to create the VM, control it, install Windows, and save a clean checkpoint.

## Slide 9

VMware controls and keyboard shortcuts

Small shortcuts prevent big frustration

Action | Shortcut / control | Why it matters

Release mouse/keyboard from VM | Ctrl + Alt | Gets you back to the host desktop

Send Ctrl+Alt+Del to VM | VM menu / toolbar option | The host may capture normal Ctrl+Alt+Del

Full screen / exit full screen | Toolbar / VMware menu | Useful after VMware Tools is installed

Power controls | Power on, shut down guest, suspend | Use shut down guest when possible

Removable media | CD/DVD ISO connect/disconnect | Controls whether VM boots from ISO

Class habit: if your mouse feels “stuck” inside the VM, press Ctrl + Alt.

## Slide 10

A VM still needs resources

Plan before clicking Next

vCPU
How many processor cores?

RAM
How much memory will the VM use?

Virtual disk
How much storage and where will the files live?

Network
How will the VM connect? Start simple today.

Firmware / TPM
Windows 11 expects UEFI/Secure Boot and TPM 2.0.

ISO
What installation media will it boot from?

Important: virtual resources ultimately come from the physical host. Do not give one VM everything.

## Slide 11

What is an ISO?

Installation media as a file

ISO image
A digital copy of installation media. Instead of inserting a DVD, we attach the ISO file to the virtual DVD drive.

Today’s rule
Download the Windows 11 ISO. Do not run setup on the host PC. Attach the ISO to the VM.

## Slide 12

Our Windows 11 VM build plan

Suggested classroom settings

Setting | Classroom choice

Guest OS | Windows 11 x64

CPU | 2 vCPU / cores

RAM | 4 GB minimum; 8 GB if host has enough

Disk | 64–80 GB virtual disk; growable/thin if available

Firmware | UEFI + Secure Boot

TPM | Virtual TPM if required by VMware/Windows setup

Network | Default/NAT today

## Slide 13

Step 1 — Download the Windows 11 ISO

Use Microsoft’s official download page

Where to go
• Microsoft Download Windows 11 page
• Select: Download Windows 11 Disk Image (ISO) for x64 devices
• Choose Windows 11, English, 64-bit

What not to do
• Do not run Windows Setup on the host
• Do not overwrite the lab PC
• Do not move the ISO while VMware is using it

For today’s class, you will be asked to download the Win 11 Education ISO from the provided ISO from USB flash drive

## Slide 14

Step 2 — Create the VM in VMware

Name it clearly and choose Windows 11

Wizard steps
• Open VMware Workstation Pro
• Set the default save location for your VM under D:\<first name>
• Create a New Virtual Machine
• Choose the Windows 11 ISO when asked, or select “I will install later”
• Select Microsoft Windows → Windows 11 x64
• Name the VM: LAB-WIN11

Naming matters
Good VM names help you find the right machine later and avoid overwriting another lab.

Screenshot slot
Instructor will show the real VMware wizard screenshots as we work through the steps.

## Slide 15

Step 2 — Create the VM in VMware

Go to EDIT / PREFERENCE and set the save location to D:\your name

## Slide 16

Step 2 — Create the VM in VMware

## Slide 17

Step 2 — Create the VM in VMware

## Slide 18

Step 2 — Create the VM in VMware

## Slide 19

Step 2 — Create the VM in VMware

## Slide 20

Step 2 — Create the VM in VMware

Generate a password for the TPM.  This is mandatory

## Slide 21

Step 2 — Create the VM in VMware

## Slide 22

Step 3 — Configure virtual hardware

Give Windows enough, but not everything

Processors
2 cores

Memory
8 GB

Disk
64–80 GB

Network
Default/NAT

Firmware
UEFI / Secure Boot

TPM
Virtual TPM if prompted

This is the same inventory thinking from last class — but now we are assigning the hardware ourselves.

## Slide 23

Step 2 — Create the VM in VMware

## Slide 24

Step 2 — Create the VM in VMware

## Slide 25

Step 2 — Create the VM in VMware

## Slide 26

Step 2 — Create the VM in VMware

## Slide 27

Step 2 — Create the VM in VMware

## Slide 28

Step 2 — Create the VM in VMware

## Slide 29

Step 2 — Create the VM in VMware

## Slide 30

Step 2 — Create the VM in VMware

## Slide 31

Step 2 — Create the VM in VMware

## Slide 32

Step 2 — Create the VM in VMware

## Slide 33

Step 2 — Create the VM in VMware

## Slide 34

Step 2 — Create the VM in VMware

## Slide 35

Step 2 — Create the VM in VMware

## Slide 36

Step 2 — Create the VM in VMware

## Slide 37

Step 2 — Create the VM in VMware

## Slide 38

Step 2 — Create the VM in VMware

## Slide 39

Step 2 — Create the VM in VMware

Suspend the VM and resume next class

## Slide 40

Step 4 — Install Windows 11 today

Goal: complete the VM while we are in the lab

Installation flow
• Power on the VM
• Boot from the Windows 11 ISO
• Choose language/keyboard settings
• Select the Windows edition if prompted
• Install to the virtual disk
• Complete the first setup screens

Keep it simple today
• Use the class settings provided
• Do not customize networking yet
• Do not use the host PC for Windows setup
• Ask before changing advanced settings
• Document any error message

Because Friday is remote, today is the best window to get everyone’s VM created and Windows installed.

## Slide 41

Snapshots: save a checkpoint

A safe “return point” before the next change

What a snapshot does
• Captures the VM state at a point in time
• Lets you roll back after a mistake or bad change
• Useful before risky labs, updates, driver changes or testing
• Not a replacement for proper backup

Today’s snapshot name: Clean-Windows-11-Base

Create it after Windows is installed and the VM is in a clean, working state.

## Slide 42

Before leaving today

Show the instructor your progress

☐

VMware Workstation opens

☐

Windows 11 ISO is available

☐

VM is created and named correctly

☐

CPU/RAM/disk settings are reasonable

☐

VM boots from ISO

☐

Windows 11 installation started or completed

☐

First snapshot created: Clean-Windows-11-Base

Support habit: document VM settings now so you know what you built later.

## Slide 43

Friday remote bridge

What we can do remotely after today

Friday focus
• Review virtualization vocabulary
• Discuss common install problems
• Interpret VMware screenshots/errors
• Prepare for Windows installation configuration and tools

No lab dependency
• Friday does not require access to the lab VMware machines
• Students can still explain the process
• We can use screenshots and discussion
• Next Wednesday can continue hands-on if needed

Today is the hands-on build day. Friday is the theory, reflection and troubleshooting bridge.

## Slide 44

Sources / references

Used to support today’s lesson

1. PowerCert Animated Videos. “Virtualization Explained.” YouTube, https://www.youtube.com/watch?v=UBVVq-xz5i0

2. Microsoft. Download Windows 11, https://www.microsoft.com/software-download/windows11

3. Microsoft Support. Windows 11 system requirements and compatibility, https://support.microsoft.com/windows

4. Broadcom / VMware. VMware Workstation Pro documentation and support, https://techdocs.broadcom.com

5. Broadcom Knowledge Base. Download and license VMware Desktop Hypervisor products, Article 368667.

AI notice: slides and visuals were drafted with generative AI and reviewed/curated by the instructor.
