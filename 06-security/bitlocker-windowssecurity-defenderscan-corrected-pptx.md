# BitLocker WindowsSecurity DefenderScan CORRECTED

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

A stolen drive.
A secure workstation.

BITLOCKER  +  WINDOWS SECURITY

A visual, hands-on Windows administration lesson

AI-assisted artwork • instructor reviewed

## Slide 2

Chris lost his laptop on the bus.

The organization needs to know whether confidential files are exposed.

02

“My laptop had customer files.
Can someone read them?”

THE QUESTION: DATA ACCESS

## Slide 3

Encryption changes what a thief can read.

A stored file can remain present but become unreadable without the right key.

03

READABLE FILE

Employee_List.xlsx
Alex • salary • address

ENCRYPTION

Secret key + encryption algorithm

ENCRYPTED DATA

7C 9F 2A 01 E8
B4 F1 6D 83 …

Same disk • protected contents

## Slide 4

The same stolen disk. Two very different outcomes.

04

WITHOUT BITLOCKER

WITH BITLOCKER

E:  OPEN

E:  LOCKED

An attacker may read files offline
by connecting the drive elsewhere.

The volume is detectable, but
files remain encrypted while locked.

## Slide 5

BitLocker protects the entire Windows volume.

An administrator can encrypt operating-system and fixed data drives.

05

✓

BITLOCKER

Operating system drive  (usually C:)

Fixed data drive  (our new E: disk)

Removable drives  (BitLocker To Go)

## Slide 6

TPM: a protected place for key material.

Trusted Platform Module helps protect keys during Windows startup.

06

WINDOWS BOOT

Firmware → boot files
→ Windows startup

TPM CHIP

Helps protect key material
and measure boot integrity

ENCRYPTED C:

E:  LOCKED

Our secondary E: drive can use a password protector without a virtual TPM.

## Slide 7

Normal unlock is different from emergency recovery.

07

DAY-TO-DAY

RECOVERY

Password or other protector

Unlocks the drive during ordinary use

48-digit recovery password

Used when normal unlocking is unavailable

Never save the only recovery key on the encrypted drive.

## Slide 8

Today we encrypt a new E: data drive.

No C: encryption. No vTPM configuration required for this particular lab.

08

E:  LOCKED

NEW 5 GB DISK

PASSWORD

RECOVERY KEY

Password unlock for the class exercise; recovery password stored securely elsewhere.

## Slide 9

Start in Proxmox: attach a separate data disk.

Keep the existing Windows system disk untouched.

09

PROXMOX VE  /  VM HARDWARE

Hard Disk 0   •   Windows system   •   C:

Hard Disk 1   •   New 5 GB volume   •   uninitialized

ADD → HARD DISK

INSTRUCTOR WARNING

Do not modify or encrypt the Windows installation disk during this exercise.

## Slide 10

Windows sees a disk, but it is not ready for files.

10

DISK 1   •   5 GB

UNALLOCATED

GPT  →  New Simple Volume  →  NTFS  →  E:

Open Disk Management: diskmgmt.msc. Confirm disk number and capacity before making changes.

## Slide 11

Prove the volume works before protecting it.

11

FILE EXPLORER

This PC → Local Disk (E:)

ReadMe.txt

TEST CONTENT

“This file existed before encryption.”

We will confirm this file survives encryption and is available after unlocking.

## Slide 12

Turn on BitLocker — the first decisions.

12

WINDOWS 11

File Explorer → This PC
Right-click E: → Show more options
Turn on BitLocker

BITLOCKER WIZARD

Choose: Use a password to unlock the drive

Enter and confirm a suitable password.

## Slide 13

Recovery key: do not lose the escape route.

13

SAVE THE RECOVERY KEY

• Choose a secure destination outside E:
• Prefer a controlled file/print location allowed by policy
• Do not put it in your screenshot
• Check that it can be recovered later

## Slide 14

Choose the encryption scope and mode.

14

NEW, EMPTY DISK

Encrypt used disk space only

Faster for our new 5 GB teaching volume.

FIXED DATA DRIVE

New encryption mode

XTS-AES is appropriate for a drive used on modern Windows.

Start encrypting → wait for completion → verify status.

## Slide 15

Locked is different from unlocked.

15

E:  LOCKED

LOCKED

File contents inaccessible

E:  OPEN

UNLOCKED

Authorized users can read files

Use Control Panel / File Explorer to manage the data drive. Optional verification: manage-bde -status E:

## Slide 16

Encryption solves one problem—not every security problem.

16

BITLOCKER

Protects locked data at rest

NTFS PERMISSIONS

Controls authorized access after unlock

BACKUP

Recovers lost or corrupted information

DEFENDER

Helps detect and prevent malware

## Slide 17

PART TWO

Windows
Security

The technician checks the whole device, not just the drive.

## Slide 18

Where does an administrator start?

Windows Security brings several protections into one dashboard.

18

Virus & threat protection

Antivirus and scan results

Account protection

Sign-in related protections

App & browser control

Reputation-based blocking

Device security

Hardware-backed features

Firewall & network

Protection status only today

## Slide 19

Which Defender scan should you run?

SCENARIO  •  A staff member reports a suspicious file in Downloads.

Downloads

invoice_2026.exe

Do not open it!

“Is this file safe?”

Use the scan that matches the investigation.

QUICK SCAN

Checks common malware locations

Routine checks or initial investigation

FULL SCAN

Checks accessible files and running programs

Investigate possible widespread infection

CUSTOM SCAN

Checks a selected file, folder or drive

Best starting choice for this reported file

Windows Security  →  Virus & threat protection  →  Scan options

A clean scan does not guarantee safety. Do not open a suspicious file just to test it.

19

## Slide 20

A detection is evidence—not automatically a disaster.

20

PROTECTION HISTORY  (illustrative)

Potential threat detected

Action: quarantined

Time, affected file, result

TECHNICIAN RESPONSE

1   Inspect the alert
2   Confirm current status
3   Follow security procedure
4   Document the outcome

## Slide 21

The installer arrives from an unknown website.

21

UNKNOWN DOWNLOAD

Unrecognized app
Potential reputation warning

SAFER ADMIN ACTION

Verify the publisher and source.
Investigate warnings before proceeding.

SmartScreen and reputation-based protection help block risky downloads and applications.

## Slide 22

Protection starts before Windows finishes booting.

22

UEFI / Secure Boot

Helps protect the boot chain

TPM

Protects key material / measurements

Core isolation

Hardware-assisted security where supported

Availability depends on Windows edition, VM settings and virtual hardware.

## Slide 23

An encrypted, antivirus-protected PC can still be outdated.

23

BEFORE

Pending Windows updates
Outdated security intelligence
Restart required

AFTER

Updates installed
Protection current
Reboot completed / verified

## Slide 24

Three problems. Which tool would you use?

24

A laptop is stolen.

BitLocker

A suspicious file is downloaded.

Defender + SmartScreen

Windows has missing patches.

Windows Update

## Slide 25

References • classroom disclosure

25

Microsoft Learn — BitLocker overview and deployment
https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/

Microsoft Support — Windows Security and Microsoft Defender
https://support.microsoft.com/windows/windows-security

Microsoft Learn — Trusted Platform Module technology overview
https://learn.microsoft.com/windows/security/hardware-security/tpm/trusted-platform-module-overview

AI-assisted illustrations and diagrams • fictional technicians and incidents • instructor review required
