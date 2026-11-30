# Introduction to Storage MountPoints PowerShell UPDATED

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

INTRODUCTION
TO COMPUTER
STORAGE

From physical disks to usable NTFS volumes

Partitions  •  File systems  •  Disk Management  •  Proxmox

AI generated, instructor reviewed

## Slide 2

CLASS ROADMAP

What you will be able to explain

AI generated, instructor reviewed

2

01

STORAGE

Why files survive shutdown

02

STRUCTURE

Disk → partition → volume

03

FILE SYSTEM

What NTFS actually does

04

WINDOWS 11

GPT, Disk Management, formatting

05

VERIFY

Make and check the new F: drive

## Slide 3

01 / PURPOSE

RAM and storage are different

AI generated, instructor reviewed

3

RAM — working memory

Fast, temporary workspace used by active programs. Normally loses its contents when power is removed.

STORAGE — long-term

Keeps Windows, applications, settings and saved files after a restart or shutdown.

A disk is only hardware until Windows can organize and access it.

## Slide 4

02 / HARDWARE

HDDs and SSDs: the physical technology

AI generated, instructor reviewed

4

HARD DISK DRIVE (HDD)

Magnetic platters + moving read/write head

SOLID-STATE DRIVE (SSD)

Flash chips; no moving mechanical parts

## Slide 5

02 / HARDWARE

Modern drives are simpler to connect

AI generated, instructor reviewed

5

YEARS AGO

IDE / PATA

Ribbon cable, shared channel, and sometimes master/slave jumper settings.

TODAY

SATA SSD

Dedicated SATA data + power cables. No master/slave jumper configuration.

TODAY

M.2 NVMe

Connects directly to a compatible motherboard socket; no separate cabling.

Both HDDs and SSDs still require the same Windows storage concepts.

## Slide 6

02 / VIRTUALIZATION

A Proxmox virtual disk looks like hardware to Windows

AI generated, instructor reviewed

6

PROXMOX HOST

Physical host storage
backs VM disk files

VIRTUAL HARDWARE

Attach a ~2 GB SCSI disk
to the correct Windows VM

WINDOWS 11

Guest sees another disk
in Disk Management

SSD emulation is a setting presented to the VM — not a new physical SSD.

## Slide 7

03 / VOCABULARY

Four terms that are not interchangeable

AI generated, instructor reviewed

7

DISK

A physical or virtual storage device Windows detects.

PARTITION

A defined region of space on that disk.

VOLUME

A logical storage area that can hold a file system.

DRIVE LETTER

A path such as F: used to reach a volume.

## Slide 8

03 / STRUCTURE

One disk can contain several partitions

AI generated, instructor reviewed

8

Example: a Windows 11 GPT system disk

EFI

MSR

Windows (C:)

Recovery

Conceptual partitions — not drawn to scale.

EFI, MSR and Recovery may have no letter. Never modify these in the lab.

## Slide 9

03 / STRUCTURE

Free space is not the same as unallocated space

AI generated, instructor reviewed

9

Disk 1  •  practice disk

USED

FREE INSIDE F:

F:  •  NTFS VOLUME

UNALLOCATED

Delete a file → increases free space inside F:.

Shrink F: → may create unallocated space outside that volume.

## Slide 10

03 / STRUCTURE

A drive letter is an address, not a physical disk

AI generated, instructor reviewed

10

OSYS-LAB (F:)

NTFS

OSYS-LAB

Volume label: friendly name

F:

Drive letter: access path

NTFS

File system: organizes data

Example file path:  F:\Assignments\notes.txt

## Slide 11

04 / FILE SYSTEMS

What exactly is a file system?

AI generated, instructor reviewed

11

A file system is a set of rules and structures that helps Windows...

NAME

ORGANIZE

LOCATE

RETRIEVE

PROTECT

Raw capacity alone is not a browsable folder structure.

## Slide 12

04 / FILE SYSTEMS

Think of a file system as a library catalogue

AI generated, instructor reviewed

12

DISK

The library building

PARTITION

A particular room

FILE SYSTEM

The catalogue and shelving rules

FILE

An individual book

The catalogue lets Windows find data without examining every byte manually.

## Slide 13

04 / FILE SYSTEMS

What the file system needs to remember

AI generated, instructor reviewed

13

PATH

F:\Courses\WindowsLab\notes.docx

SIZE

How many bytes belong to the file

LOCATION

Which storage clusters hold the data

DATES

Creation and modification metadata

FREE SPACE

Which storage units remain available

ACCESS

Which users or groups may read or modify it

## Slide 14

04 / FORMATTING

Formatting makes a volume usable

AI generated, instructor reviewed

14

BEFORE

AFTER

Unformatted data volume

NTFS volume with file-system structures

Formatting an existing volume can cause data loss. Choose the correct blank disk.

## Slide 15

05 / NTFS FUNDAMENTALS

NTFS: New Technology File System

AI generated, instructor reviewed

15

The standard Windows file system for general-purpose internal storage.

ORGANIZATION

Records files, folders and metadata

PERMISSIONS

Controls account and group access

CAPACITY

Supports large individual files

RESILIENCE

Journals file-system metadata

## Slide 16

05 / NTFS FUNDAMENTALS

NTFS divides volume space into clusters

AI generated, instructor reviewed

16

A cluster is an allocation unit used to manage storage space.

Blue = clusters assigned to a file or files

Example: 4 KB cluster size; actual value depends on formatting.

## Slide 17

05 / NTFS FUNDAMENTALS

The Master File Table is NTFS’s catalogue

AI generated, instructor reviewed

17

F:\Class\week1.txt

MASTER FILE TABLE (MFT)

File record: name • size • dates • permissions • data locations

Cluster A

Cluster B

Cluster C

Free

Free

Windows uses NTFS metadata to locate the file’s content on the volume.

## Slide 18

05 / NTFS FUNDAMENTALS

NTFS permissions control who can do what

AI generated, instructor reviewed

18

An Access Control List (ACL) records permissions for users and groups.

ACCOUNT / GROUP

READ

MODIFY

FULL CONTROL

Students

YES

NO

NO

Technicians

YES

YES

NO

Administrators

YES

YES

YES

NTFS permissions are not a substitute for backups or disk encryption.

## Slide 19

05 / NTFS FUNDAMENTALS

NTFS provides important reliability features

AI generated, instructor reviewed

19

Metadata journaling

Records certain file-system changes to help recover consistency after interrupted operations.

File and folder security

ACLs determine whether specific users and groups can read, write or modify items.

NTFS does not eliminate hardware failure, malware, accidental deletion, or the need for backups.

## Slide 20

06 / FILE SYSTEM CHOICES

Why choose NTFS instead of FAT32 or exFAT?

AI generated, instructor reviewed

20

NTFS

Windows internal drives

ACL permissions; metadata journaling

DEFAULT

FAT32

Older device compatibility

Individual file must be smaller than 4 GiB

LEGACY

exFAT

USB/removable cross-device use

No NTFS-style file ACLs or NTFS journaling

PORTABLE

## Slide 21

07 / GPT

Initializing a disk selects a partition style

AI generated, instructor reviewed

21

CHOOSE THIS

GPT

GUID Partition Table
Modern Windows partitioning style

OLDER

MBR

Master Boot Record
Legacy partitioning scheme

GPT is a partition style. NTFS is a file system. They answer different questions.

## Slide 22

07 / GPT

A new blank disk moves through several states

AI generated, instructor reviewed

22

01

DETECTED

Unknown / Not Initialized

02

INITIALIZED

Basic • GPT • Unallocated

03

CREATED

Simple volume on Disk 1

04

FORMATTED

NTFS • Healthy • F:

Initialization does not automatically create a volume or format it as NTFS.

## Slide 23

08 / WINDOWS INTERFACE

Reading Windows 11 Disk Management

AI generated, instructor reviewed

23

Disk Management  (illustrative interface)

Volume             Layout       Type           File System         Status

(C:)                  Simple        Basic           NTFS                    Healthy

OSYS-LAB (F:)      Simple        Basic           NTFS                    Healthy

Disk 0
System

Windows (C:)  •  NTFS

Disk 1
~2 GB

Unallocated

TOP: volume list

Drive letter, file system, capacity and status.

BOTTOM: disk map

Disk 0, Disk 1 and allocated / unallocated regions.

Disk numbers and letters vary. Identify the practice disk by its size.

## Slide 24

08 / WINDOWS INTERFACE

Interpreting Disk Management status words

AI generated, instructor reviewed

24

Unknown / Not Initialized

Disk detected; no recognized partition style.

Online

Windows currently has the disk available.

Unallocated

Space not yet assigned to a volume.

Healthy

Windows reports a normal volume status.

NTFS

Volume is formatted with NTFS.

## Slide 25

09 / CREATE VOLUME

The New Simple Volume Wizard

AI generated, instructor reviewed

25

1

Select disk

Use the new small practice disk

2

Choose size

Accept maximum available size

3

Assign letter

Use F: if it is available

4

Choose format

NTFS; label OSYS-LAB

5

Allocation unit

Leave Default

6

Finish

Quick format; verify in Explorer

## Slide 26

09 / FORMAT

Formatting choices: what students should select

AI generated, instructor reviewed

26

File system

NTFS

Windows permissions, file metadata, normal internal-drive use

Volume label

OSYS-LAB

A descriptive name students can recognize

Allocation unit size

Default

Use Windows’ standard cluster allocation

Perform quick format

Checked

Appropriate for the new, blank practice volume

Quick format is not a secure-erasure procedure for disposing of sensitive data.

## Slide 27

10 / ACCESS PATHS

Drive letter or an NTFS folder mount point

AI generated, instructor reviewed

27

Ordinary drive letter

Windows shows OSYS-LAB (F:).

Example:
F:\ClassNotes\test.txt

Folder mount point

A separate NTFS volume is accessed through an empty folder on an NTFS volume.

C:\AdditionalStorage

A mount point does not combine disks or create a spanned volume.

## Slide 28

10 / ACCESS PATHS — HANDS-ON FOLLOW-UP

Create an NTFS folder mount point

AI generated, instructor reviewed

1

Create an empty folder

In File Explorer, make C:\LabStorage on NTFS C:.

2

Locate the data volume

Disk Management → find the small practice NTFS volume.

3

Open drive-letter settings

Right-click the data volume → Change Drive Letter and Paths.

4

Add a folder path

Add → Mount in empty NTFS folder → C:\LabStorage.

IMPORTANT

Choose the separate practice volume — never the Windows C:, EFI, or Recovery partition.

The same volume can temporarily have both a drive letter and a folder mount point.

## Slide 29

10 / MOUNT POINT DEMONSTRATION

Two paths, one volume — prove it in File Explorer

AI generated, instructor reviewed

DRIVE-LETTER PATH

F:\mount-test.txt

Open F: and create a small text file.

FOLDER-MOUNT PATH

C:\LabStorage\

mount-test.txt

Open the folder and find the SAME file.

⇄

No copy. No extra C: capacity. No spanned volume. Just a second access path.

Optional: after verifying, remove F: from the practice volume and access it only through C:\LabStorage.

## Slide 30

10B / WINDOWS ADMINISTRATION

PowerShell: inspect volumes and partitions

AI generated, instructor reviewed

Get-Volume

Shows the volumes recognized by Windows.

Look for: drive letter • file system • label • size • available space.

Get-Partition

Shows partitions on the disks.

Look for: disk number • partition number • type • size • drive letter.

Legacy dynamic disks may not appear fully in modern Storage cmdlet output. Use basic GPT disks for this class.

## Slide 31

10B / WINDOWS ADMINISTRATION

CHKDSK: an online NTFS file-system check

AI generated, instructor reviewed

chkdsk F: /scan

CHKDSK

Windows Check Disk tool

F:

Target NTFS volume letter

/scan

Request an online scan

Use your actual data-volume letter (for example M:). This checks NTFS consistency—not SSD hardware health.

## Slide 32

11 / CAPACITY

GB and GiB: why the numbers differ

AI generated, instructor reviewed

32

1 GB

1,000,000,000 bytes

Decimal

1 GiB

1,073,741,824 bytes

Binary

2 GiB ≈ 2.147 billion bytes; 2 decimal GB ≈ 1.863 GiB.

## Slide 33

11 / VOLUME SIZES

Shrinking and extending are not the same operation

AI generated, instructor reviewed

33

Shrink volume

Reduces volume capacity and can produce unallocated space on the disk.

Extend volume

Expands a volume when suitable unallocated space is available.

In Disk Management, a basic NTFS volume generally needs adjacent unallocated space to its right for extension.

## Slide 34

12 / LAB WALKTHROUGH

Worked example: from Proxmox to File Explorer

AI generated, instructor reviewed

34

1

PROXMOX

Attach an additional ~2 GB virtual disk

2

WINDOWS

Identify the new small disk

3

GPT

Initialize only if needed

4

SIMPLE VOLUME

Use available space; choose NTFS

5

FILE EXPLORER

Create and reopen a test file

Never initialize, delete or format the existing Windows system disk.

## Slide 35

12 / SAFETY

Before clicking Initialize or Format...

AI generated, instructor reviewed

35

✓

Am I connected to the correct Windows VM?

✓

Is this the new ~2 GB practice disk?

✓

Have I checked the disk size and existing partitions?

✓

Am I avoiding the Windows C: system disk?

If unsure, stop—do not initialize, delete or format anything.

## Slide 36

13 / DIAGNOSIS

Troubleshooting: use the symptoms

AI generated, instructor reviewed

36

No new disk in Disk Management

Check the Proxmox VM and attached hardware. Rescan if needed.

Disk appears but not in File Explorer

Check initialized? partitioned? formatted? drive letter?

Disk displays Unallocated

GPT may be finished; create a New Simple Volume.

Expected F: is unavailable

DVD/CD or other volumes may already occupy the letter.

Cannot extend a volume

Suitable adjacent unallocated space might be missing.

## Slide 37

14 / REVIEW

Check your understanding

AI generated, instructor reviewed

37

01

Is GPT a file system?

No. GPT controls the partition layout.

02

Does deleting a file create unallocated space?

No. It normally frees space inside the volume.

03

What does NTFS stand for?

New Technology File System.

04

What structure catalogues NTFS files?

The Master File Table (MFT).

## Slide 38

15 / REVISION

The essential vocabulary in one view

AI generated, instructor reviewed

38

Disk

Storage device

GPT

Partition style

Partition

Defined disk region

Volume

Logical storage area

NTFS

Windows file system

MFT

NTFS file catalogue

Cluster

Allocation unit

Formatting

Creates file-system structures

Drive letter

Volume access path

Mount point

Access through a folder

## Slide 39

RESOURCES

Further reading and lab handoff

AI generated, instructor reviewed

39

Primary study material

HTML study notes

Introduction to Computer Storage
Detailed explanations, glossary, diagrams and review questions.

Separate remote lab

Proxmox virtual disk → GPT → simple volume → NTFS → verify file.

Microsoft Learn references

Initialize New Disks  •  NTFS Overview  •  Master File Table

File System Functionality Comparison  •  File Security and Access Rights

Mount Drive in a Folder  •  Get-Volume  •  Get-Partition  •  CHKDSK
