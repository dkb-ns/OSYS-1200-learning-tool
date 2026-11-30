# PowerShell script example

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# ======================================================

# System Health Report

# Demo Script for PowerShell Students

# ======================================================

# Function to write section headers

function Write-Section {

param([string]$Title)

Write-Host ""

Write-Host "===================================" -ForegroundColor Cyan

Write-Host $Title -ForegroundColor Yellow

Write-Host "===================================" -ForegroundColor Cyan

}

# Create report file

$ReportFile = "$env:USERPROFILE\Desktop\HealthReport.txt"

"System Health Report" | Out-File $ReportFile

"Generated: $(Get-Date)" | Out-File $ReportFile -Append

"" | Out-File $ReportFile -Append

# ------------------------------------------------------

# Computer Information

# ------------------------------------------------------

Write-Section "Computer Information"

$OS = Get-CimInstance Win32\_OperatingSystem

Write-Host "Computer Name: $env:COMPUTERNAME"

Write-Host "OS: $($OS.Caption)"

Write-Host "Last Boot: $($OS.LastBootUpTime)"

Add-Content $ReportFile "Computer Name: $env:COMPUTERNAME"

Add-Content $ReportFile "OS: $($OS.Caption)"

Add-Content $ReportFile "Last Boot: $($OS.LastBootUpTime)"

# ------------------------------------------------------

# Memory

# ------------------------------------------------------

Write-Section "Memory Usage"

$totalRAM = [math]::Round($OS.TotalVisibleMemorySize / 1MB,2)

$freeRAM = [math]::Round($OS.FreePhysicalMemory / 1MB,2)

$usedRAM = [math]::Round($totalRAM - $freeRAM,2)

Write-Host "Total RAM : $totalRAM GB"

Write-Host "Used RAM  : $usedRAM GB"

Write-Host "Free RAM  : $freeRAM GB"

Add-Content $ReportFile "`nMemory"

Add-Content $ReportFile "Total RAM: $totalRAM GB"

Add-Content $ReportFile "Used RAM: $usedRAM GB"

Add-Content $ReportFile "Free RAM: $freeRAM GB"

# ------------------------------------------------------

# Disk Space

# ------------------------------------------------------

Write-Section "Disk Usage"

Get-PSDrive -PSProvider FileSystem | ForEach-Object {

$FreeGB = [math]::Round($\_.Free/1GB,2)

$UsedGB = [math]::Round(($\_.Used)/1GB,2)

Write-Host "$($\_.Name): Used $UsedGB GB | Free $FreeGB GB"

Add-Content $ReportFile "$($\_.Name): Used $UsedGB GB | Free $FreeGB GB"

}

# ------------------------------------------------------

# Top Processes

# ------------------------------------------------------

Write-Section "Top 5 CPU Processes"

$TopProcesses =

Get-Process |

Sort-Object CPU -Descending |

Select-Object -First 5

$TopProcesses | Format-Table Name,CPU,Id

Add-Content $ReportFile "`nTop Processes"

$TopProcesses | Out-File $ReportFile -Append

# ------------------------------------------------------

# Internet Test

# ------------------------------------------------------

Write-Section "Internet Connectivity Test"

$Targets = @(

"8.8.8.8",

"1.1.1.1",

"[www.microsoft.com](https://www.microsoft.com)"

)

foreach ($Target in $Targets) {

if (Test-Connection $Target -Count 1 -Quiet) {

Write-Host "$Target : ONLINE" -ForegroundColor Green

Add-Content $ReportFile "$Target : ONLINE"

}

else {

Write-Host "$Target : OFFLINE" -ForegroundColor Red

Add-Content $ReportFile "$Target : OFFLINE"

}

}

# ------------------------------------------------------

# Finish

# ------------------------------------------------------

Write-Section "Report Completed"

Write-Host "Report saved to:"

Write-Host $ReportFile -ForegroundColor Green
