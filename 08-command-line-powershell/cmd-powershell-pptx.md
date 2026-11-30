# CMD PowerShell Nov9  .

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

## Slide 1

The Windows command line

Navigate • organize • inspect • automate

NOV 9, 2026  •  01

C:\Users\student> tree /F

C:.
+---HarbourTechPractice
    +---Labs
        status.txt

TODAY’S MISSION

01  Understand paths
02  Finish essential CMD tools
03  Switch to PowerShell
04  Build a HarbourTech lab

## Slide 2

A path is an address

Illustrative path: folders must exist before navigation or file creation.

NOV 9, 2026  •  02

▣ C:\

▸ Users

▸ student

▸ Documents

▸ Labs

● network.txt

ABSOLUTE PATH

C:\Users\student\Documents\Labs\network.txt

RELATIVE PATH

Labs\network.txt
From Documents, go into Labs.

## Slide 3

What is the root?

The root is the top-level starting point of a drive or filesystem.

WINDOWS EXAMPLE

C:\

←  root of drive C:

│

└── Users

    └── student

        └── Documents

TWO SLASHES. TWO JOBS.

\

Windows path separator

/

Often a CMD option prefix

Example:  tree /F

TRY IT

cd \       go to the root of the current drive

cd /d C:\   go to the root of C: from any drive

IN UNIX / LINUX, THE ROOT IS /  —  WINDOWS DRIVE ROOTS LOOK LIKE C:\ OR D:\

## Slide 4

Where am I? Where do I go?

Create CmdDemo in your home folder first. Then navigate into it and back.

NOV 9, 2026  •  03

COMMAND PROMPT

C:\Users\student> mkdir CmdDemo
C:\Users\student> cd CmdDemo
C:\Users\student\CmdDemo> cd ..
C:\Users\student>

cd  =  CHANGE DIRECTORY

Move into another folder.

cd ..  =  GO UP

One level toward the root.

## Slide 5

The CMD navigation toolkit

Five commands do most of the everyday navigation work.

NOV 9, 2026  •  04

cd

Change Directory

cd CmdDemo

dir

Directory listing

dir /w

cd ..

Parent directory

cd ..

cd \

Drive root

cd \

tree /F

Folder + file tree

tree /F

## Slide 6

Create, delete, inspect

Run CREATE → INSPECT → REMOVE in order, from your user folder.

NOV 9, 2026  •  05

CREATE

mkdir CmdPractice
Create a practice folder

echo Hello > CmdPractice\notes.txt
Create a file inside it

INSPECT

dir CmdPractice
List the folder

tree CmdPractice /F
Show files and folders

REMOVE

del CmdPractice\notes.txt
Remove the file first

rmdir CmdPractice
Then remove empty folder

CAUTION  •  rmdir /S removes a folder and its contents. Check the path before running it.

## Slide 7

Copy, move, rename

Setup first: mkdir Backup  •  echo Draft > notes.txt  •  echo Final > final.txt

NOV 9, 2026  •  06

COPY = DUPLICATE

copy notes.txt Backup\

Copy stays; original remains.

MOVE = RELOCATE

move final.txt Backup\

Moves final.txt into Backup.

REN = RENAME

ren Backup\final.txt report.txt

Renames file inside Backup.

## Slide 8

Verify the Backup folder with TREE

Run this after the copy, move and rename sequence on slide 6.

NOV 9, 2026  •  07

COMMAND PROMPT

C:\Users\student> tree Backup /F
Backup
    notes.txt
    report.txt

(After the previous slide)

tree

Display folder hierarchy.

tree /F

Include filenames in the view.

## Slide 9

Your turn: build HarbourTech

Start in your user folder; create the parent before the child or file.

NOV 9, 2026  •  08

1   cd /d "%USERPROFILE%"
2   mkdir HarbourTechPractice
3   cd HarbourTechPractice
4   mkdir Labs
5   echo Ready > Labs\status.txt
6   tree /F

CHECKPOINT

Can you identify the absolute path to status.txt?

What changes if you run cd .. ?

## Slide 10

Same computer. Different shell.

Both navigate Windows paths; their prompts and output formats differ.

NOV 9, 2026  •  09

COMMAND PROMPT

C:\Users\student> dir
 Directory of C:\Users\student
 <DIR> Documents
 <DIR> Downloads

POWERSHELL

PS C:\Users\student> Get-ChildItem
Mode   Name
d----- Documents
d----- Downloads

CMD: traditional command interpreter

PowerShell: cmdlets return objects

## Slide 11

PowerShell: familiar shortcuts

Aliases are shortcuts to PowerShell commands.

NOV 9, 2026  •  10

cd

Set-Location

Change current directory

dir

Get-ChildItem

List items

pwd

Get-Location

Show current path

del

Remove-Item

Remove an item

cls

Clear-Host

Clear the screen

## Slide 12

Home is one shortcut away

The tilde (~) represents the current user’s home folder in PowerShell.

NOV 9, 2026  •  11

POWERSHELL

PS C:\Windows\System32> cd ~
PS C:\Users\student> pwd

Path
----
C:\Users\student

cd ~

Go to your home directory.

pwd

Show where you are.

## Slide 13

The path separator question

We’ll compare the actual output on the classroom computers.

NOV 9, 2026  •  12

BACKSLASH  \

Typical Windows path:
C:\Users\student\Documents

FORWARD SLASH  /

Used for many CMD options:
dir /w
Some PowerShell path operations also accept /.

Note: Both shells commonly display Windows paths with backslashes. We can add a live screenshot after checking the lab PCs.

## Slide 14

PowerShell speaks Verb–Noun

The verb describes the action; the noun describes the target.

NOV 9, 2026  •  13

Get

ChildItem

VERB  →  What action?

NOUN  →  What object?

Get-ChildItem     New-Item     Remove-Item     Get-Help

## Slide 15

The same task in two shells

Both examples start in a writable practice folder; create Demo before entering it.

NOV 9, 2026  •  14

COMMAND PROMPT

mkdir "%USERPROFILE%\CmdDemo2"
cd /d "%USERPROFILE%\CmdDemo2"
dir
cd ..

POWERSHELL

New-Item -ItemType Directory -Path "$HOME\PsDemo2" -Force
Set-Location "$HOME\PsDemo2"
Get-ChildItem
Set-Location ..

## Slide 16

Find commands without memorizing them

PowerShell includes a searchable command catalogue and built-in help.

NOV 9, 2026

DISCOVER

Get-Command -Verb Get
Get-Command *Service*
Get-Alias cd

LEARN

Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help about_Execution_Policies

Try it: Which cmdlet lists services?  Hint: Get-Command *Service*

## Slide 17

The pipeline: pass results onward

Unlike CMD text pipelines, PowerShell passes structured objects between cmdlets.

NOV 9, 2026

1  GET

Get-Process

2  FILTER

Where-Object WorkingSet64 -gt 100MB

3  SELECT

Select-Object Name,WorkingSet64

Get-Process | Where-Object WorkingSet64 -gt 100MB | Select-Object Name,WorkingSet64

100MB is a byte-size literal; WorkingSet64 is memory in bytes, not CPU %.

## Slide 18

Read the command like a sentence

Parameters tell a cmdlet which item to work on and what action to perform.

NOV 9, 2026

EXAMPLE

New-Item -Path "$HOME\HarbourTech" -ItemType Directory -Force

New-Item = create something     -Path = where     -ItemType = what kind

Use Tab completion to avoid typing every path and parameter.

## Slide 19

What is an execution policy?

It controls when PowerShell will load scripts; it is not a security boundary.

NOV 9, 2026

CHECK THE CURRENT POLICY

Get-ExecutionPolicy
Get-ExecutionPolicy -List

COMMON SETTINGS

Restricted → blocks script files

RemoteSigned → local unsigned; downloaded signed*

AllSigned → requires signatures

Unrestricted → turns off execution policy

*Downloaded-file markings matter. For temporary exceptions, prefer Process scope; Group Policy wins.

## Slide 20

A .ps1 file saves repeatable commands

Run commands interactively first; save repeatable steps as a script.

NOV 9, 2026

INTERACTIVE

Get-Date
Get-Location
Get-Service

SCRIPT: status.ps1

# My workstation report
Get-Date
Get-ComputerInfo | Select-Object CsName
Get-Service | Select-Object -First 5

A script does not automatically get administrator privileges.

## Slide 21

Inspect Windows without changing it

Start with read-only diagnostics before attempting administrator changes.

NOV 9, 2026

NETWORK INSPECTION

Get-NetIPAddress
Get-NetIPConfiguration
Test-Connection 8.8.8.8 -Count 2

SYSTEM INSPECTION

Get-Service
Get-Process | Select -First 10
Get-ComputerInfo | Select CsName

Question: Which command helps you identify the workstation IPv4 address?

## Slide 22

HarbourTech: your first PowerShell report

Work in your own home folder; no elevation or policy changes required.

NOV 9, 2026

FOLLOW ALONG

cd ~
New-Item -ItemType Directory -Path .\HarbourTechPS -Force
Set-Location .\HarbourTechPS
Get-Location
Get-NetIPConfiguration
Get-Process | Select-Object -First 5 Name,Id

-Force makes this directory step repeatable. Explain each command before continuing.

## Slide 23

HarbourTech practical challenge

Create folders in a new practice path, then inspect the same path in PowerShell.

NOV 9, 2026  •  15

BUILD

Create a Practice folder
Add Labs and Notes subfolders
Create a status.txt file
Display the tree

VERIFY

Use Get-ChildItem
Use Get-Location
Navigate home with cd ~
Explain an absolute path

## Slide 24

PowerShell can think, repeat, and recover

These fragments illustrate syntax; they are NOT a single runnable script.

NOV 9, 2026   •   AUTOMATION 01

VARIABLES

$pc = "StaffPC"

Remember a value

ARRAYS

$pcs = @("PC1","PC2")

Store a list

IF / ELSE

if ($online) { ... }

Make a decision

FOREACH

foreach ($pc in $pcs)

Repeat for each item

TRY / CATCH

try { ... } catch { ... }

Handle a failure

FUNCTIONS

function Test-PC { ... }

Reuse a procedure

## Slide 25

One script. Multiple computers.

An array + a loop + a decision + error handling = a practical network check.

NOV 9, 2026   •   AUTOMATION 02

$computers = @("YOUR-STAFF-PC", "YOUR-JUMP-BOX")

foreach ($pc in $computers) {
    try {
        Test-Connection $pc -Count 1 -ErrorAction Stop | Out-Null
        Write-Host "$pc is online"
    }
    catch {
        Write-Host "$pc is unreachable"
    }
}

EXAMPLE: Staff PC responds

EXAMPLE: Jump Box does not respond

Replace placeholder names; ICMP can be blocked. Unreachable does not always mean powered off.

## Slide 26

Exit ticket: can you explain it?

Five quick questions before we continue Windows administration.

NOV 9, 2026  •  16

01   What makes a path absolute?
02   How do you move up one folder?
03   Which command deletes a file?
04   What does tree /F show?
05   What does cd ~ do in PowerShell?

NEXT: PowerShell user management, NTFS permissions and remote Staff PC administration.
