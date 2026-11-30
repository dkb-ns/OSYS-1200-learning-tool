# Week3 Remote OOBE Audit Mode REVIEW FORMATFIX

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

After Windows Setup

OOBE • Audit Mode • VMware Tools

Windows Setup is only the beginning.

Today we look at what happens after setup finishes — first-run configuration, admin preparation, and tools.

## Slide 2

Where we left off Wednesday

Windows was installing inside VMware, so we suspended the guest VM

What students did

Created a VMware VM, attached the Windows 11 ISO, started the installation, and suspended the guest before finishing.

Suspend ≠ snapshot

Suspend preserves the running state so we can resume later. A snapshot is a restore point created deliberately after a known-good state.

Today’s demo

Resume the instructor VM, finish setup, observe OOBE, then show the admin path with Audit Mode and VMware Tools.

## Slide 3

Today’s remote class plan

You can watch the process on Teams; student VMs resume next in-person class

1. Recap VMware build

Host/guest VM, ISO, suspend, and where the install paused.

2. Trusted install sources

Microsoft downloads, Azure images, and organization-approved repositories.

3. OOBE walkthrough

Region, keyboard, identity, account, privacy, recovery, updates.

4. Audit Mode demo

Ctrl + Shift + F3, Sysprep window, and why admins use it.

5. VMware Tools

Why we install it after Windows reaches the desktop.

6. Next Wednesday

Resume student VMs, finish OOBE, install Tools, snapshot base VM.

## Slide 4

Trusted Windows installation media

Administrator habit: know and trust the source before you install

Microsoft downloads

Windows ISOs and Microsoft utilities from official Microsoft download pages.

→

Azure portal / Marketplace

In Azure, you usually deploy from an approved image instead of manually attaching an ISO.

→

Organization repository

Schools and businesses may provide approved ISOs, packages, deployment shares, Intune, or Configuration Manager content.

Why not random ISO sites?

Unknown integrity, malware risk, modified images, version uncertainty, licensing problems, and poor supportability.

Teaching link: VMware uses an ISO. Azure commonly uses Marketplace/image catalog choices. Both require trusted sources.

## Slide 5

What is OOBE?

Out-of-Box Experience = Windows first-run setup after installation

OOBE asks for the decisions that make the installation usable:
Region and keyboard layout
Network and update activity
Account / identity path
Security recovery choices
Privacy and diagnostic-data settings
First sign-in and final device preparation

The goal is not to memorize every screen; the goal is to recognize what stage Windows is in.

## Slide 6

OOBE begins: region and keyboard

These are user/localization choices, not hardware installation steps

Region: Canada selected

Keyboard layout: US selected

Teaching point: OOBE collects user-facing configuration choices after Windows has already copied and booted the operating system.

## Slide 7

OOBE builds the first user experience

Second keyboard layout is optional; these choices affect input and usability

Optional second keyboard layout

OOBE can check for updates

Student explanation: this is still first-run configuration, not normal desktop administration yet.

## Slide 8

OOBE can include updates and restarts

Do not assume OOBE is just a username screen

Updates underway

Feature and security updates

Admin habit

Plan for time. OOBE may download updates, restart, or show different screens depending on edition, network state, policy, and Microsoft’s current setup experience.

## Slide 9

OOBE: identity and sign-in choices

This is where Windows moves from “installed” to “prepared for a person or organization”

Work or school sign-in

Sign-in options

For , notice the fork: cloud/organization sign-in, passkey, domain join path, or local account flow depending on edition and options.

## Slide 10

OOBE: local/domain-oriented path

“Domain join instead” exposes a more traditional admin setup path

Passkey prompt appears if selected

Local user name

Local password

Teaching point

Do not present this as “the only correct path.” The correct identity path depends on the environment: personal device, small business, AD domain, Entra ID, or managed deployment.

## Slide 11

OOBE: recovery and privacy settings

Students should recognize the kinds of decisions OOBE asks users/admins to make

Security questions

Location

Find my device

Diagnostic data

Typing/inking

Personalized offers

Admin note

These are support and privacy topics. In an organization, many choices may be controlled by policy or deployment process.

## Slide 12

Teach the pattern, not every click

OOBE screens may change, but the administrator thinking stays the same

Localize

Region, language, keyboard, time-related settings

Connect

Network and updates may appear during setup

Identify

Who owns/uses this device? User, school, company, domain?

Protect

Password, recovery, security questions, privacy decisions

Prepare

Windows finishes setup and readies the desktop

If a student can identify which category a screen belongs to, they understand OOBE better than if they memorize the exact sequence.

## Slide 13

Two paths after Windows setup

Normal user setup vs. administrator preparation

Windows Setup

→

OOBE

→

User config

→

Desktop

Normal user path

Windows Setup

→

OOBE

→

Ctrl+Shift+F3

→

Audit Mode

→

Sysprep → OOBE

Administrator preparation path

Today: students watch Audit Mode on the instructor VM. Students should not use it on their own VM unless directed.

## Slide 14

Ctrl + Shift + F3: entering Audit Mode

Use this only as an administrator preparation path

After Ctrl+Shift+F3, Windows restarts into Audit Mode

What to tell students
It is not a general “skip setup” trick.
It restarts Windows into an administrator preparation environment.
It is used to customize, test, add drivers/apps, then prepare the device/image.
In normal student installs, complete OOBE unless the instructor says otherwise.

## Slide 15

Audit Mode lands at the desktop

The System Preparation Tool appears automatically

Audit Mode with System Preparation Tool

What students should notice

You reach the desktop before completing normal first-run user setup, and Sysprep is available immediately.

Why admins care

This is a place to customize, test, install drivers/apps, and prepare a reference installation.

Caution

Do not click Sysprep options casually. We are explaining the tool today, not turning student VMs into deployment images yet.

## Slide 16

Sysprep: what the visible options mean

High-level only today

Enter OOBE

Prepare Windows to return to the first-run experience on next boot.

Generalize

Removes machine-specific information so an image can be reused. We will treat this carefully later.

Reboot / Shutdown / Quit

Controls what happens after Sysprep completes its selected action.

Today’s takeaway

Audit Mode and Sysprep are deployment tools. They are not normal end-user setup steps.

Later course connection: imaging, templates, deployment, and preparing a clean Windows base system.

## Slide 17

After desktop: install VMware Tools

This is the bridge from “installed” to “usable VM”

VMware Tools installer mounted as a virtual DVD

Explain to students
VMware Tools improves the guest VM experience.
It helps with display behavior, mouse integration, drivers, and guest/host interactions.
It is normally installed after the operating system is running.
In a lab VM, Tools makes administration smoother.

## Slide 18

VMware Tools install flow

Keep the install simple: Typical is enough for today

Choose Typical

Installing VMware Tools

Next Wednesday: students complete OOBE, install VMware Tools, reboot if prompted, then create a clean base snapshot.

## Slide 19

Next Wednesday: student VM checkpoint

Hands-on continuation in the lab

1. Resume VM

Continue from the suspended Windows installation.

2. Complete OOBE

Use the instructor-directed path for account and settings.

3. Reach desktop

Confirm Windows starts normally.

4. Install VMware Tools

Use Typical install, reboot if needed.

5. Verify basics

Windows edition/build, network, display, mouse integration.

6. Snapshot

Create Clean-Windows-11-Base once working.

Support habit: document what you changed and when you took the snapshot.

## Slide 20

Remote activity: identify the stage

Use the screenshots as a support conversation

Prompt 1

Which screenshots are still OOBE? How do you know?

Prompt 2

Which screenshots show administrator preparation rather than normal first-run setup?

Prompt 3

What would you tell a user who thinks the VM is frozen during updates?

Exit ticket: In one sentence, explain the difference between OOBE, Audit Mode, and VMware Tools.

## Slide 21

Sources / references

Used to support today’s lesson and source habits

Microsoft Learn — Customize OOBE

Windows 11 OOBE flow, first-run screens, update/restart behaviour.
learn.microsoft.com/en-us/windows-hardware/customize/desktop/customize-oobe-in-windows-11

Microsoft Learn — Boot Windows to Audit Mode or OOBE

Ctrl+Shift+F3, Audit Mode purpose, Sysprep tool appears.
learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/boot-windows-to-audit-mode-or-oobe

Microsoft Learn — Sysprep command-line options

/audit, /oobe, /generalize, reboot/shutdown options.
learn.microsoft.com/windows-hardware/manufacture/desktop/sysprep-command-line-options

Microsoft — Download Windows 11

Official Windows 11 ISO download source.
microsoft.com/software-download/windows11

Microsoft Learn — Azure VM images / Marketplace

Azure deploys VMs from images/Marketplace rather than a local ISO workflow.
learn.microsoft.com/azure/virtual-machines/windows/cli-ps-findimage

Broadcom / VMware documentation

VMware Workstation Pro and VMware Tools support documentation.
techdocs.broadcom.com

Course alignment

AI notice: slides and visuals were drafted with generative AI and reviewed/curated by the instructor.

