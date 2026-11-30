# Week3 OOBE Audit Mode VMware Tools  FINAL

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# After Windows Setup: OOBE, Audit Mode & VMware Tools

**Remote lesson:** continue the Windows 11 VM story from last class.

First-run configuration • administrator preparation • VMware guest integration

**AI Use Notice:** This learning resource was drafted with generative AI and reviewed/curated by the instructor. Course outcomes, instructor direction, and cited vendor documentation remain authoritative.

## Where we left off Wednesday

### What students did

Created a VMware VM, attached the Windows 11 ISO, started the installation, and suspended the guest before finishing.

### Suspend ≠ snapshot

**Suspend** preserves the running state so we can resume later. A **snapshot** is a restore point created deliberately after a known-good state.

**Today’s demo:** resume the instructor VM, finish setup, observe OOBE, show the admin path with Audit Mode, then install VMware Tools.

Where we left off: Windows 11 installation suspended inside VMware.

## Today’s remote class plan

### 1. Recap VMware build

Host/guest VM, ISO, suspend, and where the install paused.

### 2. Trusted install sources

Microsoft downloads, Azure images, and organization-approved repositories.

### 3. OOBE walkthrough

Region, keyboard, identity, account, privacy, recovery, updates.

### 4. Audit Mode demo

Ctrl + Shift + F3, Sysprep, and why admins use it.

### 5. VMware Tools

Why we install it after Windows reaches the desktop.

### 6. Next Wednesday

Resume student VMs, finish OOBE, install Tools, snapshot the base VM.

## Trusted Windows installation media

### Microsoft downloads

Windows ISOs and Microsoft utilities from official Microsoft download pages.

### Azure portal / Marketplace

In Azure, you usually deploy from an approved image instead of manually attaching an ISO.

### Organization repository

Schools and businesses may provide approved ISOs, packages, deployment shares, Intune, or Configuration Manager content.

**Why not random ISO sites?** Unknown integrity, malware risk, modified images, version uncertainty, licensing problems, and poor supportability.

**Teaching link:** VMware uses an ISO. Azure commonly uses Marketplace/image-catalog choices. Both require trusted sources.

## What is OOBE?

**OOBE = Out-of-Box Experience.** It is the Windows first-run setup after installation.

### OOBE can ask for

* Region and keyboard layout
* Network and update activity
* Account / identity path
* Security recovery choices
* Privacy and diagnostic-data settings
* First sign-in and final device preparation

### Main goal

Do not memorize every screen. Recognize **what stage Windows is in** and what kind of decision the screen is asking you to make.

## OOBE begins: region and keyboard

These are user/localization choices, not hardware installation steps.

OOBE region selection.

OOBE keyboard-layout selection.

## OOBE builds the first user experience

A second keyboard layout is optional, and OOBE may check for updates before the user reaches the desktop.

Optional second keyboard layout.

OOBE checking for updates.

**Student explanation:** this is still first-run configuration, not normal desktop administration yet.

## OOBE can include updates and restarts

Do not assume OOBE is just a username screen. Windows may download updates, restart, or show different screens depending on edition, network state, policy, and Microsoft’s current setup experience.

Updates underway during OOBE.

Feature and security update activity.

**Admin habit:** plan for time. Read the screen before assuming a VM is frozen.

## OOBE: identity and sign-in choices

This is where Windows moves from **installed** to **prepared for a person or organization**.

Work or school sign-in.

Sign-in options.

Notice the fork: cloud/organization sign-in, passkey, domain-oriented path, or local-account flow depending on edition and available options.

## OOBE: local/domain-oriented path

**“Domain join instead”** exposes a more traditional admin setup path. The correct identity path depends on the environment: personal device, small business, Active Directory domain, Entra ID, or managed deployment.

Passkey prompt if selected.

Local user name.

Local password.

Do not present one path as universally correct. Administrators choose the path that matches the environment and policy.

## OOBE: recovery and privacy settings

Students should recognize the kinds of support, privacy, and recovery decisions OOBE may present.

Security questions for a local account.

Location setting.

Find my device.

Diagnostic-data choice.

Inking and typing choice.

Personalized offers.

In an organization, many choices may be controlled by policy or the deployment process.

## Teach the pattern, not every click

| Pattern | Examples |
| --- | --- |
| **Localize** | Region, language, keyboard, time-related settings |
| **Connect** | Network and updates may appear during setup |
| **Identify** | Who owns or uses this device? User, school, company, domain? |
| **Protect** | Password, recovery, security questions, privacy decisions |
| **Prepare** | Windows finishes setup and readies the desktop |

If you can identify which category a screen belongs to, you understand OOBE better than if you memorize the exact sequence.

## Two paths after Windows Setup

| Normal user path | Administrator preparation path |
| --- | --- |
| Windows Setup → OOBE → User configuration → Desktop | Windows Setup → OOBE → Ctrl + Shift + F3 → Audit Mode → Sysprep → OOBE |

**Today:** students watch Audit Mode on the instructor VM. Do not use it on your own VM unless directed.

## Ctrl + Shift + F3: entering Audit Mode

At OOBE, Ctrl + Shift + F3 restarts Windows into an administrator preparation environment.

Windows restarts after Ctrl + Shift + F3 to enter Audit Mode.

### What it is

* An administrator preparation path
* A way to reach the desktop before completing normal first-run user setup
* Used to customize, test, and add drivers/apps

### What it is not

* Not a normal end-user setup step
* Not simply a “skip OOBE” trick
* Not something students should use unless directed

## Audit Mode lands at the desktop

Audit Mode desktop with the System Preparation Tool (Sysprep).

### What students should notice

You reach the desktop before completing normal first-run user setup, and Sysprep is available immediately.

### Why admins care

This is a place to customize, test, install drivers/apps, and prepare a reference installation.

**Caution:** do not click Sysprep options casually. We are explaining the tool today, not turning student VMs into deployment images.

## Sysprep: what the visible options mean

### Enter OOBE

Prepare Windows to return to the first-run experience on the next boot.

### Generalize

Removes machine-specific information so an image can be reused. We will treat this carefully later.

### Reboot / Shutdown / Quit

Controls what happens after Sysprep completes the selected action.

**Today’s takeaway:** Audit Mode and Sysprep are deployment tools, not normal end-user setup steps.

## After the desktop: install VMware Tools

VMware Tools is the bridge from an **installed** Windows guest to a smoother, more usable VMware guest.

VMware Tools installer mounted inside the guest VM as a virtual DVD.

### Explain to students

* VMware Tools improves the guest VM experience.
* It helps with display behavior, mouse integration, drivers, and guest/host interactions.
* It is normally installed after the operating system is running.
* In a lab VM, Tools makes administration smoother.

## VMware Tools install flow

Keep the installation simple: **Typical** is enough for today.

VMware Tools setup — Typical install.

VMware Tools installation in progress.

**Next Wednesday:** complete OOBE, install VMware Tools, reboot if prompted, then create a clean base snapshot.

## Next Wednesday: student VM checkpoint

**Resume VM**
Continue from the suspended Windows installation.

**Complete OOBE**
Use the instructor-directed account and settings path.

**Reach desktop**
Confirm Windows starts normally.

**Install VMware Tools**
Use Typical install and reboot if required.

**Verify basics**
Check Windows edition/build, network, display, and mouse integration.

**Snapshot**
Create Clean-Windows-11-Base once working.

**Support habit:** document what you changed and when you took the snapshot.

## Remote activity: identify the stage

**Prompt 1:** Which screenshots are still OOBE? How do you know?

**Prompt 2:** Which screenshots show administrator preparation rather than normal first-run setup?

**Prompt 3:** What would you tell a user who thinks the VM is frozen during updates?

**Exit ticket:** In one sentence, explain the difference between OOBE, Audit Mode, and VMware Tools.

## Sources / references

1. **Microsoft Learn — Customize OOBE:** Windows 11 OOBE flow, first-run screens, update/restart behavior.
   [Microsoft Learn: Customize OOBE](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/customize-oobe-in-windows-11)
2. **Microsoft Learn — Boot Windows to Audit Mode or OOBE:** Ctrl+Shift+F3, Audit Mode purpose, and Sysprep behavior.
   [Microsoft Learn: Audit Mode or OOBE](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/boot-windows-to-audit-mode-or-oobe)
3. **Microsoft Learn — Sysprep command-line options:** /audit, /oobe, /generalize, reboot/shutdown options.
   [Microsoft Learn: Sysprep options](https://learn.microsoft.com/windows-hardware/manufacture/desktop/sysprep-command-line-options)
4. **Microsoft — Download Windows 11:** official Windows 11 ISO source.
   [Microsoft: Download Windows 11](https://www.microsoft.com/software-download/windows11)
5. **Microsoft Learn — Azure VM images / Marketplace:** Azure image and Marketplace workflow.
   [Microsoft Learn: Azure VM images](https://learn.microsoft.com/azure/virtual-machines/windows/cli-ps-findimage)
6. **Broadcom / VMware documentation:** VMware Workstation Pro and VMware Tools support documentation.
   [Broadcom technical documentation](https://techdocs.broadcom.com)

