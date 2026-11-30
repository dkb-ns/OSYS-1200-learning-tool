# Week5 Class1 Windows Setup Local Accounts POSTINSTALL

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Windows Setup & Local Accounts

Finish the VMware installation, use snapshots safely, compare OOBE with Audit Mode, then create and test a local standard user.

AI-assisted • Instructor reviewed

## Today’s Flow

1

### Resume

Continue the suspended Windows 11 VM and let setup reach OOBE.

2

### Snapshot

Create a **Before-OOBE** checkpoint before experimenting.

3

### OOBE

Complete the normal first-run setup and reach the desktop.

4

### Rollback

Revert and enter Audit Mode with **Ctrl + Shift + F3**.

5

### Verify & Administer

Complete the post-install checklist, then create **LabUser** and compare standard-user behaviour with administrator behaviour.

**Timing target:** first half = VMware installation, snapshots, OOBE and Audit Mode. Then complete the post-install verification checklist before moving into local accounts, standard vs administrator, and UAC.

## Part A — Finish Windows in VMware

### Where Windows is right now

Install Media

Windows Setup

OOBE

Desktop

Admin Tasks

Today we intentionally stop, take a snapshot, test one setup path, roll back, and test another. That is good lab and administrator behaviour.

### Student checklist

1. Open VMware and resume the Windows 11 VM.
2. Confirm the ISO is still attached if setup needs it.
3. Wait for Windows Setup/OOBE to appear.
4. Do not complete OOBE until the class is ready.
5. Ask before changing account or network choices.

### Suspend vs Snapshot

**Suspend** pauses a running VM and preserves its current state.

**Snapshot** records a restore point so you can deliberately return to that state later.

## Snapshot Before You Experiment

**Checkpoint name:** `Before-OOBE`

This is an ideal point because you can replay the setup path without reinstalling Windows.

**Lab habit:** snapshots are excellent temporary learning checkpoints, but they are not a long-term backup strategy.

## OOBE — Normal First-Run Setup

### Localize

Region, keyboard and language.

### Connect

Network, updates and device preparation.

### Identify

Who owns or uses this device?

### Protect

Password, recovery and privacy choices.

### Prepare

Windows builds the first desktop.

**Admin mindset:** the exact OOBE screens can change. Do not memorize every click. Recognize what stage Windows is in and document the choices you make.

## Rollback and Enter Audit Mode

| Step | Action |
| --- | --- |
| 1 | Complete OOBE normally. |
| 2 | Confirm the desktop works. |
| 3 | Revert to `Before-OOBE`. |
| 4 | At OOBE, press **Ctrl + Shift + F3**. |
| 5 | Watch Windows restart into Audit Mode. Sysprep appears automatically. |

### Desktop access

You reach the desktop before normal user setup is complete.

### Sysprep

The System Preparation Tool is waiting for administrator deployment work.

### Admin preparation

Install drivers/apps, test settings, and prepare a reference image.

### Caution

Do not casually select **Generalize** or shutdown options today.

**Simple distinction:** OOBE prepares a PC for a person. Audit Mode prepares Windows before it is handed to a person.

## Post-Installation Checklist — Part 1

Reaching the Windows desktop does **not** mean the deployment is finished. An administrator verifies and prepares the workstation before calling it ready.

1

### Date, time & time zone

Confirm the clock and time zone are correct and automatic time synchronization is enabled.

2

### Rename the computer

Apply a sensible hostname and introduce the idea of organizational naming standards.

3

### Windows Update

Run Windows Update and repeat until required security and quality updates are complete.

4

### VMware Tools

Install VMware Tools to improve virtual hardware drivers, display behaviour and guest integration.

5

### Device Manager

Check for yellow warning icons, unknown devices or driver problems.

6

### Verify networking

Confirm IP configuration, default gateway and DNS. Test basic connectivity before moving on.

### Useful network checks

```
ipconfig
ping 127.0.0.1
ping <default-gateway>
nslookup microsoft.com
```

### What are we proving?

**IP configuration** — did Windows receive or use the correct network settings?

**Gateway reachability** — can the workstation reach its local router?

**DNS resolution** — can hostnames be translated into IP addresses?

## Post-Installation Checklist — Part 2

7

### Windows edition & build

Use `winver` and **Settings → System → About** to record edition, version, OS build and basic hardware information.

8

### Activation status

Know where to check **Settings → System → Activation**. The VM may not need activation for class, but administrators should know how to verify licensing state.

9

### Review local accounts

Identify which account was created during OOBE and whether it is a standard user or administrator.

10

### Windows Security

Open Windows Security and verify that Microsoft Defender Antivirus and Windows Firewall are operating.

11

### Power & sleep

Review screen, sleep and power settings. Explain why organizations may standardize these settings.

12

### Create the clean snapshot

Only after the workstation has been updated, verified and configured should you create the clean base snapshot.

**Administrator habit:** an installation is not finished when Windows reaches the desktop. It is finished when the system has been **verified, updated, configured and documented**.

**Suggested snapshot:** `Clean-Windows-11-Base`

## Part B — Local Accounts: Who Can Do What?

**Key idea:** who you are is not the same as what you are allowed to do.

### The identity chain

Person

Account

Groups

Permissions

Profile

Support mindset: when a user has a problem, ask which part of this chain is failing.

## Account Types Students Will Hear About

### Local account

Exists on this Windows computer.

### Microsoft account

Consumer/cloud identity used with Microsoft services.

### Work or school account

Organizational identity. Later this connects to domain and Microsoft Entra concepts.

**Today:** create a local standard user so we can clearly observe permissions and UAC.

## Standard User vs Administrator

### Standard user

Best for everyday work. Can run applications and use files, but needs administrator credentials for protected system-wide changes.

### Administrator

Can approve elevated tasks, install software, change protected settings and manage other users.

**Security habit:** use the least privilege that still lets the person do their job.

## Hands-on — Create LabUser

### Method 1: Settings

**Settings → Accounts → Other users → Add account**

Username: `LabUser`
Account type: **Standard User**

### Method 2: Computer Management

**Computer Management → Local Users and Groups → Users**

Settings is user-facing. Computer Management is administrator-facing. Both expose the same underlying local-user concept.

## Test the Boundary

1

### Sign in

Sign in as `LabUser`. Windows creates a new profile.

2

### Check C:\Users

Confirm that the `LabUser` profile folder now exists.

3

### Try an admin task

Open Computer Management or attempt a protected system change.

4

### Observe UAC

Does Windows request consent or administrator credentials?

**Teaching question:** what changed when you switched accounts?

## Optional Command Check

Keep this short. The commands simply verify what the GUI showed.

### From LabUser

```
whoami
net user
```

### From Administrator

```
net user LabUser
net localgroup administrators
```

Do not turn this into a full command-line lesson today. The point is to connect identity, group membership and privilege.

## Exit Ticket

1. What is the difference between suspend and snapshot?
2. Why did we take a snapshot before OOBE?
3. What does **Ctrl + Shift + F3** do during OOBE?
4. Why should `LabUser` be a standard user first?
5. What does UAC protect against?

**Next class:** local users, local groups, profiles, UAC behaviour, and troubleshooting account problems.

## Sources / Instructor Reference

**Microsoft Learn:** User Account Control overview; How User Account Control works; Windows deployment documentation covering Audit Mode and Sysprep.

**Broadcom / VMware documentation:** VMware Tools and guest integration concepts.

**Course context:** previous  OOBE / Audit Mode review materials and today’s classroom plan.

**Powered by AI / AI-assisted. Instructor reviewed before classroom delivery.**
