# CMD Tutorial

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Command Prompt

GUIDED STUDENT TUTORIAL / FRIDAY,

# Learn CMD by doing

practice

| **PURPOSE** Follow the instructions in order. Every activity explains what a command means, what to type, what you should see, and what to try on your own. The separate PowerShell tutorial will be completed next week. |
| --- |

## What you will learn

□ Open Command Prompt and recognize a Windows command shell.

□ Navigate directories, create files and folders, and use command
history.

□ Save command results to an evidence folder using > and
>>.

□ Examine your Windows computer and troubleshoot basic
networking.

□ Create a small text-based technician report without changing system
configuration.

## Before you begin

1. Open your Windows 11 Jump Box in Proxmox and sign in to your
assigned account.

2. Keep this document available beside your VM console.

3. Do not change IP settings, disable the firewall, stop services, or
delete system files.

4. Work in your own user profile. Example computer names, usernames
and IP addresses shown in this guide will differ from yours.

## How to read the tutorial

**TYPE:** A command in a shaded box is something to
enter into Command Prompt, one line at a time.

**EXPECTED:** Describes the kind of output you should
see—not exact values.

**YOUR TURN:** A short exercise to complete without
copying an answer.

# 1 Open Command Prompt

Command Prompt (cmd.exe) is a Windows shell: it accepts typed
instructions and runs the requested commands. Windows Terminal is a
window application that can host CMD; seeing CMD in a Terminal tab is
normal.

1. In Windows 11, open Start.

2. Type cmd or Command Prompt.

3. Select Command Prompt. Alternatively press Windows + R, type cmd,
and press Enter.

4. Look at the blinking cursor after the > symbol.

| C:\Users\Student> |
| --- |

**EXPECTED:** Your prompt usually shows the current
directory. The username in your prompt will probably be different.

| **ADMINISTRATOR PRIVILEGES** Most commands in this tutorial do not need administrator privileges. To open an elevated CMD, search for Command Prompt and select Run as administrator, then approve UAC if permitted. Do not elevate unless instructed. |
| --- |

## Your turn

□ Find the path shown in your CMD prompt. What folder is CMD
currently using? \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 2 Understand a command and get help

A typical command consists of a command name followed by optional
switches or arguments. CMD switches often begin with / (for example,
/all).

| ipconfig /all |
| --- |

**Break it down:** ipconfig is the command; /all asks
for more detailed network configuration.

| help  ipconfig /? |
| --- |

**EXPECTED:** help lists many built-in commands;
ipconfig /? lists the options supported by ipconfig. Output may be
longer than one screen.

## Your turn

□ Run dir /? and find one useful option. Write it here:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 3 Explore your current folder

Start with three commands that tell you where you are and what files
exist.

| cd  dir  cd .. |
| --- |

| Command | What it does |
| --- | --- |
| cd | Shows the current directory. |
| dir | Lists files and folders in the current directory. |
| cd .. | Moves up one folder to the parent directory. |

**EXPECTED:** After cd .., the path displayed by cd is
shorter by one folder level (when a parent folder exists).

| cd \  cd /d %USERPROFILE% |
| --- |

| **IMPORTANT** cd \ returns to the root of the current drive. cd /d changes drive and directory if necessary. %USERPROFILE% automatically expands to your own user profile path. |
| --- |

Use Tab to complete a partially typed folder name. Use the Up and
Down arrow keys to recall previously entered commands.

## Your turn

□ Run cd and record your current path:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

□ Run dir and identify one folder shown in the listing:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 4 Create your practice workspace

We will save all practice files under your own profile. The commands
below do not require administrator privileges.

| cd /d %USERPROFILE%  mkdir -CMD  cd -CMD  mkdir Evidence  dir |
| --- |

**EXPECTED:** The listing includes an Evidence folder.
Your prompt ends in -CMD>.

| **ALREADY EXISTS?** If mkdir reports that the folder already exists, that is fine. Continue with cd -CMD. Do not delete an existing folder just to restart. |
| --- |

## Your turn

□ Confirm that the Evidence folder exists inside -CMD:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

□ Confirm your current directory is -CMD before
continuing.

# 5 Work with paths, filenames, and spaces

Paths identify locations. An absolute path begins with the drive or
root; a relative path starts from the current directory. Use double
quotation marks for paths that contain spaces.

| cd /d %USERPROFILE%\-CMD  mkdir "Class Notes"  dir  cd "Class Notes"  cd .. |
| --- |

**EXPECTED:** Class Notes appears as a new folder. You
enter it and return to -CMD.

| **TYPING TIP** Tab completion can help finish directory names. Do not enter the sample path C:\Users\Student if it is not your actual username. |
| --- |

# 6 Create a text file with echo

The echo command displays text. The > operator redirects that text
into a file rather than showing it only on screen.

| cd /d %USERPROFILE%\-CMD  echo HarbourTech CMD practice > "Class Notes\welcome.txt"  type "Class Notes\welcome.txt"  notepad "Class Notes\welcome.txt" |
| --- |

**EXPECTED:** type prints HarbourTech CMD practice.
Notepad opens the same file. Close Notepad when you are finished.

## Understand the operator

| Operator | Effect |
| --- | --- |
| > | Create the file or replace its existing contents. |
| >> | Append a new line to the end of the file. |

| echo First observation > "Class Notes\observations.txt"  echo Second observation >> "Class Notes\observations.txt"  type "Class Notes\observations.txt" |
| --- |

**EXPECTED:** Both observations appear, one per
line.

| **CAUTION** Using > again on observations.txt would overwrite the previous contents. Use >> when you want to keep earlier notes. |
| --- |

## Your turn

□ Add a third observation using >> and check that all three
lines remain.

# 7 Identify the computer and signed-in user

These commands help technicians confirm which workstation and user
they are investigating.

| hostname  whoami  echo %COMPUTERNAME%  echo %USERNAME% |
| --- |

**EXPECTED:** hostname reports a device name; whoami
typically shows COMPUTER\username or another account identity. The two
environment variables display the computer name and username.

Now collect evidence in a text file:

| hostname > Evidence\identity.txt  whoami >> Evidence\identity.txt  type Evidence\identity.txt |
| --- |

## Your turn

□ Write down the computer name:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

□ Write down the current account:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 8 Inspect Windows information and processes

Use systeminfo to retrieve operating system and hardware details. It
may take several seconds to gather its results.

| systeminfo  tasklist |
| --- |

**EXPECTED:** systeminfo prints many configuration
lines; tasklist displays running processes. Do not worry if your results
differ from the instructor VM.

| systeminfo > Evidence\systeminfo.txt  tasklist > Evidence\processes.txt  notepad Evidence\systeminfo.txt |
| --- |

| **READ-ONLY** We are collecting information, not ending processes or modifying the operating system. |
| --- |

## Your turn

□ Find the OS Name and OS Version entries in systeminfo.txt.

□ Find a recognizable running process name in processes.txt:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 9 Read IP configuration

An IP address identifies an interface on the network. A gateway is
commonly used for traffic beyond the local subnet; DNS translates names
into addresses.

| ipconfig  ipconfig /all |
| --- |

| Look for | Why it matters |
| --- | --- |
| IPv4 Address | Identifies your computer interface on this network. |
| Subnet Mask | Helps define the local network. |
| Default Gateway | Typical router for other networks. |
| DNS Servers | Servers used for name resolution. |
| DHCP Enabled | Indicates whether that adapter uses DHCP. |

Save complete output:

| ipconfig /all > Evidence\network.txt  notepad Evidence\network.txt |
| --- |

| **LAB SAFETY** Do not use ipconfig /release or ipconfig /renew on this remote Jump Box. Those commands can interrupt your connection. Your VM may have multiple network adapters; identify the active one. |
| --- |

## Your turn

□ Record the active IPv4 address:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

□ Record the default gateway (if shown):
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

□ Record one DNS server (if shown):
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 10 Test basic connectivity with ping

Ping sends ICMP echo requests. A reply is useful evidence of
reachability, but a timeout does not automatically mean the destination
is offline: firewalls may block ICMP.

| ping 127.0.0.1  ping 8.8.8.8 |
| --- |

**EXPECTED:** 127.0.0.1 is the local loopback address
and should respond when the TCP/IP stack is functioning. The
public-address test may succeed or fail depending on the lab
firewall/network.

For a continuous test:

| ping -t 127.0.0.1 |
| --- |

Watch a few replies, then press Ctrl + C to stop it. Never leave the
continuous test running in the background.

| **IMPORTANT** Pinging another student VM may fail because Windows Firewall blocks inbound ICMP echo requests by default. Do not change firewall settings to make the ping work. |
| --- |

## Your turn

□ Stop a continuous ping using Ctrl + C.

□ Record whether the public-address test received replies:
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

# 11 Test DNS and trace a route

DNS tests help distinguish failures to resolve a name from failures
to communicate with an address.

| nslookup microsoft.com  tracert 8.8.8.8 |
| --- |

**EXPECTED:** nslookup shows a DNS server and an answer
when resolution works. tracert shows a series of network hops or
timeouts. Some routers do not answer traceroute probes.

| **WHAT A TIMEOUT MEANS** A \* in tracert does not by itself prove the network path is broken; intermediate devices may not respond to the probes. |
| --- |

Capture the results for a technician report:

| nslookup microsoft.com > Evidence\dns.txt  tracert 8.8.8.8 > Evidence\route.txt |
| --- |

## Your turn

□ Did nslookup return an address for microsoft.com?
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

□ How many responding hops did you observe before the trace completed
or timed out? \_\_\_\_\_\_\_\_\_\_

# 12 Review active network connections

The netstat command can list active connections and listening ports.
With -ano, it also displays numeric addresses and process IDs
(PIDs).

| netstat -ano  netstat -ano > Evidence\connections.txt |
| --- |

**EXPECTED:** A table that may include Local Address,
Foreign Address, State, and PID. The exact connections vary by
workstation.

| **TIP** A PID from netstat can be compared with the PID column in tasklist. Do not assume every network connection is suspicious. |
| --- |

## Your turn

□ Find one connection or listening entry, and write its State (if
available): \_\_\_\_\_\_\_\_\_\_\_\_

# 13 Assemble a simple technician report

You have captured the evidence separately. Now make a short report
describing what you observed. This is not a diagnosis: it is a clear
record of facts.

| echo HarbourTech Workstation Check > Evidence\summary.txt  echo Computer: %COMPUTERNAME% >> Evidence\summary.txt  echo User: %USERNAME% >> Evidence\summary.txt  echo Network configuration saved as network.txt >> Evidence\summary.txt  echo Process list saved as processes.txt >> Evidence\summary.txt  notepad Evidence\summary.txt |
| --- |

In Notepad, add two or three sentences below the generated lines:
your main network observation, one test performed, and whether it
succeeded. Save the file.

## Your turn

□ Write a factual finding (for example, whether DNS lookup
worked).

□ Avoid writing “network broken” unless your tests actually support
that conclusion.

# 14 Final check: your practice evidence

Run the commands below from the lab folder:

| cd /d %USERPROFILE%\-CMD  dir Evidence  type Evidence\summary.txt |
| --- |

Your Evidence folder should contain the following files (and it may
contain others):

| File | Contents |
| --- | --- |
| identity.txt | Computer name and current user |
| systeminfo.txt | Windows system information |
| processes.txt | Running processes |
| network.txt | Network adapter information |
| dns.txt | DNS lookup results |
| route.txt | Traceroute output |
| connections.txt | Network connections |
| summary.txt | Short technician summary |

## Self-check

□ I can open CMD without assistance.

□ I know the difference between > and >>.

□ I can navigate to a folder with spaces in its name.

□ I can recognize basic IPv4, gateway, and DNS information.

□ I know that ping timeouts do not always prove a destination is
offline.

□ I can create an evidence file and explain what it contains.

| **FINISHED** This is an ungraded learning activity. Keep the -CMD folder for the next class if instructed. We will create a separate, guided PowerShell tutorial next week; do not run PowerShell commands for this lab. |
| --- |

## Additional reference

Microsoft Learn — Windows commands:
https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands

Course reference: Windows 11 Inside Out, Chapter 16 — command shells
and advanced management tools.
