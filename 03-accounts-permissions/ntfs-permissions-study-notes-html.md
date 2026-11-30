# NTFS Permissions Study Notes

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Introduction to NTFS Permissions

How Windows controls access to local files and folders—and how group membership affects what a user can do.

Beginner-level study notesLocal files and folders onlyCompanion to instructor demonstration

**On this page**

* [Learning goals](#outcomes)
* [What permissions are](#what)
* [Basic permission levels](#levels)
* [Users, groups and effective access](#groups)
* [Inheritance](#inherit)
* [Why avoid Deny](#deny)
* [Instructor demonstration](#video-demo)
* [Supplementary video](#youtube)
* [Check your understanding](#check)

## 1. What you should learn

By the end of this lesson, you should be able to explain the purpose of NTFS permissions, identify the common permission levels, describe why administrators assign permissions to groups, and predict whether a user can read, create, change or delete files in a folder.

**Important scope:** This lesson deals with **NTFS permissions on a Windows 11 folder**. It does not cover network sharing, shared-folder permissions, or advanced/special permissions.

## 2. What are NTFS permissions?

**NTFS** stands for **New Technology File System**. It is a file system used by Windows to organize and manage files and folders on a formatted volume. In addition to storing files, NTFS supports security settings that control who may use those files and folders.

**NTFS permissions** are rules attached to files and folders. Windows checks those rules when a user tries to open, create, change or delete something. Being able to see a folder is not the same as having permission to change its contents.

For example, a classroom resource folder may contain handouts. One group should be able to **open and read** the handouts, while another group should be able to **create, edit and delete** files in that folder.

**Windows folder**

`C:\NTFSLab`

Contains course documents

←

**Permission rules**

Lab\_ReadOnly → Read & execute

Lab\_Modify → Modify

To view the basic permissions on a folder, right-click it in File Explorer, select **Properties**, then open the **Security** tab. That tab lists users or groups and their allowed permission levels.

## 3. Common NTFS permission levels

You do not need to memorize advanced permissions. For this class, concentrate on the standard options shown in the folder's Security tab.

| Permission | Meaning in plain language | Typical use |
| --- | --- | --- |
| **Read** | Open and view files without changing them. | Looking at documents. |
| **Read & execute** | Read files and run programs when appropriate. | Read-only access in our demonstration. |
| **List folder contents** | See the names of files and subfolders in a folder. | Browse folder contents. |
| **Write** | Create new files and write data, subject to the other permissions in effect. | Adding content without necessarily having the ability to delete everything. |
| **Modify** | Read, create, edit, and delete files and folders. | Staff who manage a working folder. |
| **Full control** | All Modify capabilities plus the ability to change permissions and take ownership. | Administrators or designated folder managers, not ordinary users. |

**For our demonstration, remember just two levels:** **Read & execute** means students can view files but not change them. **Modify** means students can view, create, edit, and delete files.

Some permissions automatically select related checkboxes in the Security tab. That is normal; these standard permission levels include overlapping capabilities.

## 4. Why assign permissions to groups?

A **user account** represents a person signing in to Windows. A **security group** is a collection of user accounts. Instead of setting permissions separately for every student or employee, an administrator can grant permissions to a group and place the appropriate users in that group.

### Group A: Lab\_ReadOnly

**Permission:** Read & execute

**Example user:** `studentread`

Can open files but cannot save changes to the folder.

### Group B: Lab\_Modify

**Permission:** Modify

**Example user:** `studentmodify`

Can open, create, edit, and delete files in the folder.

### What are effective permissions?

**Effective permissions** are the access a user actually has after Windows considers the permissions granted to their account and the groups to which they belong. In a straightforward setup using only **Allow** entries, those permissions normally combine.

For example, if a user belongs to both `Lab_ReadOnly` and `Lab_Modify`, that user normally has **Modify** access, not merely Read, because the Modify group grants more access.

| Action in C:\NTFSLab | Read-only group | Modify group |
| --- | --- | --- |
| Open and read an existing text file | Yes | Yes |
| Create a new text file | No | Yes |
| Save changes to an existing file | No | Yes |
| Delete a file | No | Yes |

These results assume the demonstration folder's other permissions do not grant additional access. Actual results depend on all applicable permissions, including inherited permissions.

## 5. Inheritance: permissions passed to subfolders

Windows normally allows new files and subfolders to **inherit permissions** from their parent folder. If `C:\NTFSLab` grants the ReadOnly group Read access, then a new subfolder inside it will generally receive those same rules automatically.

This is convenient: administrators can manage one parent folder rather than configuring every new file. For this introductory lesson, you only need to recognize that inherited permissions exist and can affect the result of a demonstration.

**Watch for inherited permissions:** A permission that appears in the Security tab may have come from a parent folder. If a test account unexpectedly has more access than you intended, check the complete list of groups and permissions rather than assuming your newly added entry is the only rule.

## 6. Why we generally avoid Deny permissions

The Security tab includes **Allow** and **Deny** checkboxes. For most ordinary folder setups, administrators should **grant only the access that is needed** rather than using explicit Deny permissions.

**Example:** Suppose Alex belongs to both `Lab_ReadOnly` and `Lab_Modify`. The Modify group grants permission to edit files. If you explicitly deny writing to the ReadOnly group, Alex may be prevented from writing despite also belonging to the Modify group.

A useful beginner rule is: **To create a read-only group, allow reading and do not grant Modify or Write.** You normally do *not* need to click Deny on those other boxes.

Explicit Deny can be appropriate in specialized situations, but it makes troubleshooting more complicated. We will not use it in this class.

## 7. What to watch for in the instructor's demonstration

The instructor will demonstrate two local Windows security groups and their effective permissions on a test folder. This is a **concept demonstration**, not a shared-folder exercise.

1. Create or identify a safe practice folder, such as:

C:\NTFSLab

2. Identify the two security groups: **Lab\_ReadOnly** and **Lab\_Modify**.
3. Open **Properties → Security** on the practice folder and show the group's basic allowed permissions.
4. Sign in with a **standard user** from each group, or otherwise test with each user's normal permissions.
5. Try opening a file, creating a file, saving changes, and deleting a file.
6. Compare the results and explain why group membership matters.

**Safety note:** Test only on a practice folder. Do not change permissions on `C:\Windows`, `C:\Program Files`, the root of the system disk, or another user's personal folders. Use standard test accounts because administrator accounts can behave differently.

### Questions to consider while watching

* Which group can read the files?
* Which group can create, edit, and delete files?
* What would happen if one user belonged to both groups?
* Why didn't the instructor use the Deny checkboxes?

## 8. Supplementary YouTube video

Watch the following video as a supplement to the lesson and instructor's two-group demonstration.

[**Open the video directly on YouTube ↗**](https://www.youtube.com/watch?v=eisrJIF0qbY)

If the embedded video is blocked by  or browser security settings, use the direct YouTube link above.

## 9. Check your understanding

Try answering each question before expanding the answer.

1. What is the purpose of NTFS permissions?

To control which users and groups may access files and folders and what actions they may perform.

2. Which permission would you give a group that may read files but not edit them?

**Read & execute** is appropriate for this basic demonstration. Do not also grant Modify.

3. What does Modify allow that Read & execute does not?

Modify allows users to create, change and delete files and folders, in addition to reading them.

4. A user belongs to a Read group and a Modify group. With only these Allow permissions, what is their normal effective access?

**Modify.** In a basic Allow-only example, access from the groups combines.

5. Why should you avoid using Deny when configuring a normal read-only group?

Explicit Deny can override access allowed through another group and produce confusing results. Simply allow reading without granting additional access.

6. Where do you find NTFS permissions in Windows 11?

Right-click the file or folder in File Explorer, select **Properties**, then select the **Security** tab.

---

## 10. Key takeaways

* NTFS permissions control access to files and folders on NTFS volumes.
* Read & execute is suitable for read-only users; Modify is suitable for users who need to change files.
* Assign permissions to **groups** rather than maintaining separate permissions for every user.
* Effective access depends on the user's memberships and other applicable permissions.
* Permissions can be inherited from parent folders.
* Prefer **Allow only what is needed**; do not use explicit Deny for routine folder permissions.

## References

1. [Microsoft Learn — Access control overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control).
2. [Microsoft Learn — DACLs and ACEs](https://learn.microsoft.com/en-us/windows/win32/secauthz/dacls-and-aces) (background support for the Allow/Deny explanation).
3. [Instructor-supplied YouTube video](https://www.youtube.com/watch?v=eisrJIF0qbY).

** | Windows 11 Administration** — NTFS Permissions

AI generated, instructor reviewed · Prepared for student study and an instructor-led demonstration.
