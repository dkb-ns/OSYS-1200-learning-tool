# Week2 Friday Remote Preparing to Install Windows11

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Preparing to
Install Windows 11

Today: use system information to decide whether a PC is ready for Windows 11 — before we install anything.

Remote class: no VMware install today. We discuss the concepts and prepare for Wednesday in the lab.

## Slide 2

The course story

Where today fits in the semester

We are not jumping between random tools. We are moving from identification → readiness → installation.

1

Identify the PC

edition • version • build • hardware

2

Decide readiness

requirements • media • install choice

3

Install & configure

next Wednesday in class

4

Administer & support

files • users • security • recovery

Friday remote prepares students for the next hands-on Wednesday. Today is theory + decision-making, not installation.

## Slide 3

From last class

Quick recap: what did msinfo32 give us?

System Information turns scattered hardware details into one readable inventory.

System Manufacturer / Model

Processor + Installed RAM

BIOS Mode

Secure Boot State

Windows directory + system name

Clues for Windows 11 readiness

Bridge question: If these values describe the computer, which of them matter before installing Windows 11?

## Slide 4

What must be true before installing?

Windows 11 readiness checklist

CPU: compatible 64-bit processor, enough cores and speed

RAM: enough memory for the operating system and apps

Storage: enough disk space for Windows and updates

Firmware: UEFI instead of legacy BIOS

Security: TPM 2.0 and Secure Boot support/state

Keep it practical: today students need to recognize the checklist and know where to verify evidence.

## Slide 5

Use evidence, not guessing

Where do we verify readiness?

Question

Tool / path

What Windows edition/version/build?

Settings → System → About • winver

What CPU/RAM/system type?

Settings → System → About • msinfo32

UEFI or legacy BIOS?

msinfo32 → BIOS Mode

Secure Boot state?

msinfo32 → Secure Boot State

TPM present?

Win + R → tpm.msc

Activated edition?

Settings → System → Activation

Student action today: collect enough evidence to make a readiness recommendation. Do not change settings.

## Slide 6

Install is not the same as Reset

Three different Windows paths

Clean install

Starts fresh from installation media. Often wipes the existing Windows installation.

Upgrade

Moves an existing supported Windows install to a newer version while trying to keep files, apps and settings.

Reset this PC

Recovery option inside Windows. Useful for repair/rebuild scenarios, but not the same as booting from install media.

Today: understand the difference. Later: perform and document the process.

## Slide 7

Before Setup starts

Installation media: how Windows gets onto the PC

ISO file: a disk image containing Windows setup files

Bootable USB: removable media the computer can start from

Media Creation Tool: Microsoft tool that can create install media

Boot order: firmware decides which device starts first

Remote focus: know the vocabulary and sequence. We will handle the actual media/VM steps in the classroom.

## Slide 8

A high-level mental model

What happens during Windows Setup?

1

Boot from install media

The PC/VM starts from USB or ISO.

2

Choose language and edition

Setup asks what Windows to install.

3

Select disk/partition

This is where data loss can happen.

4

Copy files and restart

Windows installs core files.

5

First-run setup

Account, privacy, network, updates.

Technician habit: stop before disk/partition changes and confirm what will be erased or preserved.

## Slide 9

Use AI as a junior assistant, not the final authority

GenAI Lab: Ask → Check → Verify

Scenario prompt for students:

“I am learning Windows administration. A PC has 8 GB RAM, 256 GB storage, UEFI firmware, TPM 2.0, Secure Boot enabled, and Windows 10 Pro activated. Is it ready for a clean Windows 11 installation? Explain what evidence matters and what I should verify before changing anything.”

Ask

Let AI explain the decision.

Check

Compare against class checklist.

Verify

Use Windows tools for evidence.

Document

Write one recommendation.

Rule: AI can suggest, but the technician must verify and document evidence.

## Slide 10

Concept only today

What is virtualization?

A virtual machine is a software computer running inside a physical computer.

Host: the real physical computer
Guest: the virtual computer
Virtual CPU/RAM/disk: resources assigned to the guest
ISO: can act like a virtual DVD to start installation

Why IT uses it: students can safely practice installation without wiping a real PC.

## Slide 11

Preview, not homework

Next class: installation in the classroom

No one is expected to install VMware at home for today’s remote class.

Wednesday in class

Open VMware on lab/classroom PCs.

Create a virtual computer

Assign CPU, RAM and virtual disk.

Attach Windows 11 ISO

Boot the VM from installation media.

Begin Windows setup

Choose edition, disk, OOBE and first checks.

Document evidence

Record what was installed and configured.

Today’s job: understand what we are about to do, not race ahead.

## Slide 12

Before you leave remote class

Wrap-up and exit ticket

Core idea:

Before installing Windows, verify the computer, the edition, the requirements, the installation path, and the risk to data.

Exit ticket:

What is one Windows 11 readiness requirement you can check with msinfo32?
What is the difference between clean install and Reset this PC?
Why are we using a virtual machine next class instead of wiping a real computer?

Wednesday: hands-on Windows 11 installation workflow begins in class.
