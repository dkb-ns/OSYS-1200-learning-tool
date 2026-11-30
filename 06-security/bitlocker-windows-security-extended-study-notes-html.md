# BitLocker Windows Security Extended Study Notes

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# A stolen drive. A secure workstation.

Extended student study notes on encryption, BitLocker, TPM, recovery keys, the Windows 11 GUI practical, Microsoft Defender, and everyday Windows Security administration.

Based on corrected 25-slide class deck18 study sectionsSelf-contained / offline-friendlyNo PowerShell remoting

STUDY GUIDE[Encryption](#encryption)[TPM](#tpm)[Proxmox lab](#disklab)[BitLocker GUI](#gui)[Defender](#defenderscans)[Review questions](#review)

## Jump to a topic

[01 · The lost laptopWhy encryption matters](#story)[02 · Encryption fundamentalsData, ciphertext and keys](#encryption)[03 · What BitLocker protectsDrive types and Windows editions](#bitlocker)[04 · TPM explainedHardware and keys](#tpm)[05 · Passwords and recoveryNormal unlock vs emergency](#keys)[06 · Prepare the virtual diskProxmox and Disk Management](#disklab)[07 · Encrypt using GUIComplete practical walkthrough](#gui)[08 · Lock and verifyProof of protection](#verify)[09 · Limits of encryptionLayered protections](#limits)[10 · Windows SecurityDashboard areas](#windowssecurity)[11 · Defender scan typesQuick, Full, Custom](#defenderscans)[12 · Protection HistoryInvestigate detections](#history)[13 · SmartScreenUntrusted downloads](#smartscreen)[14 · Device protectionTPM, Secure Boot](#devicesecurity)[15 · Windows UpdatePatches and intelligence](#updates)[16 · Lab evidenceStudent checklist](#studentlab)[17 · Review questions12 expandable answers](#review)[18 · SourcesMicrosoft and disclosure](#references)

Part 1 · Why encryption matters

## The lost laptop: what is actually at risk?

Chris reports that a laptop containing customer information was lost on the bus. Maya, the IT technician, needs to determine whether someone can read the files.

From the class presentation · Slide 2: A laptop is lost; what happens to the files?

A Windows sign-in password helps control access to a running Windows installation, but it does not by itself encrypt the storage device. When a drive is unencrypted, someone with physical access may attach it to another computer and read files offline, subject to other protections.

### Without BitLocker

Someone may bypass the original Windows login by connecting an unencrypted drive to another system. Confidential documents may be exposed.

### With BitLocker

The physical drive may still be detected, but a **locked encrypted volume's contents remain protected** without an authorized unlock or recovery method.

Important qualification: encryption protects locked data at rest. It cannot protect files from someone already using an authorized, unlocked session.

Part 2 · Fundamentals

## Encryption, plaintext, ciphertext, and keys

From the class presentation · Slide 3: Readable file becomes encrypted data

**Plaintext** is readable original information. **Encryption** uses an algorithm and a secret key to transform plaintext into **ciphertext**, which appears unreadable without the appropriate key. With authorized access, decryption makes the original contents available again.

Employee\_List.xlsx
Readable data→Encryption algorithm + key→Ciphertext stored on disk

BitLocker uses volume encryption, so Windows can transparently read and write files after the volume has been unlocked. A user typically continues working with familiar folders and applications; the protection matters especially when the drive is offline or locked.

**Encryption is not the same as hiding a drive.** The hardware can still appear in Disk Management, and an attacker may erase or reformat it. What encryption prevents is unauthorized reading of protected contents while locked.

Part 3 · BitLocker

## What BitLocker protects and where it is available

From the class presentation · Slide 5: Operating-system, fixed-data and removable drives

BitLocker is Microsoft’s drive-encryption technology. It can protect the Windows operating-system volume (usually `C:`), other fixed data volumes (our classroom `E:` drive), and supported removable devices using BitLocker To Go.

| Volume type | Typical purpose | Class relevance |
| --- | --- | --- |
| Operating system (`C:`) | Protect Windows and its data at rest | Explain; do not encrypt our production classroom system volume |
| Fixed data (`E:`) | Protect business files on a separate volume | **Our practical lab**: create and encrypt a new 5 GB virtual disk |
| Removable media | Protect data taken between computers | Awareness example |

Full BitLocker administration is available in supported Windows 11 editions such as Pro, Education and Enterprise. Windows 11 Home may offer device encryption on compatible hardware, but not the same full BitLocker management experience.

Part 4 · Hardware protection

## What does the TPM actually do?

From the class presentation · Slide 6: TPM and the Windows boot chain

**TPM** means *Trusted Platform Module*. It is a hardware-backed or virtualized security component that helps protect key material and can record measurements relevant to startup integrity. For operating-system drive protection, BitLocker often relies on a TPM-based protector to support secure unlocking during startup.

### BitLocker

**Encrypts and decrypts the volume's data.** It provides the data-at-rest protection.

### TPM / vTPM

**Helps protect the keys and startup trust conditions.** The TPM itself is not the disk encryption engine.

Our class exercise uses a separate `E:` fixed data volume with a **password protector**; it does not require us to configure a Proxmox virtual TPM solely for that data-volume exercise.

Part 5 · Recovery

## Unlock passwords, recovery passwords, and key storage

In our lab, students use a chosen password for everyday unlocking. Separately, BitLocker provides a **48-digit recovery password** that can restore access if the usual unlock method is unavailable.

### Normal unlock

Enter the configured password to access the encrypted data volume in normal use.

### Recovery

Use the securely stored recovery password when the normal protector cannot be used.

The recovery password is sensitive security information. Save it in an approved, controlled location **outside the encrypted drive**. Do not include it in screenshots, public posts, or  submissions.

Different Windows sign-in and management setups may offer different save locations in the BitLocker wizard. If all valid unlock and recovery methods are lost, the encrypted data may become inaccessible.

Part 6 · Guided practical

## Lab A — Add and prepare the Proxmox data disk

Goal: attach a new 5 GB virtual disk without disturbing the existing Windows 11 installation, then create a functioning NTFS volume.

From the class presentation · Slide 9: New secondary disk in Proxmox hardware

From the class presentation · Slide 10: New disk moves from unallocated space to formatted E: volume

1. Open your Windows 11 Staff PC VM in **Proxmox VE**. Select **Hardware → Add → Hard Disk**.
2. Select appropriate storage and bus settings for your classroom VM, and add a new disk of approximately **5 GiB**. Do not change the existing Windows system disk.
3. In Windows, run `diskmgmt.msc` to open **Disk Management**. Rescan disks if the newly added disk is not shown.
4. Identify the new disk by its approximate size. Confirm it is the new disk, not the Windows disk. Bring it online if necessary.
5. Initialize it using the **GPT** partition style.
6. Right-click the unallocated space and select **New Simple Volume**. Follow the wizard to create the partition.
7. Assign an unused letter such as `E:`, choose **NTFS**, and complete the format.
8. Open File Explorer, create `E:\ReadMe.txt`, and type: “This file existed before encryption.” Verify it opens successfully.

**Safety check:** Make sure the disk number, drive size, and target drive letter match the newly added disk. Never initialize, format, or encrypt the existing Windows `C:` disk as part of this lab.

Part 7 · Guided practical

## Lab B — Turn on BitLocker using the Windows GUI

From the class presentation · Slide 12: Start BitLocker through File Explorer or Control Panel

From the class presentation · Slide 14: Choose the encryption scope and encryption mode

This lab uses graphical tools. PowerShell is **not required** to enable the encryption.

1. Open **File Explorer → This PC**.
2. Right-click the new `E:` volume; choose **Show more options** if necessary, then **Turn on BitLocker**. Alternatively, use Control Panel → BitLocker Drive Encryption.
3. In the BitLocker wizard, select **Use a password to unlock the drive** if available under your edition and policy.
4. Enter and confirm a suitable classroom password. Keep it available for the demonstration, but do not publish it.
5. Choose a secure permitted method for **backing up the recovery password**. Store it outside `E:`.
6. For our newly created, empty virtual disk, select **Encrypt used disk space only**.
7. For a fixed drive intended to stay with modern Windows, select the **new encryption mode** (XTS-AES), if that choice is presented.
8. Click **Start encrypting**. Wait until encryption completes, then confirm the drive reports protection.
9. Open the original `ReadMe.txt` file while the drive is unlocked to confirm encryption did not erase it.

**Why these choices?** Used-space-only encryption is suitable for a new empty teaching disk. A previously used disk may warrant different treatment. The exact wizard options depend on the Windows build and organizational policy.

Part 8 · Prove the result

## Lab C — Lock, unlock, and verify that data survives

From the class presentation · Slide 15: Locked and unlocked volume states

1. With the drive unlocked, confirm `E:\ReadMe.txt` opens.
2. Close any open files or File Explorer windows using the volume.
3. Lock the drive using an available management action, or restart with automatic unlock disabled so the fixed data drive starts locked.
4. Observe that Windows may still detect the volume while its **protected file contents** are unavailable.
5. Unlock with the password and open `ReadMe.txt` again.
6. Optionally verify status from an elevated shell:

```
manage-bde -status E:
```

**Expected outcome:** the files exist before and after encryption; they cannot be read through the locked encrypted volume; they become accessible again following an authorized unlock.

If the drive cannot lock because files are in use, close applications using it and retry. Do not force an abrupt shutdown of the VM to make the demonstration work.

Part 9 · Defense in depth

## What BitLocker does not protect against

Different Windows protections solve different problems. BitLocker is excellent for protecting data at rest but should not be confused with other controls.

| Protection | Problem it addresses | What it does not replace |
| --- | --- | --- |
| **BitLocker** | Reading a locked disk without an authorized protector | Backups, antivirus, file permissions |
| **NTFS permissions** | Controlling authorized access to files after the drive is unlocked | Encryption against offline disk theft |
| **Backups** | Recovering information after corruption, deletion, or loss | Preventing unauthorized reading |
| **Microsoft Defender** | Detecting, blocking, or responding to malicious files and behaviour | Encryption and backup |

Ask: “If ransomware runs inside an unlocked Windows session, does BitLocker automatically prevent it from accessing the user's files?” **No.** That is why organizations use multiple layers of protection.

Part 10 · Windows Security

## Windows Security: where an administrator starts

From the class presentation · Slide 18: Windows Security areas and protection status

Windows Security is a central application for checking multiple Windows protection features. It is **not** one single defense. On a real VM, available categories and status indicators may vary.

| Windows Security area | What to look for |
| --- | --- |
| Virus & threat protection | Antivirus protection status, scans, security intelligence updates and detection history |
| Account protection | Sign-in and account-related protection options |
| App & browser control | SmartScreen, reputation-based checks and potentially unwanted applications |
| Device security | Secure Boot, TPM and hardware-backed protections where supported |
| Firewall & network protection | High-level firewall status only; detailed rule creation is outside this lesson |

Open the actual application from Start by searching **Windows Security**, then inspect the displayed status instead of assuming all features are enabled in a Proxmox VM.

Part 11 · Defender scans

## Quick, Full, or Custom: choosing the right scan

From the class presentation · Slide 19: Corrected Microsoft Defender scan comparison

**Scenario:** An employee reports `invoice_2026.exe` in Downloads and asks whether it is safe to open. A **Custom Scan** of the particular file or its folder is the most directly relevant initial action.

| Scan | What it examines | When it is useful |
| --- | --- | --- |
| **Quick** | Common malware locations and active areas | Routine checks or initial general investigation |
| **Full** | Accessible files and running programs across the computer | Suspected wider infection and more thorough investigation |
| **Custom** | A selected file, folder or drive | One suspicious downloaded file or a specific folder |

Windows Security→Virus & threat protection→Scan options

**A clean scan is not proof that a file is safe.** Never open a suspicious file merely to test it. Follow your organization's reporting and verification process.

Part 12 · Investigation

## Protection History, detections, and safe decisions

From the class presentation · Slide 20: Illustrative Defender Protection History incident

In **Windows Security → Virus & threat protection → Protection history**, a technician can inspect reported events, actions, and affected files. A detection may already be quarantined or resolved; determine its actual status before responding.

1. **Inspect** what Defender reported and when.
2. **Verify** whether the item was blocked, quarantined, or remains active.
3. **Investigate** how it arrived and whether other symptoms exist.
4. **Follow policy** before restoring files or adding exclusions.
5. **Document** the incident and the verified result.

The presentation's detection is a teaching mockup, not an actual virus found in the class VM.

Part 13 · Reputation protection

## SmartScreen, unknown applications, and trusted installers

A downloaded installer can be digitally signed, unsigned, known, unknown or actively malicious. Microsoft Defender SmartScreen and other reputation-based controls help identify suspicious apps and websites, but are not perfect guarantees.

### Unsafe shortcut

Ignore a warning and run an unfamiliar installer simply because a user requested it.

### Technician workflow

Check the official publisher and source, validate the file, investigate warnings, and follow organizational software approval rules.

Explain **potentially unwanted applications (PUA)**: software may be undesirable or disruptive even when it is not classic malware. Don't reflexively disable SmartScreen to “make something install.”

Part 14 · Device trust

## Secure Boot, TPM, and core isolation

From the class presentation · Slide 22: Hardware-assisted protections in Windows

**Secure Boot** is intended to help prevent untrusted boot components from running during system startup. **TPM** supports hardware-backed key protection and integrity measurements. **Core isolation** refers to hardware-assisted virtualization security features, when available.

A Proxmox Windows 11 VM may expose different features depending on UEFI firmware, Secure Boot, vTPM and virtualization settings. Treat absent or greyed-out options as a configuration question, not automatically as proof that Windows is malfunctioning.

Part 15 · Maintenance

## Windows Update and antivirus security intelligence

From the class presentation · Slide 23: Before and after system patching

A computer can have BitLocker and antivirus enabled while still being exposed to vulnerabilities because updates are missing. Administrators manage **Windows operating-system updates** separately from **Defender security intelligence** updates, although both contribute to protection.

1. Open **Settings → Windows Update**. Check current update status.
2. Review pending updates, required restarts, and update history.
3. Open **Windows Security → Virus & threat protection** and locate the protection update/security intelligence information.
4. Verify the state again after approved updates and any required reboot.

During a classroom demonstration, inspect and explain updates rather than triggering disruptive installations unless the VM and available class time are suitable.

Part 16 · Student evidence

## What students should record after the practical

A short technical record is useful evidence of successful administration and supports 's documentation outcome.

* Confirmed the new Proxmox disk is approximately 5 GB and is separate from the Windows disk.
* Recorded the new disk and NTFS `E:` volume.
* Created and verified `E:\ReadMe.txt` before encryption.
* Enabled BitLocker using the Windows GUI.
* Stored the recovery password securely outside `E:`, without including the secret in evidence.
* Verified encryption and unlocked the drive successfully.
* Recorded one observation from the Windows Security dashboard or Defender scan choices.

**Evidence rule:** Screenshots may show a configured volume and protection status, but must not reveal passwords or recovery keys. Use a fictional or lab-safe test file only.

Part 17 · Check your understanding

## Practice questions with expandable answers

Try answering before revealing the explanation.

A stolen encrypted disk is connected to another PC. Does it become invisible?

No. The hardware may be detectable, but the locked BitLocker volume’s protected files are not readable without authorization.

What is the difference between plaintext and ciphertext?

Plaintext is readable information; ciphertext is the encrypted representation.

Does the TPM itself encrypt the hard drive?

No. BitLocker handles volume encryption. The TPM helps protect key material and supports startup trust checks.

Do we need a virtual TPM for the class E: drive?

Not for this lab’s password-protected fixed data volume.

Why must the recovery password be stored outside E:?

If the only recovery method is stored on the locked drive, it cannot be retrieved when needed.

For a new empty E: volume, which encryption scope is appropriate?

Encrypt used disk space only, as described in the class presentation.

Why create ReadMe.txt before encrypting?

It demonstrates that encryption protects existing data without erasing the volume.

What scan best targets one suspicious file in Downloads?

Custom Scan for that file or the containing folder.

Does a clean malware scan guarantee the file is safe?

No. Follow safe-source verification and organizational incident procedures.

Which technology is meant to recover files after accidental deletion?

Backup, not BitLocker or antivirus.

What does Windows Update contribute?

Installation of supported OS fixes and security patches, plus necessary restart and verification.

What is the difference between an illustrative slide mockup and a real alert?

A mockup teaches a concept; only the actual Windows Security application provides live VM status.

Part 18 · Sources and transparency

## Official documentation and lesson disclosure

* [Microsoft Learn — BitLocker documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
* [Microsoft Learn — Trusted Platform Module overview](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/trusted-platform-module-overview)
* [Microsoft Support — Windows Security](https://support.microsoft.com/en-us/windows/windows-security)
* [Microsoft Learn — Microsoft Defender Antivirus scans](https://learn.microsoft.com/en-us/defender-endpoint/schedule-antivirus-scans)

**Source basis:**  *BitLocker & Windows Security Storytelling* presentation, corrected Defender scan edition (25 slides). The narrative, sequence and diagram examples follow the presentation; additional explanatory study text provides context for revision.


