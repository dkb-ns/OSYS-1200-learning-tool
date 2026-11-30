# Week3 Virtualization VMware  FINAL

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Virtualization & Your First Windows 11 VM

**Today’s goal:** understand virtualization, then create and install a Windows 11 VM in VMware.

First hour: concepts + demo • Second hour: build and install the VM

**AI Use Notice:** This learning resource was developed with assistance from generative AI and reviewed/curated by the instructor.

## Today’s class plan

### 1. Virtualization video

What is virtualization and why do IT people use it?

### 2. Hypervisors

Type 1 vs. Type 2 — where does VMware Workstation fit?

### 3. VMware basics

Interface, VM files, controls and keyboard shortcuts.

### 4. Build + install

Get the Windows 11 ISO, create the VM, install Windows 11, then create a snapshot.

**Key idea:** a VM lets us practice Windows installation safely on a software-defined computer.

## Virtualization primer video

**Video:** “Virtualization Explained”

[Open the Virtualization Explained video](https://www.youtube.com/watch?v=UBVVq-xz5i0&list=PLooR_uJ4sr-8PQDQWXui2ZvkmI8c62bsw)

Watch for: **virtual machine, host, guest, hypervisor, isolation, resources**.

**After the video:** How can one physical computer behave like several separate computers?

## Virtualization in one sentence

**A VM is a computer built in software.** Virtualization lets one physical computer run one or more separate computers in software.

Install Windows without risking the host PC.

Break, fix and rebuild safely.

Practice administration on a controlled machine.

Repeat the same lab setup for every student.

## Physical PC vs. virtual PC

| Physical computer | Virtual computer |
| --- | --- |
| CPU | Virtual CPU / cores |
| RAM | Virtual memory |
| SSD / HDD | Virtual disk file |
| Network adapter | Virtual network adapter |
| BIOS / UEFI | Virtual firmware |
| TPM | Virtual TPM |

Does Windows know these parts are virtual, or does it simply see “hardware”?

## Four words we need

### Host

The physical computer running VMware.

### Guest VM

The Windows 11 installed inside VMware is the guest VM.

### Virtual machine

The software-defined computer.

### Hypervisor

The software that provides and manages virtual hardware.

Today: the lab computer is the **host**. VMware Workstation is the **hypervisor**. Windows 11 will run inside the **guest VM**.

## Two common hypervisor models

| Type 1 — Bare-metal | Type 2 — Hosted |
| --- | --- |
| Runs directly on server hardware. | Runs as an application on a desktop/laptop operating system. |
| Examples: **Proxmox VE, VMware ESXi**. | Today: **VMware Workstation**. |
| Hardware → Hypervisor → VMs | Hardware → Windows host → VMware Workstation → VMs |

We are **not** covering nested virtualization today.

## VMware Workstation: what students need today

### What we will use

* VM Library
* Create New Virtual Machine
* VM Settings
* Power On / Shut Down Guest
* CD/DVD ISO attachment
* Snapshot Manager

### Save for later

* Clones
* Shared folders
* Detailed NAT vs. bridged networking
* Advanced performance tuning
* Complex recovery scenarios

## VMware controls and keyboard shortcuts

| Action | Shortcut / control | Why it matters |
| --- | --- | --- |
| Release mouse/keyboard from VM | Ctrl + Alt | Gets you back to the host desktop. |
| Send Ctrl+Alt+Del to VM | VM menu / toolbar option | The host may capture normal Ctrl+Alt+Del. |
| Full screen / exit full screen | Toolbar / VMware menu | Useful after VMware Tools is installed. |
| Power controls | Power on, shut down guest, suspend | Use Shut Down Guest when possible. |
| Removable media | CD/DVD ISO connect/disconnect | Controls whether the VM boots from ISO. |

**Class habit:** if your mouse feels “stuck” inside the VM, press Ctrl + Alt.

## A VM still needs resources

### vCPU

How many processor cores?

### RAM

How much memory will the VM use?

### Virtual disk

How much storage and where will the files live?

### Network

How will the VM connect? Start simple today.

### Firmware / TPM

Windows 11 expects UEFI/Secure Boot and TPM 2.0.

### ISO

What installation media will the VM boot from?

**Important:** virtual resources ultimately come from the physical host. Do not give one VM everything.

## What is an ISO?

**ISO image = installation media as a file.** Instead of inserting a DVD, we attach the ISO file to the virtual DVD drive.

Do not run Windows Setup on the host PC. Attach the ISO to the VM.

## Our Windows 11 VM build plan

| Setting | Classroom choice |
| --- | --- |
| Guest OS | Windows 11 x64 |
| CPU | 2 vCPU / cores |
| RAM | 4 GB minimum; we will configure 8 GB where the host has enough |
| Disk | 64–80 GB virtual disk |
| Firmware | UEFI + Secure Boot |
| TPM | Virtual TPM as required by the Windows 11 VMware setup |
| Network | Default / NAT today |

## Step 1 — Get the Windows 11 ISO

For normal downloads, use Microsoft’s official **Download Windows 11** page and select the x64 ISO.

**For today’s class:** use the Windows 11 Education ISO provided by the instructor on the USB flash drive.

* Do not run Windows Setup on the host.
* Do not overwrite the lab PC.
* Do not move the ISO while VMware is using it.

## Step 2 — Create the VM in VMware

1. Open **VMware Workstation Pro**.
2. Set the default save location under D:\<first name>.
3. Choose **Create a New Virtual Machine**.
4. Choose **Typical (recommended)**.
5. Select the Windows 11 ISO when asked.
6. Name the VM LAB-WIN11.
7. Generate the password required for the virtual TPM when prompted.

VMware Workstation — Edit → Preferences → set the default VM save location to D:\your name.

VMware Workstation home screen — choose Create a New Virtual Machine.

New Virtual Machine Wizard — choose Typical (recommended).

Guest Operating System Installation — browse to and select the Windows 11 ISO.

Name the virtual machine LAB-WIN11 and verify its D: drive location.

Encryption Information — generate the password required to support the virtual TPM.

Specify Disk Capacity — 64 GB virtual disk; store the virtual disk as a single file.

## Step 3 — Configure virtual hardware

| Virtual hardware | Class setting |
| --- | --- |
| Processors | 2 cores |
| Memory | 8 GB |
| Disk | 64–80 GB |
| Network | Default / NAT |
| Firmware | UEFI / Secure Boot |
| TPM | Virtual TPM if prompted |

This is the same inventory thinking from last class — but now **we are assigning the hardware ourselves**.

Ready to Create Virtual Machine — choose Customize Hardware before finishing.

Virtual hardware — increase memory to 8192 MB (8 GB).

Review the VM summary and click Finish.

## Boot from the Windows 11 ISO

**Important:** when you see Press any key to boot from CD or DVD..., click inside the black VM window first, then press a key.

Click inside the black VM window, then press any key to boot from the virtual CD/DVD.

UEFI Boot Manager — the virtual SATA CD-ROM drive is available if you need to select it manually.

If you miss the boot prompt, restart the VM and try again.

## Step 4 — Install Windows 11 today

**Goal:** complete the VM while we are in the lab. Friday is remote, so today is our best hands-on window.

### Installation flow

* Power on the VM
* Boot from the Windows 11 ISO
* Choose language / keyboard settings
* Select the Windows edition if prompted
* Install to the virtual disk
* Complete the first setup screens

### Keep it simple today

* Use the class settings provided
* Do not customize networking yet
* Do not use the host PC for Windows setup
* Ask before changing advanced settings
* Document any error message

Windows 11 Setup — continue through the first setup screen.

Windows 11 Setup — select language settings.

Windows 11 Setup — select keyboard settings.

Windows 11 Setup — choose Install Windows 11.

Product key screen — choose I don’t have a product key when directed by the instructor.

Select Image — choose the Windows 11 edition directed by the instructor.

Accept the applicable notices and license terms.

Select the 64 GB unallocated virtual disk for the Windows installation.

Confirm the installation choices.

Windows 11 installation in progress inside VMware.

If time runs out, suspend the VM so it can resume next class.

## Snapshots: save a checkpoint

### What a snapshot does

* Captures the VM state at a point in time
* Lets you roll back after a mistake or bad change
* Useful before risky labs, updates, driver changes or testing

### What it is not

A snapshot is useful in the lab, but it is **not a replacement for a proper backup**.

**Today’s snapshot name:** Clean-Windows-11-Base
Create it after Windows is installed and the VM is in a clean, working state.

## Before leaving today

| Progress checklist |
| --- |
| ☐ VMware Workstation opens |
| ☐ Windows 11 ISO is available |
| ☐ VM is created and named correctly |
| ☐ CPU / RAM / disk settings are reasonable |
| ☐ VM boots from the ISO |
| ☐ Windows 11 installation started or completed |
| ☐ First snapshot created: Clean-Windows-11-Base |

**Support habit:** document VM settings now so you know what you built later.

## Friday remote bridge

### Friday focus

* Review virtualization vocabulary
* Discuss common install problems
* Interpret VMware screenshots / errors
* Prepare for Windows installation configuration and tools

### No lab dependency

* Friday does not require access to the lab VMware machines
* Students can still explain the process
* We can use screenshots and discussion
* Next Wednesday can continue hands-on if needed

## Sources / references

1. PowerCert Animated Videos. *Virtualization Explained*. YouTube.
2. Microsoft. *Download Windows 11*.
3. Microsoft Support. Windows 11 system requirements and compatibility.
4. Broadcom / VMware. VMware Workstation Pro documentation and support.
5. Broadcom Knowledge Base. *Download and license VMware Desktop Hypervisor products*, Article 368667.

