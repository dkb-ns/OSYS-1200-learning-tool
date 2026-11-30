# Command Line Workshop

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

TWO-CLASS WORKSHOP

Beyond the Windows Desktop

Command Prompt  →  PowerShell  →  Windows Terminal

01

FRI 06 NOV  •

TUE 10 NOV  •  NETW 1027

01

Command Prompt

Navigate, troubleshoot, capture results

02

PowerShell

Work with objects, cmdlets and scripts

03

Windows Terminal

Bring both shells into one workspace

## Slide 2

WHY THIS MATTERS

A help desk technician needs more than clicks

Command-line skills make Windows troubleshooting repeatable and easier to document.

02

01

Diagnose

Identify users, processes and network faults

02

Repeat

Run the same reliable checks on many PCs

03

Document

Save evidence directly into support records

## Slide 3

SCALE

One computer. One hundred computers.

Choose an approach that matches the scale of the work.

03

◉

GUI  •  one PC

>_

COMMAND  •  rapid check

{ }

SCRIPT  •  repeatable work

Automation helps consistency; it does not remove the need for review.

## Slide 4

LAB ENVIRONMENT

Your Jump Box is the test bench

Connect using Proxmox → Windows 11 console → assigned local account.

04

SAFE TO DO

ASK BEFORE CHANGING

Read system information

Create files inside your practice folder

Explore CMD and PowerShell

Record evidence for a ticket

Network IP settings or adapters

Firewall or security settings

System services and user rights

Anything outside the Jump Box

## Slide 5

FOUNDATIONS

A shell is the command interpreter

A terminal displays the session; a shell interprets and executes commands.

05

PERSON

YOU

→

cmd.exe

SHELL

→

OPERATING SYSTEM

WINDOWS

Launch CMD: Start → type cmd → Enter   •   or Win + R → cmd.

## Slide 6

UNDERSTAND THE SYNTAX

Commands, options and arguments

Learn to read a command before memorizing it.

06

ipconfig   /all

ipconfig

The command or program

/all

Option / switch: requests detail

CMD often uses /switch. PowerShell cmdlets commonly use -Parameter.

## Slide 7

SECURITY

Standard vs elevated CMD

Use administrator privileges only when required.

07

STANDARD SESSION

ELEVATED SESSION

Start → type cmd → Enter

Ordinary user permissions

Enough for ipconfig, dir, ping

Safer default for everyday work

Start → cmd → Run as administrator

Approve UAC / provide credentials

Look for “Administrator” in title

Use for tasks requiring elevation

A System32 prompt alone does not prove administrator privileges.

## Slide 8

FILESYSTEM

Windows paths are addresses

Know your drive, folder, and current location.

08

C:\Users\Student\Documents\Report.txt

DIRECTORY RULES

WHEN A PATH HAS SPACES

C:\ is a drive root

.. means parent directory

Relative paths start at your current folder

Use cd /d to switch drives

Surround the path with quotes

Example: "C:\Program Files"

Tab completes existing names

Check the prompt before changing files

## Slide 9

CMD ESSENTIALS

Six commands and four shortcuts

Speed comes from comfort with the terminal, not memorizing everything.

09

dir     cd     cd ..     cd \     mkdir     cls

Tab → complete path

↑ / ↓ → prior commands

Ctrl+C → interrupt

help  /  ipconfig /?

The keyboard is part of the toolkit.

## Slide 10

SAVE THE EVIDENCE

Redirection: > versus >>

Output can be saved before we learn how to build reports.

10

hostname > identity.txt
whoami >> identity.txt
type identity.txt

>  WRITE / OVERWRITE

>>  APPEND

Creates a file if it does not exist

Replaces existing standard output

Use a fresh filename for new evidence

Adds content at the end

Does not discard previous content

Useful for a combined support log

## Slide 11

GUIDED PRACTICE

Build your evidence folder

Students execute these commands on their own Jump Box.

11

CMD | student practice

C:\> cd /d %USERPROFILE%
C:\Users\Student> mkdir -Lab
C:\Users\Student> cd -Lab
C:\...> echo Hello Windows > note.txt
C:\...> type note.txt

YOUR TURN  •  Create the folder, confirm the text file exists, and open it in Notepad.

## Slide 12

NETWORK INVENTORY

Start with ipconfig

A network problem is easier to solve once you know the local configuration.

12

Illustrative values — use your VM’s actual output

C:\> ipconfig
   IPv4 Address . . . . . : 10.250.50.210
   Subnet Mask  . . . . . : 255.255.255.0
   Default Gateway . . . : 10.250.50.1

C:\> ipconfig /all

Find your IPv4 address, mask, gateway, DNS servers and DHCP state.

## Slide 13

ANATOMY OF OUTPUT

Read ipconfig /all like a technician

Find the adapter first, then the settings that matter.

13

01

ADAPTER

02

IP ADDRESS

03

GATEWAY

04

DNS

05

DHCP

Save it: ipconfig /all > network.txt   •   Do not use /release or /renew remotely.

## Slide 14

TEST THE PATH

Three network tools. Three questions.

No single command proves “the internet is working.”

14

PING

Can it respond?

ICMP echo; try ping -t and Ctrl+C

DNS

Can the name resolve?

nslookup microsoft.com

ROUTE

Which hops reply?

tracert 8.8.8.8

Windows Firewall may block another student VM’s inbound ICMP echo.

## Slide 15

HOW PACKETS TRAVEL

Think in hops, not guesses

Test the local configuration before blaming a remote host.

15

JUMP BOX

local IP

→

GATEWAY

first hop

→

DNS

name lookup

→

DESTINATION

service

YOUR TURN  •  Run ping, nslookup and tracert; capture results or explain a blocked reply.

## Slide 16

SYSTEM INVENTORY

Five useful CMD diagnostics

Identify the computer, user, running processes and connections.

16

Command quick reference

hostname         • computer name
whoami           • signed-in identity
systeminfo       • OS and machine details
tasklist         • running processes
netstat -ano     • connections / PIDs

systeminfo can take several seconds. Wait for it to complete.

## Slide 17

FRIDAY CHECKPOINT

CMD mission: build a support evidence folder

Ungraded classroom practice • Save evidence for Tuesday.

17

Confirm computer name, username and Windows version

Identify IPv4 address, default gateway and DNS servers

Run a reachability test and a DNS lookup

Create the -Lab evidence directory

Save network information with > and append identity with >>

Open and inspect the saved text report

## Slide 18

FRIDAY WRAP-UP

Meet Windows Terminal early

The shell is still CMD even if its window looks modern.

18

Command Prompt

+  New tab

C:\Users\Student> ipconfig

Terminal = window/tabs     CMD = shell running inside

Launch: right-click Start → Terminal   •   or search Terminal.

## Slide 19

SECTION 02

Tuesday: PowerShell

NETW 1027 bridge • Cmdlets, networking and evidence

19

02

## Slide 20

POWERSHELL

From text to structured objects

PowerShell is both a command shell and a scripting environment.

20

TRADITIONAL COMMANDS

POWERSHELL CMDLETS

tasklist provides formatted text

ipconfig shows network information

Great for quick diagnostics

Many continue to work in PowerShell

Get-Process returns process objects

Get-Service returns service objects

Properties can be filtered and sorted

Designed for reliable automation

Launch: Start → search PowerShell   •   Windows PowerShell 5.1 is built into Windows 11.

## Slide 21

CMDLET GRAMMAR

Verb-Noun naming makes commands discoverable

Read the name and predict the intent.

21

Get-Service -Name Spooler

Get  •  action

Service  •  subject

-Name  •  parameter

Spooler  •  value

## Slide 22

FIVE TO REMEMBER

PowerShell system inventory

Read-only tools for a help desk technician.

22

Get-ComputerInfo

Windows and hardware

Get-Process

Running processes

Get-Service

Service state

Get-LocalUser

Local accounts

Get-NetIPConfiguration

IP and interface info

Get-ComputerInfo can be slow and verbose; select the properties you need.

## Slide 23

LEARN TO LEARN

Help is a command and a website

The technician’s skill is finding correct syntax, not guessing.

23

PowerShell

Get-Command -Noun Service
Get-Help Get-Service
Get-Help Get-Service -Examples
Get-Help Get-Service -Detailed
Get-Help Get-Service -Online

Microsoft Learn: learn.microsoft.com/powershell/

## Slide 24

BRIDGE THE SHELLS

CMD commands, PowerShell aliases

Some short commands work in PowerShell because they are aliases.

24

dir

Get-ChildItem

cd

Set-Location

cls

Clear-Host

tasklist

Get-Process (alternative)

ipconfig

Get-NetIPConfiguration (alternative)

Use Get-Alias dir to inspect an alias; tasklist and ipconfig are external commands, not aliases.

## Slide 25

POWER OF THE PIPE

| passes results to another command

A pipeline lets you filter or transform objects.

25

Objects → filter → sort → select

Get-Service

Get-Service | Where-Object Status -eq Running

Get-Process | Sort-Object CPU -Descending |
  Select-Object -First 5

CPU from Get-Process is accumulated processor time—not live CPU %.

## Slide 26

NETWORK BRIDGE

PowerShell meets NETW 1027

Investigate local configuration, reachability and services.

26

Windows PowerShell 5.1

Get-NetIPConfiguration
Test-NetConnection 8.8.8.8
Test-NetConnection microsoft.com -Port 443
Resolve-DnsName microsoft.com

Test-NetConnection checks TCP ports; a failed ping alone is not a definitive outage.

## Slide 27

EXPORT EVIDENCE

Save PowerShell output deliberately

Text reports and CSV files serve different purposes.

27

Inside your -Lab folder

Get-Service | Out-File .\services.txt
Get-Process | Select-Object ProcessName,Id,CPU |
  Export-Csv .\processes.csv -NoTypeInformation

TEXT REPORT

CSV TABLE

Easy to open in Notepad

Good for notes or quick evidence

Formatting reflects what you select

Columns are structured fields

Open in Excel or other tools

Useful for filtering and comparison

## Slide 28

SCRIPTS

A script is a reusable set of commands

A .ps1 file is text that PowerShell can execute.

28

PowerShell script preview

# SystemCheck.ps1 — read-only demonstration
hostname
Get-NetIPConfiguration
Get-Service -Name Spooler

# Run from its folder:
.\SystemCheck.ps1

PowerShell requires .\ to run a script from the current directory.

## Slide 29

EXECUTION POLICY

Execution policy: a script-running safeguard

It does not grant administrator privileges and is not a security boundary.

29

Get-ExecutionPolicy
Get-ExecutionPolicy -List

COMMON POLICY NAMES

SCOPE MATTERS

Restricted — script files blocked

RemoteSigned — remote scripts often need signature

AllSigned — signed scripts required

Process — temporary to shell process

CurrentUser — user-scoped

LocalMachine — machine-scoped

Group Policy can override preferences

## Slide 30

AI SAFETY

AI can write PowerShell. You own the outcome.

An AI-generated script is a draft to inspect—not an instruction to blindly run.

30

01

REVIEW

Read every line; look for unexpected changes

02

TEST

Run only on an isolated Jump Box

03

VERIFY

Confirm the results and source documentation

Never run an unreviewed or unfamiliar AI-generated script in production.

## Slide 31

COPILOT DEMO

Ask for a read-only system report

Good prompts specify purpose, scope, output and safety constraints.

31

PROMPT FOR MICROSOFT COPILOT

Create a beginner-friendly Windows PowerShell 5.1 script that reports computer name, user, Windows version, IPv4 configuration and the Spooler service. Use read-only cmdlets. Add a comment explaining each command. Print clear results. If a query fails, show a readable error; do not hide errors or change system settings. Explain administrator requirements and how to test on a Windows 11 VM. Do not change execution policy automatically.

## Slide 32

POWERFUL, NOT MAGICAL

Learn the three tools as one workflow

Windows Terminal hosts the sessions; the shells perform the commands.

32

CMD

cmd.exe

Quick Windows commands

POWERSHELL

powershell.exe

Cmdlets, objects, scripts

TERMINAL

Windows Terminal

Tabs, profiles, interface

## Slide 33

HARBOURTECH CASE

Ticket HT-1042  /  “My computer is slow”

Collect evidence before deciding what to change.

33

EMPLOYEE REPORT

TECHNICIAN PLAN

Windows 11 feels slow

Programs take longer to open

Issue started this morning

No diagnosis yet

Identify user, device, Windows version

Inspect running processes and memory

Check free disk space and services

Review recent Windows event errors

Document findings and next steps

## Slide 34

INVESTIGATE

Measure what matters for slowness

Inventory alone cannot explain a performance complaint.

34

CPU / MEMORY

Task Manager + Get-Process

Compare live usage and process list

DISK

Get-Volume

Inspect free space and volume health

EVENTS

Get-WinEvent

Review recent system/application errors

NETWORK

Test-NetConnection

Separate app/network slowness

## Slide 35

DOCUMENT

Turn raw output into a support note

Professional notes distinguish symptoms, evidence, and next steps.

35

1

SYMPTOM

What the user reports

2

ENVIRONMENT

Device, OS, user, date

3

TESTS

Commands and tools used

4

FINDINGS

Actual observations, not guesses

5

NEXT STEP

Safe action or escalation

## Slide 36

TUESDAY CHECKPOINT

Your tools, your evidence, your judgment

Complete Practice Lab Part B and compare results with your partner.

36

Retrieve local system and network information in PowerShell

Use Microsoft Learn to verify an unfamiliar cmdlet

Filter or sort one object pipeline

Save a text report and one CSV file

Explain current execution policy without weakening security

Write HarbourTech ticket findings and next steps

## Slide 37

RECAP

Which tool would you choose?

Choose an approach and explain why.

37

Find gateway

ipconfig / Get-NetIPConfiguration

Test TCP port 443

Test-NetConnection

Inspect a service

Get-Service

Save a diagnostic file

> / Out-File / Export-Csv

Find cmdlet syntax

Get-Help / Microsoft Learn

## Slide 38

WHAT COMES NEXT

Practice first. Assignment after Tuesday.

Your next assignment will use a new HarbourTech scenario—not simply repeat the worksheet.

38

TODAY’S PRACTICE

NEXT ASSIGNMENT

Command reference sheet

Lab Part A: CMD diagnostics

Lab Part B: PowerShell and notes

Peer discussion and instructor feedback

Independent diagnostic evidence

Correct tool selection

Safe, justified steps

Professional written support report

