# Week5 Class2 Users Groups NTFS Permissions

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Users, groups and NTFS permissions

Today’s question

A user can sign in to Windows. Why might that person still be unable to edit a file?

Today’s work

Leave Audit Mode, review accounts, then connect local groups to file locations and NTFS permissions.

Remote participation

Watch the instructor’s VM, predict each result in chat, and record the evidence. Repeat the practical next in-person class.

1

## Slide 2

Our two-hour lesson

First hour

15 min: leave Audit Mode. 10 min: accounts and profiles. 20 min: local groups. 15 min: NTFS and the lab folder.

Second hour

10-minute break. 40 minutes of permissions demonstrations. 10 minutes for troubleshooting and an exit check.

By the end

Explain how an account’s group membership connects to NTFS permissions, and test whether a standard user can read or modify a file.

One example throughout: LabUser, OfficeStaff and OfficeDocs.

2

## Slide 3

Why technicians use Audit Mode

Preparation before user setup

Audit Mode opens Windows using the built-in Administrator so a technician can install drivers or applications and test the installation.

A useful demonstration

Install an approved application for all users, then return to OOBE and check whether the new user can run it.

Our scope

We are preparing this standalone Windows VM. A domain and a deployment server are unnecessary for this exercise.

Audit Mode prepares Windows before the normal user’s first sign-in.

3

## Slide 4

Leaving Audit Mode: the settings

1. Open the System Preparation Tool

If the window is closed, run C:\Windows\System32\Sysprep\sysprep.exe.

2. Choose the next startup experience

Select Enter System Out-of-Box Experience (OOBE). Leave Generalize unchecked for today’s same-VM exercise.

3. Restart and complete setup

Choose Reboot, select OK, and complete OOBE using the class account instructions. Confirm normal administrator access.

OOBE returns to user setup. It does not reinstall Windows.

4

## Slide 5

OOBE and Generalize have different jobs

OOBE

Runs the first-user setup experience, including the account and other choices presented by that Windows edition.

Generalize

Removes machine-specific information when preparing an installation for imaging and deployment to another computer.

Today’s decision

We are continuing with the same VM. Use OOBE and Reboot, with Generalize unchecked. Image capture is outside today’s lesson.

Equivalent command: sysprep.exe /oobe /reboot

5

## Slide 6

Which customizations carry forward?

Machine-wide changes

Drivers and desktop applications installed for all users normally remain. Verify the application from the new user’s session.

Personal settings

Wallpaper, preferences and per-user application installs belong to a particular profile. They do not automatically become every new user’s settings.

What we will prove

After OOBE, launch the prepared application and inspect the new profile. CopyProfile is a separate deployment topic.

Check the result instead of assuming every customization transfers.

6

## Slide 7

Accounts: identity and privilege

Identity: who signs in?

A local account exists on this PC. A Microsoft account or work/school account uses a different identity system.

Privilege: what may they do?

A standard user handles everyday work. An administrator can authorize protected system changes and manage other users.

Our lab accounts

Keep the working administrator account. Use a separate local standard account named LabUser for access tests.

A local account can be standard or administrator.

7

## Slide 8

An account and its profile

The account

Identifies the user and connects them to group membership and access decisions.

The profile

Holds the user’s personal environment, including settings and folders. Windows creates the local profile at first sign-in.

See the difference

Open Settings > Accounts to identify the signed-in user. In File Explorer, inspect the user folders under C:\Users and the current user’s Documents.

A profile folder’s name alone does not prove the user’s privileges.

8

## Slide 9

UAC: a request for elevation

A protected action

Right-click Command Prompt and choose Run as administrator. Windows evaluates whether elevated authority is required.

Expected comparison

With default policy, a standard user supplies administrator credentials. A normal administrator generally sees a consent prompt.

Our demonstration

Observe the application and publisher, then cancel. Use normal accounts after OOBE. The Audit Mode Administrator is a special context.

Policy can change the prompt. Record what actually appears.

9

## Slide 10

Why put users into groups?

The office problem

Several staff need the same document access. Giving each person separate permissions creates repeated work and inconsistent settings.

The group approach

Create OfficeStaff. Put the relevant local users in it. Assign the folder permission to OfficeStaff.

When someone joins

Add that person to the group. The same group permission can then apply without editing every folder’s user list.

Group membership connects a user to permissions granted to the group.

10

## Slide 11

Built-in groups and our custom group

Users

The ordinary local group used for standard-user access. Membership supports normal work without blanket administrative authority.

Administrators

A powerful built-in group. Membership gives administrative capabilities, with UAC affecting how elevated tasks run.

OfficeStaff

Our custom group has only the access we deliberately grant. Joining it will not automatically make LabUser an administrator.

A group is a collection of accounts, not a folder containing files.

11

## Slide 12

Demonstration: create OfficeStaff

1. Inspect the existing account

Open Computer Management, then Local Users and Groups. Confirm LabUser exists and remains a standard user.

2. Create the group

Open Groups, choose New Group, name it OfficeStaff, and add LabUser as a member.

3. Verify and refresh

Check OfficeStaff membership. Fully sign LabUser out and back in before testing access with that account.

Use a Pro, Education or Enterprise guest for this MMC demonstration.

12

## Slide 13

Why sign out after a group change?

Windows creates a session token

At sign-in, Windows builds an access token that includes the user’s identity and group information.

An existing session can be stale

Adding a user to OfficeStaff does not rebuild the token of an already-running session.

A reliable test

Sign the user out fully, sign back in, and test again. Verify membership in Local Users and Groups. Switching to an existing session keeps its old token.

Fresh membership requires a fresh sign-in for our access tests.

13

## Slide 14

What is NTFS?

New Technology File System

NTFS is the file system Windows normally uses for its system volume. A file system organizes how a volume stores and retrieves files and folders.

More than file contents

NTFS records information about files, such as their names and security settings. This information helps Windows locate data and control access.

Why it matters today

NTFS supports permissions on individual files and folders. We will use those permissions to decide what OfficeStaff members can do with OfficeDocs.

NTFS provides the file security features used in today’s Windows lab.

14

## Slide 15

NTFS features beyond permissions

Recovery after interruption

NTFS logs file-system metadata changes. After a crash, Windows can use this information to restore file-system consistency. Saved backups are still necessary.

Storage features

NTFS supports large files, file compression and disk quotas. Quotas let an administrator track or limit disk usage by individual users.

Security has separate layers

Permissions govern access through Windows. Encryption protects data using cryptographic keys. Setting Read or Modify does not encrypt the document.

Today’s focus is NTFS access control. Other storage features come later.

15

## Slide 16

The folder for our demonstration

One known location

Create C:\ClassLab\OfficeDocs and place notice.txt inside. Use a disposable folder on an NTFS volume.

Personal versus common location

A user’s Documents folder belongs to that user’s environment. Our lab folder provides one fixed location for both account tests.

Useful Explorer settings

Show file name extensions and inspect the address bar. Confirm the actual filename is notice.txt, not notice.txt.txt.

This is local file access. We have not created a network share.

16

## Slide 17

Checking NTFS inside the VMware guest

1. Confirm the volume format

Inside Windows, open File Explorer > This PC. Right-click Local Disk (C:) and choose Properties. On General, locate File system: NTFS.

2. Locate the security controls

Right-click our OfficeDocs folder, choose Properties, then Security. Open Advanced to inspect the owner and inherited permission entries.

Why the format matters

FAT32 and exFAT do not support NTFS-style access control lists. A file copied to those formats cannot retain its NTFS permissions there.

Inspect the existing Windows volume. No formatting is needed for this demonstration.

17

## Slide 18

Ten-minute break

Before you step away

Our standard account is LabUser. It belongs to OfficeStaff. Our file is C:\ClassLab\OfficeDocs\notice.txt.

Question for the second half

What must Windows check before LabUser can edit that file?

Next: permissions, inheritance and a controlled access test.

18

## Slide 19

How NTFS permissions control access

Authentication

Signing in establishes the user’s identity. A successful sign-in alone does not grant access to every file.

Authorization

Windows compares the user and group information with the requested operation and the object’s access rules.

The Security tab

On an NTFS volume, the Security tab shows entries for users and groups. An access control list (ACL) holds the rules Windows uses to evaluate access.

The question is: may this user perform this action on this object?

19

## Slide 20

NTFS permissions: Read, Modify, Full control

Read / Read & execute

Read permits viewing content. Read & execute also allows running executable content and is useful for folder navigation in this lab.

Modify

Allows normal content work, including reading, creating, editing and deleting files. Deletion is an important part of Modify.

Full control

Includes content changes plus permission and ownership control. Staff who only edit documents usually do not need this level.

Choose the permission that matches the task.

20

## Slide 21

Inheritance explains many surprises

Inherited permission

A parent folder passes an inheritable entry to a child folder or file. Inspect the Inherited from column in Advanced Security Settings.

Explicit permission

An entry applies directly to this object. Its Applies to setting determines whether it also reaches child objects.

A common mistake

OfficeStaff may have Read while another applicable group grants Modify. Adding Read does not remove the other grant.

Inspect all applicable entries before predicting the result.

21

## Slide 22

Ownership and effective access

The owner can manage permissions

Ownership gives authority to change an object’s permissions. It does not mean every account has access. Keep the instructor administrator as our lab folder’s owner.

All applicable entries matter

A user may receive access directly and through several groups. Inspect the complete list, including inherited entries, before predicting what the user can do.

A useful check

In Advanced Security Settings, open Effective Access and select LabUser. Compare the reported access with the actual test in LabUser’s ordinary session.

An access test should name the user, the object and the attempted action.

22

## Slide 23

Preparing a fair permissions test

Keep administrative access

On the disposable OfficeDocs folder, retain SYSTEM and Administrators with Full control. Use the instructor admin as owner.

Isolate the staff grant

Convert inherited entries to explicit entries, then remove other grants that would give LabUser access. Add OfficeStaff: Read & execute.

Check the file too

Apply entries to the folder, subfolders and files. Create notice.txt afterward and inspect its inherited entries before testing.

Change only the lab folder. Detailed preparation is in the speaker notes.

23

## Slide 24

Round one: Read & execute

Our starting conditions

LabUser is standard, belongs to OfficeStaff, and has a fresh sign-in. OfficeStaff has Read & execute on the prepared folder.

Predict the outcome

Can LabUser open notice.txt? Save changes to that same file? Create another file in OfficeDocs?

Observe carefully

Use an unelevated editor. A Save As into Documents tests a different location and does not prove access to OfficeDocs.

Students: predict each result before the instructor tries it.

24

## Slide 25

Round one: explaining the results

Opening should succeed

Reading the file matches the permission granted through OfficeStaff.

Editing and creating should fail

The prepared folder and file do not grant LabUser the required write access. Cancel any prompt to use administrator authority.

If an edit succeeds unexpectedly

Check the account, exact path, editor elevation and every applicable entry. Another permission may be granting access.

Expected results assume the isolated lab permissions are correct.

25

## Slide 26

Round two: changing to Modify

Change one variable

Return to the administrator account. Change OfficeStaff from Read & execute to Modify on OfficeDocs.

Repeat as LabUser

Reopen the file in the ordinary standard-user session. Edit and save it, create another file, and delete a disposable test file.

Explain the difference

The account is still standard. Its group now has additional permission on this folder, so those file operations can succeed.

Folder permission changed. LabUser did not become an administrator.

26

## Slide 27

Troubleshooting an access complaint

“I can open it but cannot save.”

First identify the account, the exact file path and the failed operation. Viewing and editing require different access.

Inspect the evidence

Check group membership, the folder and file entries, inheritance and whether the user signed in after membership changed.

Make the smallest justified change

If editing is required, grant the appropriate group Modify and repeat the same test. Do not jump to Full control.

Verify the result using the affected standard account.

27

## Slide 28

A change log another technician can use

Reason and location

Office staff need to edit department notices in C:\ClassLab\OfficeDocs.

Action

Changed OfficeStaff from Read & execute to Modify. Retained SYSTEM and Administrators access.

Verification

Signed in as LabUser, edited and saved notice.txt, and created/deleted a disposable file successfully. Record the time and any outstanding issue.

Document the reason, action and observed result. Exclude passwords.

28

## Slide 29

Exit check and next practice

Explain NTFS and file access

What does NTFS provide for this lab? How does joining OfficeStaff affect LabUser’s access? Why can a Read entry coexist with successful editing?

Explain the setup decision

Why did we leave Generalize unchecked? Which personal settings should we verify after returning to OOBE?

Next in-person class

Repeat the account, group and NTFS permission tests in your own VM. Submit a short change log. Command-line navigation will be a separate PowerShell lesson.

Answer with a reason or an observation, not only a menu name.

29

## Slide 30

Sources: setup and identity

Microsoft Learn: Sysprep command-line options

https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/sysprep-command-line-options?view=windows-11

Microsoft Learn: Customize the default profile with CopyProfile

https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/customize-the-default-user-profile-by-using-copyprofile

Microsoft Support: Manage user accounts in Windows

https://support.microsoft.com/en-au/windows/security/identity-signin/manage-user-accounts-in-windows

Microsoft Learn: Local user profiles

https://learn.microsoft.com/en-us/windows/win32/shell/local-user-profiles

Accessed . GenAI illustrations are conceptual, not screenshots.

30

## Slide 31

Sources: groups and permissions

Microsoft Learn: Local accounts

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts

Microsoft Learn: Access control overview

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control

Microsoft Learn: icacls permission definitions

https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls

Microsoft Learn: How User Account Control works

https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works

Accessed . GenAI illustrations are conceptual, not screenshots.

31

## Slide 32

Sources: NTFS and course reading

Microsoft Learn: NTFS overview

https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview

Microsoft Learn: File system functionality comparison

https://learn.microsoft.com/en-us/windows/win32/fileio/filesystem-functionality-comparison

Ed Bott, Microsoft Press, 2023: Windows 11 Inside Out: Chapters 9, 10, 12 and 16

https://www.microsoftpressstore.com/store/windows-11-inside-out-9780137691333

Instructor-provided curriculum, 60 hours

Accessed . GenAI illustrations are conceptual, not screenshots.

32

## Slide 33

Sources: sign-in tokens

Microsoft Learn: Access tokens

https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens

Accessed . GenAI illustrations are conceptual, not screenshots.

33
