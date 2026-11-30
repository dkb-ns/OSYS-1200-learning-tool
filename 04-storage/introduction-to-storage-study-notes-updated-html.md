# Introduction to Storage Study Notes UPDATED

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Introduction to Computer Storage

From the storage hardware inside a computer to the files and folders you open in Windows 11.

Detailed student study notesBeginner levelWindows 11 + Proxmox examples

AI generated, instructor reviewed

ON THIS PAGE

[1 · Big picture](#start)[2 · HDDs, SSDs and virtual disks](#hardware)[3 · Disks, partitions and volumes](#vocabulary)[4 · What is a file system?](#filesystems)[5 · NTFS explained in detail](#ntfs)[6 · Other file systems](#compare)[7 · GPT and initialization](#initialize)[8 · Disk Management](#management)[9 · Formatting and simple volumes](#formatting)[10 · Drive letters and mount points](#paths)[10B · PowerShell and CHKDSK](#commands)[11 · Capacity and resizing](#capacity)[12 · Worked classroom example](#case)[13 · Troubleshooting and safety](#troubleshoot)[14 · Knowledge check](#review)[15 · Glossary and sources](#glossary)

01 / ORIENTATION

## Why does a computer need storage?

A computer needs somewhere to keep Windows, applications, documents, photographs and other data when the power is turned off. That long-term location is called **storage**. Storage is different from **RAM** (random-access memory), which is the fast, temporary working area used by running programs. When a computer restarts, the contents of ordinary RAM are lost, but files saved to an SSD or hard disk normally remain.

⚡

### RAM: working memory

Holds information programs are using right now. Fast, temporary and normally cleared when power is lost.

▤

### Storage: long-term

Holds Windows, applications and saved user files. Retains information after shutdown.

A storage device by itself is not the entire story. Windows needs to know *how the disk is divided*, *where a usable volume begins*, and *how files are organized on that volume*. Those are three separate questions. Understanding that separation is the foundation of this lesson.

**Disk**Capacity available

→

**Partition**Region defined

→

**Volume + NTFS**Files organized

→

**Files and folders**Accessible to users

**Key idea:** Adding a disk to a computer is not the same as creating a usable drive in File Explorer. Windows may detect a new disk long before it has a formatted volume with a drive letter.

02 / HARDWARE

## Hard disk drives, solid-state drives and virtual disks

Years ago, most personal computers used **hard disk drives (HDDs)**. They store information magnetically on rotating platters. A read/write head moves over the platter surface to find information. Because there are moving parts, an HDD can make audible mechanical sounds and is generally slower for random access than a modern SSD.

A **solid-state drive (SSD)** stores information in flash memory chips, without spinning platters or moving heads. Modern SSDs provide fast application loading, shorter startup times and better resistance to mechanical vibration. An SSD is still a storage device: Windows uses the same basic partitioning, volume and file-system concepts on both HDDs and SSDs.

Illustrative AI-generated hardware comparison (not a photograph). Left: older platter-based HDD and ribbon cable. Right: modern solid-state devices.

| Characteristic | Traditional HDD | Modern SSD |
| --- | --- | --- |
| How it stores information | Magnetic spinning platters | Flash memory chips |
| Moving mechanical parts | Yes | No |
| Typical user experience | Slower startup and file access, especially many small files | Faster startup and file access |
| Connection examples | Older IDE/PATA; newer SATA | 2.5-inch SATA; M.2 NVMe |
| Does Windows still need partitions and a file system? | Yes | Yes |

### Why installing drives is simpler today

Older IDE/PATA drives sometimes required **master/slave jumper** settings on devices sharing a wide ribbon cable. Modern SATA drives use separate point-to-point connections, so those master/slave jumper configurations are generally gone. A typical 2.5-inch SATA SSD uses a SATA data connector and SATA power connector. A compatible M.2 NVMe SSD installs directly in a motherboard socket. We are not covering motherboard compatibility or advanced storage interfaces in this introductory lesson.

### What is a virtual disk in Proxmox?

In a virtual machine, Windows does not need to know whether its disk is a separate physical SSD. **Proxmox presents virtual hardware** to the guest operating system. When you attach a 2 GB virtual disk to the Windows 11 VM, Windows treats it as another disk device. Its available capacity ultimately comes from storage on the Proxmox host.

The Proxmox disk can be configured with a virtual SCSI interface and SSD emulation. *SSD emulation describes what is presented to the guest; it does not mean that you physically installed a new SSD in the server.* The classroom exercise therefore teaches the same Windows administrative steps without students opening a physical computer.

Proxmox host storage physical capacity on the server

↓ creates and presents

Virtual disk: 2 GB attached to student's Windows 11 VM

↓ Windows detects

Disk Management → Disk 1 new practice disk, initially without a usable file volume

03 / CORE VOCABULARY

## Disk, partition, volume and drive letter: not the same thing

These four terms are often used interchangeably in everyday conversation, but Windows administrators must understand the difference.

### Disk

A storage device recognized by Windows. It may be a physical HDD/SSD or a virtual disk presented by Proxmox. Disk Management identifies disks as **Disk 0, Disk 1** and so on.

### Partition

A defined region of space on a disk. One disk can contain several partitions. Some are for Windows startup or recovery and are not meant for ordinary user files.

### Volume

A logical storage area that Windows manages and can format with a file system. In our basic-disk practice example, a data partition contains a single simple volume.

### Drive letter

An access path such as **C:** or **F:**. It identifies how users reach a volume in File Explorer; it is not the disk itself.

### Example A: one disk, one data volume

Disk 1 · 2 GB virtual disk · GPT

One data partition → NTFS volume → F:

Students see F: in File Explorer after Windows completes volume creation, formatting and drive-letter assignment.

### Example B: one disk, multiple partitions

Disk 0 · Windows system disk (conceptual)

EFI

MSR

Windows (C:)

Recovery

Not to scale. Small system and recovery partitions may have no drive letter; **do not modify these** in the lab.

### Free space versus unallocated space

**Free space** is unused room *inside an existing volume*. For example, an F: volume may have 1.7 GB free out of approximately 2 GB. You can save files there now. **Unallocated space** belongs to the disk but is not assigned to any partition or usable volume. It does not appear as a normal storage drive in File Explorer.

Used by files

Free inside F:

Unallocated

Deleting a document normally increases **free space** inside F:. It does not create unallocated space. Deleting a partition is different and risks data loss.

### Label, letter and path

Suppose a student names the volume `OSYS-LAB`, assigns the letter `F:`, and chooses the NTFS file system. File Explorer might display **OSYS-LAB (F:)**. A file saved on it could have the path `F:\Assignments\notes.txt`. **OSYS-LAB** is a friendly name, **F:** is the access path, and **NTFS** is the organizational system used to store and retrieve the contents.

04 / THE CENTRAL IDEA

## What is a file system?

A **file system** is the set of rules and on-disk structures that an operating system uses to **name, store, organize, locate, retrieve and protect files** on a volume. It turns raw storage capacity into something Windows can use as folders and files. Without a recognizable file system, Windows cannot browse a new blank volume as ordinary files in File Explorer.

Imagine a large library without shelves, labels, a catalogue or a checkout system. Even if thousands of books are present, finding the correct one would be difficult. A file system does the computerized equivalent of keeping track of names, locations, sizes and other details, so Windows knows which data belongs to which file.

ANALOGY

### Disk = building

The physical capacity is the building.

### Partition = room

A boundary defines an area inside it.

### File system = cataloguing rules

Records describe the books, their names, permissions and locations.

### Files = books

Users open and edit the content.

### What must a file system keep track of?

A Windows file system needs more than a list of names. For each file, it manages information such as:

* **Name and path:** for example, `F:\Courses\WindowsLab\notes.docx`.
* **Where its data is stored:** which parts of the volume contain the actual bytes.
* **File size:** whether it contains 5 KB, 15 MB or several GB.
* **Dates and other metadata:** creation/modification times and attributes.
* **Available space:** which allocation units are in use or free.
* **Permissions:** with NTFS, which Windows accounts and groups can perform operations on the file or folder.

### Why do we format a volume?

Creating a partition defines a region of disk space. **Formatting** creates the particular file-system structures needed inside the new volume. In tomorrow's practice scenario, you will format the new simple volume as **NTFS**. This is what lets Windows create folders, remember file information and locate data later.

**Remember:** *GPT* is not a file system. GPT describes how a disk's partitions are recorded; NTFS describes how files are organized within a formatted volume. You normally need both kinds of structure, but they do different jobs.

05 / NTFS FOUNDATION

## NTFS: what it actually is and why Windows uses it

**NTFS stands for New Technology File System.** It is the standard general-purpose file system for Windows 11 system drives and is a very common choice for internal Windows data volumes. NTFS was designed to do more than simply store a filename and its bytes. It tracks rich file information, manages permissions, supports large files and volumes, and provides mechanisms that make the file system more resilient after unexpected interruptions.

### How NTFS stores information: clusters and the Master File Table

Although an SSD has billions of bytes of capacity, Windows does not normally track every file byte individually. A formatted NTFS volume allocates disk space in groups called **clusters** (allocation units). A cluster might be 4 KB on a typical volume, though the actual size depends on the formatting settings and volume. NTFS keeps track of which clusters belong to which files.

At the centre of NTFS is a special structure called the **Master File Table (MFT)**. Think of it as NTFS's catalogue. There is a record for each file and directory, containing or pointing to important information such as the name, size, timestamps, permissions and data locations. For many files the actual contents are elsewhere on the volume, and the MFT record identifies where they are stored. Some sufficiently small data may reside within MFT records.

User opens `F:\Class\week1.txt`

↓ Windows asks NTFS to find the file

**Master File Table (MFT)**

Record for `week1.txt`
Size · dates · permissions · data locations

INDEX / METADATA

↓ NTFS locates allocated clusters

Cluster ACluster BCluster CFree cluster

Simplified conceptual diagram. Real NTFS implementation details are more complex, and files may occupy different numbers of clusters.

**Why does this matter?** When the student double-clicks a document, File Explorer does not search raw SSD memory blindly. Windows uses the file-system records to find that file and its data. If the records or underlying media are damaged, files may become inaccessible even if some of their contents are still physically present.

### NTFS permissions: what can a user do?

NTFS supports **file and folder permissions**, using access-control lists (ACLs). Each file or folder has security information indicating which users and groups are allowed or denied particular actions. An administrator can grant one group **Read** and another group **Modify**, for example. These settings are enforced by Windows when access is attempted.

Example: departmental folder permissions

A folder named `F:\Projects` is created on an NTFS volume. The **ProjectTeam** group is granted Modify. The **Auditors** group is granted Read & execute. Team members can typically read, create, edit and delete files within their allowed scope, while auditors can open files but not change them. The exact effective access also depends on permission inheritance, other group memberships, and any explicit Deny entries.

Folders often **inherit permissions** from their parent folder, so an administrator does not need to configure every new file separately. These are the same Windows security concepts students encountered in the local-users, groups and NTFS-permissions lessons.

### Other NTFS capabilities worth recognizing

**Metadata journaling**

NTFS records important file-system metadata changes to help recover a consistent file-system structure after an interrupted operation. This does *not* mean NTFS is a backup or can always recover deleted files.

**Large files**

NTFS handles very large individual files—useful for virtual machine images, video files and backups. FAT32 has a commonly encountered individual-file limit of 4 GiB minus 1 byte.

**Compression and quotas**

NTFS has optional built-in file compression and disk quotas. These are useful administration features, but they are not part of the simple-volume lab.

**Encryption support**

NTFS supports file-system encryption capabilities on supported Windows editions. This is distinct from BitLocker, which encrypts an entire volume and is a different layer of protection.

### What NTFS does *not* do

NTFS cannot protect a file if the entire disk fails and no backup exists. NTFS permissions do not physically prevent an attacker with full offline access to a drive from bypassing ordinary Windows access checks; encryption is used to address different risks. NTFS also does not automatically combine separate disks or make redundant copies of every file. Those belong to other storage and protection topics.

**Exam-ready distinction:** **NTFS is the file system**. **GPT is the partition style**. **F: is the drive letter**. **OSYS-LAB is the volume label**. A student should be able to explain each independently.

06 / FILE-SYSTEM CHOICES

## Why NTFS instead of FAT32 or exFAT?

Different devices and operating systems use different file systems. Windows supports several choices, but not all provide the same features. For this class, learn what each name means and why NTFS is the right default for the new Windows 11 practice volume.

| File system | Typical reason for using it | Important limitation / distinction |
| --- | --- | --- |
| **NTFS** | Windows 11 system drives and internal data drives; rich permissions and metadata | Not always natively writable by every non-Windows device |
| **FAT32** | Compatibility with older devices and certain firmware/boot uses | Cannot store one file of 4 GiB or larger |
| **exFAT** | Portable USB drives and removable media used between different systems | Does not provide NTFS-style file ACLs or metadata journaling |

Consider a removable USB stick you want to use with several different types of devices: exFAT might be appropriate. But when your goal is an internal Windows 11 data drive, and you want Windows folder permissions, **NTFS is the normal choice**.

Some Windows editions and scenarios also support more advanced storage file systems. They are intentionally outside this introductory lesson. The essential objective is understanding and creating an ordinary NTFS simple volume.

07 / PARTITION STYLE

## What does initializing a disk mean? Why choose GPT?

When Windows first discovers a completely blank disk, it may display the disk as **Unknown** and **Not Initialized**. It knows a device exists and can see its capacity, but no Windows-recognized partition layout has been established. **Initialization** establishes a partitioning scheme so the system can track partitions on that disk.

### GPT

**GUID Partition Table**. Modern partition layout used by current Windows systems. Supports very large disks and many partitions. **Choose GPT for our new 2 GB data disk.**

### MBR

**Master Boot Record**. Older partitioning method commonly associated with legacy systems and older boot arrangements. Has practical partitioning and capacity limitations.

After initialization, the disk may show as **Online, Basic, GPT** with all of its space **Unallocated**. This is normal: GPT initialization does not, by itself, create your data volume or format it as NTFS. You still need a partition/volume and file system.

1**New hardware recognized**Disk exists; perhaps unknown/not initialized

2**Initialize GPT**Partition structure established

3**New Simple Volume**Use part or all of the unallocated space

4**Format NTFS**Create the file-system structures

5**Assign F: and verify**Access in File Explorer

**Critical safety rule:** Initialization is for a *new, blank* disk. Never initialize a disk that contains files just because Windows reports a problem reading it. In this course, change only the small practice disk that you personally added to the VM.

08 / WINDOWS 11 TOOL

## How to read Disk Management

**Disk Management** is a graphical Windows administrative utility for examining disks, their partition layout, volumes and available space. It helps you initialize blank disks, create and format simple volumes, assign drive letters and perform certain resizing tasks. Open it with **Win + X → Disk Management**, by searching *Create and format hard disk partitions*, or by running `diskmgmt.msc`.

Disk Management — conceptual layout● ● ●

Volume

Layout

Type

File System

Status

(C:)

Simple

Basic

NTFS

Healthy

**Disk 0**Basic · Online

**Windows (C:)**NTFS · Healthy

**Disk 1**Unknown · Not initialized

**2 GB Unallocated**New student practice disk

This is a teaching illustration, not an authentic Windows screenshot. Students' actual disk numbers, existing partitions, drive letters and capacities may differ.

### Two sections of the window

The **upper list** describes recognized volumes with information such as drive letters, file systems, status and capacity. The **lower graphical view** shows individual disks (Disk 0, Disk 1…) and the regions of each disk. The lower view is especially important when deciding where unallocated space exists.

The Windows 11 system disk is often Disk 0, but **never rely on the number alone**. Identify the correct new disk using its size and context; the practice disk should be approximately 2 GB, not the larger system drive. Disk Management may use black bars for unallocated space and blue bars for existing primary partitions.

### Status words you'll see

| Status | Meaning in plain language |
| --- | --- |
| Unknown / Not Initialized | The disk is detected, but no recognized partition style is set. |
| Online | Windows has the disk available for normal access. |
| Unallocated | Space is not currently assigned to a partition/volume. |
| Healthy | Windows currently considers the volume's status normal; this is not a guarantee against future failure. |
| NTFS | The volume has been formatted with the NTFS file system. |

09 / CREATING USABLE STORAGE

## The New Simple Volume Wizard and formatting

A **simple volume** uses space from one disk. For a basic disk, the wizard typically creates a corresponding data partition and lets you configure its size, drive letter and file system. We are deliberately keeping the lab to one disk and one simple NTFS volume—no legacy spanned or striped volumes.

### What each wizard screen is asking you

**1 · Specify volume size**

How much of the unallocated space should this volume use? For the main lab, accept the maximum size so the full new 2 GB disk becomes one volume. Using less would leave some disk space unallocated.

**2 · Assign drive letter or path**

Select an available letter (for example, F:). The particular letter may differ between VMs, especially if extra DVD drives already use letters. A letter is merely the path Windows uses to reach the volume.

**3 · Format the partition**

Choose **NTFS** so the volume can store Windows files and support NTFS features. Provide a descriptive volume label such as `OSYS-LAB`.

**4 · Allocation unit size**

Leave the setting at **Default**. It controls the cluster size used by the new file system. Tuning it is not necessary for our beginner lab.

**5 · Quick format**

Leave **Perform a quick format** selected. Windows writes the file-system structures required for the new practice volume without a lengthy full scan.

**6 · Confirm and finish**

Review the target disk, volume size, file system and letter. After completion, Disk Management should show the new volume as Healthy (NTFS), and File Explorer should show its drive letter.

### Quick format versus full format

A **quick format** establishes a new file-system structure without processing all the volume's storage in the manner of a full format. A **full format** takes longer and, on current Windows versions, also performs additional media processing. For a tiny blank virtual training disk, quick format is the suitable choice. Neither option is a substitute for a verified secure-erasure procedure when disposing of sensitive drives.

**Never reformat an existing volume casually.** Formatting changes its file-system structures and is a data-loss operation from an administrator's point of view. Lab steps must only affect the new, deliberately blank practice volume.

### What should happen when you finish?

In File Explorer under **This PC**, you should see something similar to **OSYS-LAB (F:)**. You can create a folder called `ClassNotes`, make a text file, save it, close it and reopen it. That simple test confirms that the virtual disk was recognized, partitioned, formatted and made accessible.

10 / HOW USERS ACCESS VOLUMES

## Drive letters and NTFS folder mount points

Most users think of their storage as **C:**, **D:** and **F:**. These are **access paths** assigned to volumes, not separate physical disks. A single disk can contain several volumes with different drive letters, and some volumes have no drive letter at all.

### Option 1: ordinary drive letter

The new disk contains a volume Windows exposes as `F:`. A student saves `F:\ClassNotes\test.txt`. The entire path identifies a file stored on that NTFS volume.

### Option 2: mounted NTFS folder — demonstration

Windows can also make a separate volume accessible through an **empty folder on an NTFS volume**. For example, suppose Windows uses `C:\AdditionalStorage` as a folder mount point for the new volume. Files saved inside that path are stored on the **additional disk**, not as regular file content consuming equivalent space in the host folder's original C: volume.

**Windows C: volume**

C:\Windows

C:\Users

C:\AdditionalStorage ↗

access redirected →

**Additional NTFS volume**

Physical or virtual Disk 1

Files actually stored here

A folder mount point does not join two disks into a spanned volume, create extra capacity on C:, or make a backup. It provides a second path to a separate volume. The following walkthrough uses only the extra practice disk; never modify the Windows system partition.

**What makes this different from a shortcut?**
A shortcut is a link file that Explorer can follow. A **volume mount point** is a volume access path managed by Windows: applications can open `C:\LabStorage\notes.txt` and work with the file on the second volume without needing its drive letter.

### Instructor demonstration: mount the extra disk at C:\LabStorage

**Before you begin:** Keep the original Windows C: volume unchanged. Use a separate, formatted NTFS practice volume (for example the 2 GB volume you created earlier). Sign in with administrative rights. This demonstration also works if the practice volume already has a drive letter such as F:.

1. **Create an empty folder on C:** Open File Explorer, go to `C:\`, and create `LabStorage`. The result is `C:\LabStorage`. Confirm it contains no files.
2. **Open Disk Management:** Press `Win` + `X` and select **Disk Management**, or run `diskmgmt.msc`.
3. **Identify the correct volume:** Find the **additional small practice volume** by its size and label. Do *not* right-click C:, EFI, Recovery, or the underlying system disk.
4. **Open its access-path settings:** Right-click the practice *volume* and choose **Change Drive Letter and Paths**, then **Add**.
5. **Choose the folder path:** Select **Mount in the following empty NTFS folder** and browse to `C:\LabStorage`. Click OK to complete the assignment.
6. **Prove where files go:** In File Explorer, open `C:\LabStorage` and create `mount-test.txt`. If the volume also still has F:, open `F:\` and confirm you see the same file. It is *one volume with two access paths*, not two copies.

**Access path A**

`F:\mount-test.txt`
Drive-letter path

**Access path B**

`C:\LabStorage\mount-test.txt`
Folder mount path to the *same* file

**Optional extension:** Once you prove that the mount point works, you may remove the practice volume's F: letter in **Change Drive Letter and Paths** and continue using `C:\LabStorage`. Avoid changing drive letters that applications or Windows depend on. If you later remove the folder mount path, the volume's files are not deleted; only that access route is removed.

**Remember:** The empty host folder must be on an NTFS volume. In this course, the mounted practice volume is also NTFS. If a folder mount option is unavailable, confirm the folder is empty, file systems are appropriate, and you are working as an administrator.

10B / ADMINISTRATOR CHECKS

## Inspecting storage with PowerShell and checking NTFS

Disk Management is useful when you want a visual map of storage. Command-line tools are useful when a technician needs a quick inventory or a diagnostic result. These three **read-only or scanning** commands help answer different questions. Open **Windows PowerShell as administrator** for the demonstration.

### 1. `Get-Volume` — what volumes can Windows recognize?

A **volume** is the logical area that holds a file system. Run this PowerShell cmdlet to inspect properties such as the volume label, drive letter, NTFS/exFAT file system, capacity, remaining space and health status. It is a way to verify the practice volume without opening File Explorer.

```
Get-Volume
```

**What to look for:** Your practice data volume might show `F` under DriveLetter, `NTFS` under FileSystem and the label you supplied when formatting. Some Windows partitions have no drive letter, so not every item is a visible drive in File Explorer. The command shows information; it does not change storage.

### 2. `Get-Partition` — how is disk space divided?

A **partition** is a defined region of disk space. `Get-Partition` shows the partition number, associated disk number, drive letter when assigned, size, offset and type. Compare this output with the partition rectangles in Disk Management.

```
Get-Partition
```

**What to look for:** Disk 0 commonly contains Windows, EFI and Recovery partitions; the extra basic practice disk usually has one data partition or several if you divided it earlier. This reinforces that **one disk can contain multiple partitions** and **not every partition has a drive letter**.

**Legacy dynamic-disk note:** In the instructor's demonstration, one extra practice disk had been converted to a *dynamic disk*. Microsoft's modern Storage PowerShell commands have limitations with legacy dynamic-disk objects. For example, `Get-Disk` deliberately does not return dynamic disks, and `Get-Partition` may not give a complete view of their volumes. Disk Management or `diskpart` → `list disk` / `list volume` may show more. Continue using **basic GPT disks** for this introductory course rather than converting disks to dynamic.

### 3. `chkdsk F: /scan` — does NTFS report file-system problems?

**CHKDSK** means *Check Disk*. It examines file-system structures, looking for issues such as inconsistent metadata. With the `/scan` option on NTFS, it performs an **online file-system scan**, so the volume normally stays available while Windows checks it. This is different from creating a volume, formatting it or scanning for malware.

```
chkdsk F: /scan
```

**Breakdown:** `chkdsk` calls the disk-checking tool; `F:` identifies the volume to inspect; `/scan` requests the NTFS online scan. **F: is only an example:** if your practice volume is `M:`, use `chkdsk M: /scan`. If you removed the practice volume's drive letter for a folder-mount demonstration, assign a temporary drive letter before using this beginner-friendly example.

**Reading the result:** A clean scan may report that Windows examined the file system and found no problems. If issues are reported, record the message; do not automatically run destructive commands. `/scan` checks *NTFS file-system consistency*. It is **not** a test of physical SSD health, not a guarantee that the disk cannot fail, and not a substitute for backups.

### Compare the three commands

| Command | Question it answers | Changes files or partitions? |
| --- | --- | --- |
| `Get-Volume` | Which logical volumes and file systems can Windows report? | No, information only |
| `Get-Partition` | Which partitions can Windows report on disks? | No, information only |
| `chkdsk F: /scan` | Does the F: NTFS volume show file-system consistency problems? | Online diagnostic; may perform limited online handling of issues |

**Suggested video wrap-up:** Show the two access paths to the same file, run `Get-Volume`, run `Get-Partition`, then run `chkdsk F: /scan` on the *practice* NTFS volume. Students should be able to explain what each tool reveals, not memorize every output column.

11 / CAPACITY

## Why do disk sizes look different? What about shrinking or extending?

### GB versus GiB

Manufacturers and many storage-management interfaces express capacity using decimal units: **1 GB = 1,000,000,000 bytes**. Binary units are different: **1 GiB = 1,073,741,824 bytes**. This helps explain why a disk sold or provisioned in one unit can appear with a different numerical value in another interface. Other small differences come from partition and file-system overhead.

For a virtual disk provisioned as exactly 2 GiB, the underlying byte count is about 2.147 billion bytes. If it is provisioned as exactly 2 decimal GB, it represents about 1.863 GiB. Different tools and settings may use or display the terms differently; compare actual capacity and the context, not just the letters.

### Can a volume change size?

Sometimes. **Shrink Volume** reduces an existing volume and produces unallocated disk space. **Extend Volume** increases a volume when suitable unallocated space is available. In the standard Disk Management workflow, a basic NTFS volume normally requires unallocated space **immediately to its right on the same disk** to extend it through the graphical interface. Shrinking may be limited by files Windows cannot move.

This is useful background knowledge but not a requirement to practice on the system disk. Students should learn to read the difference between free space and unallocated space before attempting any resizing.

12 / WORKED EXAMPLE

## Follow a new 2 GB disk from Proxmox to File Explorer

Imagine a student is at home, connected to an authorized lab environment, and opens a Windows 11 VM that already has a working C: system volume. The student is authorized to add an extra small disk in Proxmox. The goal is to create a new Windows storage volume while leaving the original Windows disk untouched.

1

### Proxmox — add disk hardware

A second virtual disk of approximately 2 GB is added to the correct Windows 11 VM. This corresponds to connecting an additional storage device in a real computer.

2

### Windows — identify the added disk

Disk Management displays a new, small disk in addition to the Windows system disk. If it is unknown/not initialized, the student verifies its size and selects GPT initialization. If already initialized, skip that step rather than reinitializing it.

3

### Disk Management — allocate its space

The disk's unallocated area becomes a simple volume using the New Simple Volume Wizard. This is where Windows establishes the usable data partition.

4

### Format the new volume as NTFS

Formatting creates the NTFS structures used to track filenames, folders, free space, metadata and permissions. Assign the label OSYS-LAB and an available drive letter.

5

### File Explorer — prove it works

The student creates a folder and test file on the new volume, closes File Explorer, reopens it, and confirms the file is still present. This verifies real use of the new storage.

**What the example teaches:** The exact same new disk passes through multiple administrative stages. A detected disk is not yet a formatted volume. A formatted volume is what lets Windows store a normal folder and file. The detailed click-by-click instructions and required screenshots belong in the **separate remote hands-on lab**.

13 / SAFETY AND TROUBLESHOOTING

## Common problems and how to reason about them

| What you see | Possible explanation | What to check |
| --- | --- | --- |
| New disk does not appear in File Explorer | It may not be initialized, partitioned, formatted or assigned a letter. | Open Disk Management, inspect the new disk and its volume status. |
| New disk does not appear in Disk Management | Virtual hardware may not yet be attached/detected. | Confirm the disk was added to the correct Proxmox VM. Use Action → Rescan Disks or restart the VM if appropriate. |
| Disk is **Offline** | Windows has detected the device but is not currently making it available. | Identify the correct new disk, then investigate its status before making changes. |
| New volume received D: or G: instead of F: | Drive letters depend on what is already allocated, including CD/DVD devices. | Use an available letter; avoid changing the Windows system drive. |
| Disk shows **Unallocated** after GPT | GPT initialization is complete but no data volume has been created. | On the new practice disk's unallocated space, start New Simple Volume. |
| Cannot extend a volume | Required contiguous unallocated space may be missing. | Inspect where unallocated space sits in the lower graphical view. |

**Before making a destructive change:** Ask yourself: Am I on the correct VM? Is this the new 2 GB practice disk? Does the selected disk already contain Windows, recovery partitions or any important files? If anything is uncertain, *do not click Initialize, Delete Volume or Format*.

14 / SELF-ASSESSMENT

## Review questions with explanations

Try answering each question before opening the explanation. These are study questions—not an additional assignment.

1. What is the main difference between RAM and storage?

RAM is temporary working memory for running programs; persistent storage retains operating systems, applications and files after the computer is powered off.

2. Why does Windows need a file system?

It needs rules and data structures to name, organize, locate, track and protect files on a volume. Raw disk capacity is not enough for ordinary folder/file operations.

3. What does NTFS stand for, and what does it do?

New Technology File System. It is Windows' widely used file system for organizing files, tracking their location/metadata and providing features such as ACL permissions and metadata journaling.

4. What is the Master File Table?

The MFT is a key NTFS data structure that maintains records about each file and directory, including information that allows Windows to locate and manage file data.

5. Is GPT the same as NTFS?

No. GPT defines the disk's partition layout. NTFS defines how files and folders are organized within a formatted volume.

6. What does unallocated space mean?

Disk space not currently assigned to a partition/volume. It is different from empty space inside an existing NTFS volume.

7. Does deleting a text file create unallocated space?

Normally no. The deleted file releases capacity within its existing volume, increasing free space. The partition and volume remain.

8. What is a simple volume?

A volume using storage space from one disk. It is the type students create on their new 2 GB practice disk.

9. Why should the practice volume use NTFS rather than FAT32?

NTFS is the usual Windows internal-volume choice and supports Windows file/folder ACL permissions, large files and other administrative features. FAT32 is an older compatibility-oriented file system with a 4 GiB-minus-1-byte individual-file limit.

10. Why might F: not be available on your VM?

Windows may already have allocated that letter to an optical drive or another volume. Select an available letter; it does not have to match another student's VM.

11. What happens when a volume is formatted?

Windows creates the structures for the selected file system, such as the metadata and space-tracking structures needed for NTFS. Formatting an existing populated volume must be treated as a data-loss operation.

12. How does NTFS protect a department's files?

It stores access control information for files and folders. Windows uses that information alongside the user's identity and group memberships to decide what actions are permitted.

13. What is an NTFS folder mount point?

A method of accessing a separate volume through an empty folder on an NTFS volume rather than solely through a drive letter. It does not merge the two disks into one volume.

14. Why might you see a slightly different capacity in Windows?

Storage tools sometimes differ in GB/GiB units, and partition/file-system structures occupy some capacity. Check the actual disk and its displayed size before making changes.

15. A student sees Disk 0 with EFI, Windows (C:) and Recovery, and Disk 1 with 2 GB unallocated. Which disk should they use?

Only Disk 1, the new small practice disk. Disk 0 contains the operating system and its supporting partitions and must not be changed for this exercise.

16. If F: and C:\LabStorage show the same file, did Windows copy the file?

No. Both paths can refer to the same NTFS volume. The mount point provides another access path; it does not duplicate file content or combine disk capacity.

17. What is the difference between Get-Volume and Get-Partition?

`Get-Volume` inspects logical storage volumes and their file systems. `Get-Partition` inspects defined partition regions and their disk associations. Both are inspection commands.

18. What does chkdsk F: /scan actually check?

It requests an online NTFS file-system scan of the F: volume for consistency issues. It does not measure physical SSD health or replace backups. Replace F: with the assigned drive letter on your own practice volume.

15 / KEEP FOR REVISION

## Essential storage glossary

| Term | Plain-language definition |
| --- | --- |
| HDD | Hard disk drive: magnetic storage with spinning platters. |
| SSD | Solid-state drive: storage based on flash-memory chips without moving platters. |
| Virtual disk | Storage device presented to a VM by its hypervisor, such as Proxmox. |
| Partition | Defined region on a disk, described by its partition table. |
| GPT | GUID Partition Table: modern disk partitioning style. |
| MBR | Master Boot Record: older disk partitioning style. |
| Volume | Logical storage area that can carry a file system. |
| Simple volume | Volume that uses storage from one disk. |
| File system | Rules and structures Windows uses to organize files and metadata. |
| NTFS | New Technology File System: common Windows file system with ACL permissions, metadata management and journaling. |
| MFT | Master File Table: core NTFS structure with records for files and directories. |
| Cluster | Allocation unit used by the file system to manage storage space. |
| Formatting | Preparing a volume with the required file-system structures. |
| Drive letter | Letter access path to a volume, for example F:. |
| Volume label | Friendly name attached to a volume, for example OSYS-LAB. |
| Free space | Unused capacity within an existing volume. |
| Unallocated space | Disk capacity not assigned to a partition/volume. |
| ACL | Access Control List: entries specifying allowed or denied access to a file or folder. |
| Mount point | Folder path that makes another volume accessible. |
| Folder mount point | An empty NTFS folder that serves as an access path to a separate volume. |
| Get-Volume | PowerShell cmdlet used to inspect volume information such as file system, label and size. |
| Get-Partition | PowerShell cmdlet used to inspect partitions and their disk associations. |
| CHKDSK | Windows file-system checking tool; /scan requests an online NTFS check. |

## Sources and further reading

These notes use standard Microsoft terminology, simplified for first-year students. The diagrams are conceptual teaching illustrations rather than screenshots of a specific student's VM.

1. [Microsoft Learn — Initialize New Disks](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/initialize-new-disks) (GPT, Disk Management, simple volumes)
2. [Microsoft Learn — NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview) (capabilities and role of NTFS)
3. [Microsoft Learn — Master File Table](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table) (MFT records and file metadata)
4. [Microsoft Learn — File System Functionality Comparison](https://learn.microsoft.com/en-us/windows/win32/fileio/filesystem-functionality-comparison) (NTFS, FAT32, exFAT)
5. [Microsoft Learn — File Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights) (ACLs and permissions)
6. [Microsoft Learn — Extend a Basic Volume](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/extend-a-basic-volume) (requirements for extending)
7. [Microsoft Learn — About Volume Management](https://learn.microsoft.com/en-us/windows/win32/fileio/about-volume-management) (mounted folders and volumes)
8. [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/) (virtual machines and virtual disks)
9. [Microsoft Learn — Mount a Drive in a Folder](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/assign-a-mount-point-folder-path-to-a-drive) (Disk Management steps for NTFS folder mount points)
10. [Microsoft Learn — Get-Volume](https://learn.microsoft.com/en-us/powershell/module/storage/get-volume) (Volume inspection through PowerShell)
11. [Microsoft Learn — Get-Partition](https://learn.microsoft.com/en-us/powershell/module/storage/get-partition) (Partition inspection through PowerShell)
12. [Microsoft Learn — Get-Disk](https://learn.microsoft.com/en-us/powershell/module/storage/get-disk) (Legacy dynamic-disk limitation)
13. [Microsoft Learn — CHKDSK](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk) (NTFS online /scan parameter)

**End of study notes**

Next step: complete the separate *Windows 11 Storage — Remote Hands-On Lab*. Use the lab for the actual click-by-click instructions, screenshots and submission requirements.

[↑ Return to top](#top)

