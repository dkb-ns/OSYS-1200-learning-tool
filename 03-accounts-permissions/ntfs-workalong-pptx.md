# Oct16 NTFS WorkAlong.

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Controlling access to files

Windows 11 work-along

One folder. Two standard accounts. Different permissions.

Our task

Build a working NTFS permission setup in your own Proxmox VM and test the result.

Today’s routine

Watch one step, repeat it, and report your result before we continue.

1

## Slide 2

The two-hour work-along

0–25 minutes: establish the setup

Connect to your VM, confirm NTFS, and review accounts, groups and security principals.

25–60 minutes: prepare access

Create test identities and a fresh folder. Preserve your administrator access, then isolate the folder permissions.

60–120 minutes: test and explain

Take a 10-minute break. Add the group permissions, test both accounts, troubleshoot differences and record evidence.

Pause at each checkpoint. Report “ready” or the exact error in chat.

2

## Slide 3

The office document scenario

Editors

EditUser belongs to LabEditors. This account needs to open documents, save changes and create files.

Readers

ReadUser belongs to LabReaders. This account needs to view documents without changing the originals.

Administrator

Your usual administrator account prepares the folder and keeps Full control throughout this exercise.

All accounts and groups are local to this Windows VM.

3

## Slide 4

Where NTFS fits

The Windows volume

NTFS means New Technology File System. It organizes files and supports permissions on individual files and folders.

The permission decision

Windows checks the signed-in identity and group memberships against the file or folder’s access rules.

Our virtual machine

Proxmox supplies virtual hardware. Windows inside the VM still manages its NTFS volume and file permissions.

We are configuring local file access on C:. No network share is needed.

4

## Slide 5

Accounts, groups and principals

Account

A user identity, such as EditUser. Each test account signs in separately so we can observe its access.

Group

A collection of accounts, such as LabEditors. We assign the folder permission to the group.

Security principal

The user or group named in a permission entry. “Select a principal” means choose who receives that entry.

Your actual administrator account can also be a principal.

5

## Slide 6

Checkpoint 1: the correct VM

Open your Windows console

In Proxmox, select your Windows 11 VM and open Console. Sign in using your usual administrator account.

Confirm the file system

Open File Explorer > This PC. Right-click C: > Properties. The General tab should show File system: NTFS.

Confirm the account context

Use your normal administrator account after Windows setup. Keep that account separate from the two test users.

Checkpoint: Windows desktop open, NTFS confirmed, administrator account known.

6

## Slide 7

Computer Management: our first tool

Open the console

Right-click Start and choose Computer Management. Approve an administrator prompt if Windows requests it.

Locate the identity tools

Expand System Tools > Local Users and Groups. Users contains accounts; Groups contains memberships.

Check availability

This walkthrough needs Windows Pro, Education or Enterprise. If Local Users and Groups is missing, ask the instructor before continuing.

Today we use the Users and Groups sections to prepare our permission tests.

7

## Slide 8

Create the two standard test accounts

Create EditUser

Right-click Users > New User. Enter EditUser and an instructor-approved lab password. Clear “User must change password at next logon” for this disposable lab account.

Create ReadUser

Repeat with ReadUser. Keep the password private and record it securely for the sign-in tests.

Check their memberships

Open each user’s Properties > Member Of. Keep the ordinary Users membership. Neither test account belongs to Administrators.

Checkpoint: two enabled standard accounts exist. Your normal administrator stays unchanged.

8

## Slide 9

Create and populate the local groups

LabEditors

Right-click Groups > New Group. Name it LabEditors. Select Add, enter EditUser, use Check Names, then OK and Create.

LabReaders

Create LabReaders the same way and add ReadUser. Use the local computer under Locations when selecting names.

Verify the pairing

Open each group and inspect its Members list. Each test user belongs to its intended lab group only.

EditUser belongs to LabEditors. ReadUser belongs to LabReaders.

9

## Slide 10

A fresh folder for a controlled test

Create the folder

As your normal administrator, create C:\PermissionLab in File Explorer. Use a fresh empty folder for today’s exercise.

Open its security settings

Right-click PermissionLab > Properties > Security > Advanced. Approve elevation or select Change permissions if needed.

Scope of the exercise

Make changes only to PermissionLab. Leave C:, Windows, Program Files and Users permissions unchanged.

Keep the folder empty until its permissions are ready.

10

## Slide 11

Ownership and access are different

Owner

Ownership provides authority to manage permissions. Changing the owner alone does not establish the access entries we need.

Permission entry

An Allow entry identifies a principal and the operations it can perform, such as Read, Modify or Full control.

Administrator sessions

File Explorer normally uses a standard token under UAC. Relying only on the Administrators group can cause an access prompt.

Keep your own account explicitly allowed on this practice folder.

11

## Slide 12

First: add your own account

Choose the principal

Advanced Security Settings > Add > Select a principal. Select your actual signed-in administrator account, then Check Names and OK.

Set the access and scope

Type: Allow. Applies to: This folder, subfolders and files. Under Basic permissions, select Full control.

Save before removing anything

Select OK, then Apply. Confirm your account appears in the permissions list with Full control.

Checkpoint: your own account has an explicit Allow entry before inheritance changes.

12

## Slide 13

Inheritance: convert, then adjust

What inheritance does

A folder can receive permissions from its parent. Those inherited grants may give test users more access than we intend.

The correct choice

Select Disable inheritance, then “Convert inherited permissions into explicit permissions on this object.” Select Apply.

Why we convert

Conversion retains the existing entries initially. We can inspect and remove unwanted grants while preserving our own access.

For this exercise, do not choose “Remove all inherited permissions.”

13

## Slide 14

Baseline: preserve these three entries

Principal | Type | Permission

SYSTEM | Allow | Full control

Administrators | Allow | Full control

Your signed-in admin account | Allow | Full control

For every entry: Applies to = This folder, subfolders and files.

14

## Slide 15

Cleanup and administrator checkpoint

Remove other grants on this folder

After preserving the three baseline entries, remove other entries such as Users, Authenticated Users, Everyone or CREATOR OWNER if present.

Keep the baseline

Retain SYSTEM, Administrators and your explicit account entry. Use Allow permissions only in this introductory exercise. Apply the changes.

Prove your access still works

Close Properties. Open PermissionLab and create a temporary file. Delete that temporary file after checking it.

Stop and ask for help if your administrator cannot open or write to this folder.

15

## Slide 16

Ten-minute break

Before you step away

Your administrator can open PermissionLab and create a file. The two test accounts and groups are ready.

After the break

We will give LabEditors Modify and LabReaders Read & execute, then test with separate sign-ins.

Leave the VM running. Resume when the instructor is ready.

16

## Slide 17

Choosing the appropriate NTFS permission

Read & execute

Allows viewing files and navigating the folder. It does not grant the write access needed to change our sample document.

Modify

Allows normal document work, including creating, changing and deleting files. This is our editor group’s permission.

Full control

Includes permission management in addition to file operations. We reserve it for our baseline administrative entries.

Readers view. Editors change content. Administrators manage the folder.

17

## Slide 18

Add the two group permissions

LabEditors

Open PermissionLab > Properties > Security > Advanced > Add. Select LabEditors as the principal. Choose Allow and Modify.

LabReaders

Add a second entry for LabReaders. Choose Allow and Read & execute. Leave write and modify access unselected.

Scope both entries

Set Applies to: This folder, subfolders and files for each group. Select OK and Apply to save.

Permissions go to the groups. Membership connects each test account to its access.

18

## Slide 19

Checkpoint: the finished permission list

Principal | Permission | Applies to

SYSTEM | Full control | Folder + subfolders + files

Administrators | Full control | Folder + subfolders + files

Your signed-in admin account | Full control | Folder + subfolders + files

LabEditors | Modify | Folder + subfolders + files

LabReaders | Read & execute | Folder + subfolders + files

All five entries are Allow. Check this list before signing in as a test user.

19

## Slide 20

Create notice.txt after the permissions

Create the sample as administrator

Open Notepad, enter “Office notice: staff meeting at 10:00.” Save it as C:\PermissionLab\notice.txt.

Confirm the actual file

In File Explorer, show file name extensions and check that the name is notice.txt. Close the document before switching accounts.

Inspect its inherited access

Open notice.txt > Properties > Security > Advanced. Confirm that it inherits the intended entries from PermissionLab.

The new file should receive the folder’s inheritable permissions.

20

## Slide 21

Test 1: the reader account

Start a fresh session

Fully sign out of Windows and sign in as ReadUser. Allow first sign-in to finish. Keep your Proxmox console open.

Try the three operations

Open notice.txt. Change a word and try saving over the same file. Then try creating another file inside PermissionLab.

Expected result

Opening succeeds. Saving changes and creating files fail. Cancel alternate Save As locations and any request for administrator credentials.

Checkpoint: ReadUser can view the original but cannot change it.

21

## Slide 22

Test 2: the editor account

Sign in as EditUser

Sign ReadUser out, then sign in as EditUser. Use an ordinary editor with no elevation.

Repeat the same operations

Open notice.txt, change the meeting time and save. Close and reopen the document to confirm the change persisted.

Check creation and deletion

Create editor-test.txt in PermissionLab, then delete only that disposable test file. Modify includes deletion.

Checkpoint: EditUser can save changes and create/delete the disposable file.

22

## Slide 23

Compare your observed results

Operation in PermissionLab | ReadUser | EditUser

Open notice.txt | Succeeds | Succeeds

Save over notice.txt | Fails | Succeeds

Create a new file | Fails | Succeeds

Delete an admin-created test file | Fails | Succeeds

An unexpected result is a reason to inspect the setup and repeat the test.

23

## Slide 24

Why “Continue” can change the test

The access prompt

Windows may offer Continue to permanently gain access to a folder. This is different from testing the current permission entries.

What can happen

With the required authority, Windows can add a direct entry for the account. That may give broader access than our group design intended.

Our response during testing

Cancel the prompt. Return to the setup administrator and inspect the entries instead of supplying administrator credentials.

Keep the reader and editor tests in ordinary standard-user sessions.

24

## Slide 25

Troubleshooting without guessing

Administrator cannot open the folder

Check the explicit entry for the actual signed-in account. Verify Allow, Full control and scope. Capture the exact error if it still fails.

Reader can save changes

Look for extra grants or membership in LabEditors. Check both the folder and notice.txt. Confirm the application is not elevated.

Editor cannot save changes

Check LabEditors membership and Modify on the folder/file. Fully sign out after membership changes, then test the same file again.

Change one confirmed cause at a time, then repeat the same operation.

25

## Slide 26

Evidence and exit check

Keep a short record

Capture the five-entry folder list and record whether each account could open, save and create. Explain one result in your own words.

Explain the safeguard

Why did we add your own administrator account as an explicit principal before removing other grants?

Explain the access design

How does group membership give EditUser Modify? Why can a child file inherit permissions even after we disabled inheritance on PermissionLab?

Finish signed back in as your normal administrator. Keep the working lab for review.

26

## Slide 27

Sources: NTFS and identity

Microsoft Learn: NTFS overview

https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview

Microsoft Learn: Access control overview

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control

Microsoft Learn: Local accounts

https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts

Microsoft Learn: Access tokens

https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens

Accessed . GenAI illustrations are conceptual, not screenshots.

27

## Slide 28

Sources: permissions and UAC

Microsoft Learn: icacls permission definitions

https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls

Microsoft Learn: How User Account Control works

https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works

Microsoft Learn: Explorer Continue prompts and permission changes

https://learn.microsoft.com/en-us/troubleshoot/windows-server/windows-security/dont-have-permission-access-folder

Accessed . GenAI illustrations are conceptual, not screenshots.

28
