# Week2 Friday Remote Preparing to Install Windows11

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Preparing to Install Windows 11

Today: use system information to decide whether a PC is ready for Windows 11 — before we install anything.

**Important:** No VMware install today. We discuss the concepts and prepare for Wednesday in the lab.

## Class purpose

**Course flow:** identify the PC → decide readiness → install and configure → administer and support. Today is the bridge between identifying Windows/hardware and installing Windows next Wednesday in class.

## Learning goals

Explain why hardware and firmware readiness matter before installing Windows 11.

Use previous `msinfo32` evidence to discuss CPU, RAM, BIOS mode, Secure Boot and TPM 2.0.

Distinguish clean install, upgrade and Reset this PC.

Explain virtualization at a beginner level without requiring students to install VMware at home.

## Recap: from msinfo32 to a decision

Last class focused on identifying the Windows PC: edition, version, build, hardware and basic system information. Today we ask: **Can this machine run Windows 11, and what installation path makes sense?**

System manufacturer / model

Processor + installed RAM

BIOS mode

Secure Boot state

Windows edition/build

Activation state

## Windows 11 readiness checklist

* CPU: compatible 64-bit processor, enough cores and speed.
* RAM: enough memory for Windows and applications.
* Storage: enough disk space for Windows and updates.
* Firmware: UEFI instead of legacy BIOS.
* Security: TPM 2.0 and Secure Boot support/state.

**Teaching point:** keep this practical. Students do not need to memorize every spec today. They need to know what must be verified and where evidence comes from.

## Where do we verify readiness?

| Question | Tool / path |
| --- | --- |
| What Windows edition/version/build? | Settings → System → About • `winver` |
| What CPU/RAM/system type? | Settings → System → About • `msinfo32` |
| UEFI or legacy BIOS? | `msinfo32` → BIOS Mode |
| Secure Boot state? | `msinfo32` → Secure Boot State |
| TPM 2.0 present? | Win + R → `tpm.msc` |
| Activated edition? | Settings → System → Activation |

**Remote rule:** students inspect and document only. Do not change firmware, reset Windows or alter activation/update settings during remote class.

## Clean install vs upgrade vs Reset

### Clean install

Starts fresh from installation media. Often wipes the existing Windows installation.

### Upgrade

Moves an existing supported Windows installation to a newer version while trying to keep files, apps and settings.

### Reset this PC

A recovery option inside Windows. Useful for repair/rebuild scenarios, but not the same as booting from install media.

## Installation media

* **ISO file:** disk image containing Windows setup files.
* **Bootable USB:** removable media the computer can start from.
* **Media Creation Tool:** Microsoft tool that can create install media.
* **Boot order:** firmware decides which device starts first.

## What happens during Windows Setup?

1. Boot from install media.
2. Choose language and edition.
3. Select disk/partition.
4. Copy files and restart.
5. Complete first-run setup: account, privacy, network and updates.

**Technician habit:** stop before disk/partition changes and confirm what will be erased or preserved.

## GenAI Lab: Ask → Check → Verify

Use GenAI as a junior assistant, not the final authority.

I am learning Windows administration. A PC has 8 GB RAM, 256 GB storage, UEFI firmware, TPM 2.0, Secure Boot enabled, and Windows 10 Pro activated. Is it ready for a clean Windows 11 installation? Explain what evidence matters and what I should verify before changing anything.

**Ask:** let AI explain the decision.

**Check:** compare the answer against the class checklist.

**Verify:** use Windows tools for evidence.

**Document:** write one recommendation.

**Rule:** AI can suggest, but the technician must verify and document evidence.

## What is virtualization?

A virtual machine is a software computer running inside a physical computer. Today we only discuss the concept; students do not need to install VMware from home.

* **Host:** the real physical computer.
* **Guest:** the virtual computer.
* **Virtual CPU/RAM/disk:** resources assigned to the guest.
* **ISO:** can act like a virtual DVD to start installation.

**Why IT uses it:** students can safely practice installation without wiping a real PC.

## Next class preview

Wednesday in the classroom: open VMware on lab/classroom PCs, create a virtual computer, assign CPU, RAM and a virtual disk, attach the Windows 11 ISO, boot from installation media, begin Windows Setup, choose the edition, disk and OOBE/first-run options, and document what was installed and configured.

## Exit ticket

1. What is one Windows 11 readiness requirement you can check with `msinfo32`?
2. What is the difference between clean install and Reset this PC?
3. Why are we using a virtual machine next class instead of wiping a real computer?

