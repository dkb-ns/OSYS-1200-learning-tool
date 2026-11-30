# Week5 Class1 Windows Setup Local Accounts POSTINSTALL

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

Windows Setup
& Local Accounts

Today: finish the VMware install, use snapshots safely, compare OOBE vs Audit Mode, then create and test a local standard user.

AI-assisted • instructor reviewed

## Slide 2

Today’s flow

First we finish Windows; then we turn it into a support/admin conversation.

1

Resume

Continue the suspended Windows VM

2

Snapshot

Save Before-OOBE checkpoint

3

OOBE

Complete first-run setup

4

Rollback

Revert and enter Audit Mode

5

Accounts

Create and test LabUser

Instructor timing target: first half = install / snapshots / Audit Mode. Second half = local accounts, standard vs admin, and UAC.

AI-assisted • Instructor reviewed

1

## Slide 3

Where Windows is right now

Setup copied Windows; OOBE has not finished configuring the user experience.

Install media

ISO attached to VM

Windows Setup

Files copied and rebooted

OOBE

First-run choices

Desktop

Usable/administered system

Today we intentionally stop, snapshot, test one path, roll back, and test another path. That is professional lab behaviour.

AI-assisted • Instructor reviewed

2

## Slide 4

Hands-on Part A: resume the VM

The goal is control and observation, not speed.

STUDENT CHECKLIST

01

Open VMware and resume the Windows 11 VM.

02

Confirm the ISO is still attached if setup needs it.

03

Wait for Windows Setup/OOBE to appear.

04

Do not complete OOBE until the class is ready.

05

Ask for help before changing account or network choices.

Common language: suspend pauses a running VM; snapshot records a restore point.

AI-assisted • Instructor reviewed

3

## Slide 5

Snapshot before you experiment

Checkpoint name:  Before-OOBE

Before OOBE is ideal because we can replay the setup path without reinstalling Windows.

Lab habit: snapshots are temporary learning checkpoints — not long-term backup strategy.

STOP HERE until everyone has the snapshot

## Slide 6

OOBE: normal first-run setup

This is the path most users see after Windows finishes installing.

Localize

Region • keyboard • language

Connect

Network • updates • device prep

Identify

Who owns or uses this device?

Protect

Password • recovery • privacy

Prepare

Windows builds the first desktop

Admin mindset: the exact screens can change, but the categories remain predictable.

Do not memorize every click.

Recognize what stage Windows is in.

Notice account and privacy choices.

Document what you selected.

AI-assisted • Instructor reviewed

4

## Slide 7

Then: roll back and enter Audit Mode

This is the administrator preparation path, not normal user setup.

1. Complete OOBE normally
2. Confirm desktop works
3. Revert to Before-OOBE
4. Press Ctrl + Shift + F3
5. Watch Windows restart into Audit Mode

Ctrl + Shift + F3

at the OOBE screen

Windows restarts. Sysprep appears automatically.

AI-assisted • Instructor reviewed

5

## Slide 8

Audit Mode: what to notice

You reach the desktop before the normal user setup is complete.

Desktop access

Windows starts into a preparation environment.

Sysprep window

The System Preparation Tool is waiting.

Admin preparation

Install drivers/apps, test settings, prepare image.

Caution

Do not casually click Generalize or Shutdown today.

Admin story: OOBE prepares a PC for a person. Audit Mode prepares Windows before it is handed to a person.

AI-assisted • Instructor reviewed

6

## Slide 9

Back to a clean desktop

Return the VM to a usable base before moving into accounts.

CLASS CHECKPOINT

Everyone has seen the normal OOBE path.

Everyone has seen Audit Mode and Sysprep.

Return/revert to a clean working desktop.

Install VMware Tools if not already installed.

Take a clean base snapshot before account experiments.

Suggested snapshot: Clean-Windows-11-Base

AI-assisted • Instructor reviewed

7

## Slide 10

Post-install checklist

After Windows reaches the desktop, verify the basics before creating your clean base snapshot.

1

Identity & location

• Time zone: Atlantic Time (Canada)
• Date/time and keyboard look correct
• Rename PC with a meaningful hostname

2

Update & health

• Run Windows Update
• Install/check VMware Tools
• Device Manager: no unknown devices

3

Baseline evidence

• Verify IP, gateway & DNS connectivity
• Record edition/build with winver
• Snapshot only after all checks pass

Quick checks:  winver   •   hostname   •   ipconfig   •   ping   •   nslookup   •   Windows Update   •   System > About

AI-assisted / instructor reviewed

## Slide 11

Post-install checklist — continued

Security, licensing and user readiness are part of the workstation build too.

VERIFY → THEN SNAPSHOT

Build a known-good baseline

4

Activation & licensing

• Open Settings → System → Activation
• Know where Windows reports activation state
• A lab VM may not be activated — the skill is knowing where to check

5

Accounts & access

• Verify the intended local account exists
• Confirm Standard vs Administrator membership
• Check that there are no unexpected user accounts

6

Windows Security

• Open Windows Security
• Check Microsoft Defender Antivirus status
• Confirm Firewall/security indicators are healthy

7

Power & sleep

• Review power mode and screen/sleep timers
• Consider desktop vs laptop requirements
• In organizations, policy may control these settings

FINAL STEP: when updates, drivers, network, security, accounts and settings are verified → create  Clean-Windows-11-Base

AI-assisted / instructor reviewed

## Slide 12

Second half:

Who can do what?

Local users • groups • standard user • administrator • UAC

Key idea: who you are is not the same as what you are allowed to do.

## Slide 13

The identity chain

Windows access is built step by step.

👤

Person

human using the PC

🔑

Account

sign-in identity

👥

Groups

membership rules

🛡️

Permissions

allowed actions

📁

Profile

user data/settings

Support mindset: when a user has a problem, ask which part of the chain is failing.

AI-assisted • Instructor reviewed

8

## Slide 14

Account types students will hear about

Do not overload it: today’s lab uses a local account.

Local account

Exists on this Windows computer.

Microsoft account

Consumer/cloud identity for Microsoft services.

Work or school account

Organizational identity; later connects to domain/Entra ideas.

Today: create a local standard user so we can see permissions and UAC clearly.

AI-assisted • Instructor reviewed

9

## Slide 15

Standard user vs Administrator

The difference is privilege, not intelligence or importance.

Standard user

Best for everyday work. Can use apps and files, but needs admin credentials for system-wide changes.

Administrator

Can approve elevated tasks, install software, change protected settings, and manage other users.

Security habit: use the least privilege that still lets the person do their job.

AI-assisted • Instructor reviewed

10

## Slide 16

Hands-on Part B: create LabUser

Use a local standard account so students can see the boundary.

Method 1: Settings

Settings → Accounts → Other users → Add account

Account to create

Username

LabUser

Account type

Standard User

Method 2: Admin tool

Computer Management → Local Users and Groups → Users

Why show both?

Settings is user-facing.

Computer Management is admin-facing.

Both reveal the same underlying idea: local users and groups.

AI-assisted • Instructor reviewed

11

## Slide 17

Test the boundary

A good admin learns by comparing expected behaviour with observed behaviour.

01

Sign in as LabUser

A new user profile is created.

02

Check C:\Users

You should see a LabUser profile folder.

03

Try an admin task

Open Computer Management or install/change something protected.

04

Observe UAC

Does Windows ask for consent or administrator credentials?

Teaching question: what changed when you switched accounts?

AI-assisted • Instructor reviewed

12

## Slide 18

Optional command check

Keep this short: commands verify what the GUI showed.

From LabUser:

whoami
net user

From Administrator:

net user LabUser
net localgroup administrators

Do not turn this into a full command-line lesson today. The point is to connect identity, groups, and privileges.

AI-assisted • Instructor reviewed

13

## Slide 19

Exit ticket

Use this as a 3-minute verbal or  check.

1

What is the difference between suspend and snapshot?

2

Why did we take a snapshot before OOBE?

3

What does Ctrl + Shift + F3 do during OOBE?

4

Why should LabUser be a standard user first?

5

What does UAC protect against?

Next class: local users, local groups, profiles, UAC behaviour, and troubleshooting account problems.

AI-assisted • Instructor reviewed

14

## Slide 20

Sources / instructor reference

Microsoft Learn

User Account Control overview — Windows 11 / Windows security

Microsoft Learn

How User Account Control works — standard user token, admin token, credential prompt

Microsoft Learn

System builder deployment — Audit Mode, Sysprep and Ctrl+Shift+F3 during OOBE

VMware/Broadcom documentation

VMware Tools concepts and guest integration used as instructor background

Course context

Previous  OOBE / Audit Mode review deck and today’s classroom plan

AI-assisted lesson deck. Instructor review required before classroom delivery.
