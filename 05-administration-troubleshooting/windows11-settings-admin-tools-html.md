# Windows11 Settings Admin Tools

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Getting to Know Windows 11

**Settings, Control Panel and Administrative Tools**

Remote work-along ·  · Approximately 2 hours

**Today’s goal:** Learn where to find Windows settings and administration tools, record basic information about your Windows 11 virtual machine (VM), observe system activity, and complete a small NTFS permissions exercise. Watch the instructor, repeat each task in your own VM, and compare your findings.

**Jump to a lesson section**

* [Work-along schedule](#schedule)
* [1. Connect to your VM](#connect)
* [2. Windows Settings](#settings)
* [3. Control Panel](#control)
* [4. Administrative tools](#admin)
* [5. NTFS mini-lab](#ntfs)
* [6. Review and exit check](#exit)
* [References](#references)

## Work-along schedule

| Time | Activity |
| --- | --- |
| 0–10 minutes | Connect and confirm the correct VM |
| 10–35 minutes | Modern Settings and a basic system record |
| 35–50 minutes | Control Panel and Windows Tools |
| 50–60 minutes | Break (leave the VM running) |
| 60–85 minutes | Task Manager, Computer Management and Services |
| 85–110 minutes | Small NTFS permissions lab |
| 110–120 minutes | Tool selection and exit check |

### Which Windows interface should you use?

**Settings**

Everyday configuration: display, Windows Update, installed apps and network settings.

**Control Panel**

Established configuration applets: Programs and Features, Network and Sharing Center, and Power Options.

**Administrative tools**

System inspection and management: Task Manager, Computer Management, local users, volumes and services.

**Remember:** Several Windows interfaces can lead to the same setting. Choose the tool that best answers the question.

## 1. Connect to the correct Windows 11 VM

Proxmox → your assigned Windows 11 VM → Console

The browser runs on your own computer. The Windows desktop displayed inside the Proxmox console belongs to your assigned **guest VM**, not the computer running your browser.

01

**Connect.** Open your assigned Windows 11 VM and sign in using your usual administrator account.

02

**Check.** Open the Start menu inside the VM. Keep all class activity within that Windows desktop.

03

**Prepare.** Keep a short notes document for the system information and observations you will record. Use mouse navigation if a keyboard shortcut affects your own computer instead of the VM.

**Checkpoint:** You can reach your own Windows 11 VM desktop.

## 2. Explore modern Windows Settings

Start → Settings

Windows Settings organizes common configuration tasks by category. Use its search box if a particular setting is difficult to find. The available options may vary by Windows edition and build.

### A. System information

Settings → System → About

1. Find the **device name** and **installed RAM**.
2. Scroll to **Windows specifications** and find the **Windows edition**, **version** and **OS build**.
3. Record the values from *your VM*. Do not copy values from a presentation screenshot or another student’s computer.

| Information to record | Where to find it |
| --- | --- |
| Device name | System → About → Device specifications |
| Installed RAM | System → About → Device specifications |
| Windows edition | System → About → Windows specifications |
| Version and OS build | System → About → Windows specifications |

**Understand the difference:** The Windows edition is the product variant (for example, Pro or Education). The version and OS build identify the installed Windows release. RAM is memory; it is not disk capacity. Information displayed inside the guest VM does not describe the entire Proxmox host.

**Checkpoint:** Explain the difference between Windows edition and installed RAM.

### B. Display and accessibility

Settings → System → Display

01

**Locate.** Find **Display resolution** and **Scale**. Record their current values.

02

**Explore.** Open **Accessibility → Text size** and compare its purpose with display scaling.

03

**Discuss.** Which setting might help someone who finds Windows text too small?

Resolution controls the pixel dimensions of the desktop. Scaling adjusts the size of many interface elements; Text size focuses on text.

**Do not disrupt your console:** Explore these options without making unnecessary resolution changes. A virtual display may offer fewer options than a physical monitor.

**Checkpoint:** Name one setting you would try to make small text easier to read.

### C. Storage: capacity, used space and free space

Settings → System → Storage

1. Find the information for drive **C:**. In the view demonstrated, open **Advanced storage settings → Storage used on other drives**.
2. Record how much free space is available on **C:**.
3. Explain how free disk space differs from installed RAM.

Your VM may have only the C: drive. Do not delete files or run storage cleanup during this introductory task.

### D. Network settings: inspect, do not change

Settings → Network & internet → Ethernet

01

**Find.** Open the active Ethernet connection and locate its IPv4 details.

02

**Record.** Note the assigned **IPv4 address**, **gateway** and **DNS server**. Compare them with your own assigned classroom network information.

03

**Check.** Locate **IP assignment** and **DNS server assignment**. Observe whether each uses manual configuration.

**Important:** Do not change the VM’s IP address, gateway or DNS settings. A network change could disconnect you from the lab. Your VM usually uses a virtual Ethernet adapter even if your personal device is connected by Wi-Fi.

**Checkpoint:** Identify your own VM’s IPv4 address without changing it.

### E. Windows Update and installed applications

Settings → Windows Update

01

**Observe.** Read the update status, check whether Windows requests a restart, and open **Update history**.

02

**Locate.** Open **Apps → Installed apps**. Find one application you recognize and inspect its available options.

03

**Discuss.** Why should a technician plan updates, restarts and software removal during a remote support session?

**Observe only:** Do not restart, uninstall applications or make unplanned system changes as part of this activity.

**Checkpoint:** Report Windows Update status and name one installed application.

## 3. Explore Control Panel

**Settings:** Open Start → Settings. Search for a setting or browse its categories; **Apps → Installed apps** lists software.

**Control Panel:** Search for **Control Panel** from Start. Change **View by** between **Category** and **Large icons**. Some older Control Panel links now lead into Settings.

### Discovery task

Control Panel → View by → Large icons

01

**Applications.** Open **Programs and Features**. Look for an installed desktop program, if one appears. Close the window without uninstalling anything.

02

**Networking.** Open **Network and Sharing Center**. Find the active connection and its connection details.

03

**Power.** Open **Power Options**. Identify the current plan or available controls. Options vary depending on the device and configuration.

**Checkpoint:** Describe one difference between **Installed apps** in Settings and **Programs and Features** in Control Panel.

## 4. Administrative tools: a closer look

After the 10-minute break, leave the VM running and explore the following tools.

### A. Windows Tools and Task Manager

Control Panel → Windows Tools

01

**Browse.** Open **Windows Tools** and locate **Computer Management** and **Services**.

02

**Open.** Right-click Start *inside the VM* and choose **Task Manager**.

03

**Inspect.** Select **Processes**. Find the **CPU** and **Memory** columns. Observe which application is using resources.

A **process** is a running instance of software. Task Manager helps describe what is currently happening in Windows.

#### Controlled observation

1. Open **Notepad** inside the VM and locate it in Task Manager’s **Processes** view.
2. Switch to **Performance**. Inspect the **CPU** and **Memory** sections and watch the readings as you switch between applications.
3. Close Notepad normally. Return to **Processes** and see whether its entry disappears.

**Checkpoint:** Explain what changed when Notepad opened and closed, and which Task Manager view showed the change.

### B. Computer Management

Right-click Start → Computer Management

Computer Management collects tools in one console. The navigation tree on the left determines what you see in the main pane.

01

**Accounts.** Expand **System Tools → Local Users and Groups → Users**. Identify your normal account.

02

**Storage.** Select **Storage → Disk Management**. Locate volume **C:** and read its file system.

03

**Services.** Locate **Services and Applications → Services**. Notice that Services is also a separate Windows tool.

**Checkpoint:** Locate your own user account and the C: volume.

### C. Understand accounts and groups

**User account**

An identity for signing in to Windows. Software runs within a user context. An administrator account can approve tasks requiring elevation.

**Group**

A collection of accounts, such as **Users** or **Administrators**. Windows can grant permissions to a group that its members receive.

In **Local Users and Groups**, inspect your account’s **Member Of** tab. **Do not change group memberships.**

### D. Services: background work

Computer Management → Services and Applications → Services

A **service** performs work in the background. **Status** describes its current state; **Startup type** describes how Windows starts it.

01

**Locate.** Find **Windows Update** in the Services list. Read its Status and Startup Type.

02

**Inspect.** Open the service’s **Properties**, read its description and General tab, then choose **Cancel**.

03

**Explain.** Why does a service showing **Stopped** not always indicate a fault? Some services only run when needed.

**Do not start, stop or reconfigure services** during this observation.

**Checkpoint:** Distinguish the current service **status** from its **startup type**.

## 5. NTFS mini-lab: inspect and verify permissions

NTFS (**New Technology File System**) organizes files on a Windows volume and supports permissions for individual files and folders. Proxmox supplies the virtual disk; **Windows manages NTFS and access inside the VM**.

File Explorer → This PC → Local Disk (C:) → Properties → General

Check that the C: volume’s file system is NTFS.

| Term | Meaning |
| --- | --- |
| Principal | A user or group named in a permission entry. |
| Read | Allows viewing file or folder content. |
| Modify | Allows ordinary editing and deletion. |
| Full control | Includes access management as well as file operations. |
| Inherited permission | A permission entry obtained from the parent folder. |
| Explicit permission | An entry applied directly to the selected folder or file. |

**Lab safety:** Work only in a new practice folder. Do not modify permissions on C: itself, existing Windows folders, or user profiles. Keep inheritance enabled. Do not use **Deny**, remove existing entries, or change the owner.

### Mini-lab 1: create and inspect a practice folder

File Explorer → This PC → Local Disk (C:)

01

**Create.** While signed in as your normal administrator account, create `C:\NTFSFirstLook`. If that folder already exists, use a fresh name such as `NTFSFirstLook2`.

02

**Inspect.** Right-click the new folder and open **Properties → Security → Advanced**. Read the permission entries and the **Inherited from** column.

03

**Record.** Note one principal, its permission and whether the entry is inherited. Leave inheritance enabled.

**Checkpoint:** Your practice folder exists, and you can describe one permission entry.

### Mini-lab 2: add your own account as a principal

Advanced Security Settings → Add → Select a principal

Adding a direct (explicit) entry names your account on this folder. A Read entry alone would not cancel broader rights already provided through group membership.

01

**Select.** If necessary, choose the local computer under **Locations**. Enter your *actual signed-in account name*, choose **Check Names**, then **OK**.

02

**Set.** Choose **Allow → Full control**. Set **Applies to: This folder, subfolders and files**.

03

**Save.** Choose **OK**, then **Apply**. Keep all existing entries. If your own explicit entry already exists, inspect it instead of adding a duplicate.

**Important distinction:** Selecting the **Administrators** group is not the same as selecting your individual signed-in account. This exercise adds an entry; it does **not** block other accounts.

**Checkpoint:** Identify your own explicit permission entry in the practice folder’s list.

### Mini-lab 3: verify access

`C:\NTFSFirstLook` (or your fresh practice-folder name)

01

**Create.** Open Notepad, type a short sentence and save the file as `notice.txt` inside your practice folder.

02

**Verify.** Close and reopen `notice.txt`. Add another sentence, save, then reopen it again to confirm the change was saved.

03

**Capture.** Record your explicit account entry and the successful file test. Leave the file in the practice folder for instructor review.

**What the result proves:** Your account can work in the practice folder. It does **not** prove that other users are blocked.

If saving fails, stop and record the exact error message. Confirm your signed-in identity and practice-folder location; do not try to fix the problem by changing the permissions on C:.

## 6. Choose the right tool — and complete your exit check

### Quick review: Which tool would you choose?

For each situation below, explain **which tool** you would open, **how to reach it**, and **what you would inspect**.

1. A user has difficulty reading the text on the screen.
2. You need the computer’s Windows edition and installed RAM.
3. You want to find which running application is using memory.
4. You need to inspect the local user accounts.
5. You need to inspect who can access a folder.

### Your first Windows administration record

| Record | What to provide |
| --- | --- |
| **System information** | Windows edition, device name, installed RAM, free space on C: and your VM’s IPv4 address. |
| **One observation** | Name one process or service you inspected and explain what you learned. |
| **One completed task** | Show your explicit account permission entry and the saved `notice.txt` file in your practice folder. |

**Privacy and security:** Do not include passwords or full product/device identifier strings in your class notes or screenshots.

**Next lesson:** Group-based permissions and separate reader/editor tests.

## References and further reading

Microsoft documentation cited in the source presentation (accessed ). Windows labels and options may vary depending on the installed version and edition.

### Windows interfaces

* [Microsoft Support — Exploring Windows Settings](https://support.microsoft.com/en-US/Windows/Experience/exploring-windows-settings)
* [Microsoft Support — Find information about your Windows device](https://support.microsoft.com/en-au/windows/experience/find-information-about-your-windows-device)
* [Microsoft Support — System configuration tools in Windows](https://support.microsoft.com/en-us/windows/experience/system-configuration-tools-in-windows)
* [Microsoft Learn — Windows Tools](https://learn.microsoft.com/en-us/windows/client-management/client-tools/administrative-tools-in-windows)
* [Microsoft Support — Change screen resolution and layout](https://support.microsoft.com/en-us/windows/hardware/display-graphics/change-your-screen-resolution-and-layout-in-windows)
* [Microsoft Support — Essential network settings and tasks](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows)

### Administration and NTFS

* [Microsoft Learn — Task Manager and process performance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager)
* [Microsoft Learn — About Services](https://learn.microsoft.com/en-us/windows/win32/services/about-services)
* [Microsoft Support — Install Windows Updates](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/install-windows-updates)
* [Microsoft Support — Uninstall or remove apps and programs](https://support.microsoft.com/en-gb/windows/uninstall-or-remove-apps-and-programs-in-windows-4b55f974-2cc6-2d2b-d092-5905080eaf98)
* [Microsoft Learn — NTFS overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)
* [Microsoft Learn — Access control overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control)
* [Microsoft Learn — Local accounts](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
* [Microsoft Learn — File permission definitions (`icacls`)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)

AI-generated; instructor reviewed. Adapted into student-facing HTML from the course presentation. Reference screenshots from the presentation are not included in this HTML; follow the demonstrations in your own VM.
