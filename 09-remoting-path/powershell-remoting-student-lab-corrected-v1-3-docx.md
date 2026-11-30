# PowerShell Remoting Student Lab Corrected v1 3

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

PowerShell Remoting & Remote Software Deployment

STUDENT LAB MANUAL  •  Final student edition  •  Version 1.2

Scenario: You are an IT administrator working from a Windows 11 Jump Box. Configure secure workgroup PowerShell remoting to your assigned Staff PC, inspect its configuration, deploy and verify 7-Zip, then rename and restart the Staff PC remotely.

Learning outcomes

• Explain the difference between a local shell and a remote PowerShell session.

• Configure PowerShell Remoting on a standalone Windows 11 workstation.

• Connect from a workgroup Jump Box using explicit credentials and TrustedHosts.

• Transfer an installer with Copy-Item -ToSession and install it silently with Invoke-Command.

• Verify the deployment and close remote sessions safely.

Lab environment & requirements

Use only your assigned classroom VMs. Never enable TrustedHosts=* or use this configuration on untrusted networks. WinRM over HTTP uses message encryption with normal authentication, but TrustedHosts does not verify server identity; production environments should use stronger host authentication (such as domain Kerberos or properly validated HTTPS).

Part A — Identify both workstations

1. Record the hostnames and IP addresses

On each VM, open Windows PowerShell and run:

hostname
ipconfig

Jump Box hostname: ____________________   IP: ____________________

Staff PC hostname: ______________________   IP: ____________________

In the following examples, replace STAFF_IP with the actual Staff PC IPv4 address. Do not type the literal placeholder.

Part B — Prepare the Staff PC

2. Check the network profile

On the Staff PC, start Windows PowerShell 5.1 as Administrator. Confirm the active network profile:

Get-NetConnectionProfile

For the trusted, isolated classroom network only, if the active profile is Public, set the correct interface to Private. Check the interface index first; replace N with that index:

Set-NetConnectionProfile -InterfaceIndex N -NetworkCategory Private

*In this example, the index for the interface is 12.  You may see a different number

3. Enable PowerShell Remoting

On the Staff PC, enable WinRM and the PowerShell remoting endpoints:

Enable-PSRemoting -Force
Get-Service WinRM
winrm enumerate winrm/config/listener

Important: Enable-PSRemoting -Force is run on the Staff PC (the destination), not on the Jump Box. If the Staff PC reports a Public network profile firewall error, check Get-NetConnectionProfile and, only on the isolated trusted lab network, change the correct interface to Private as described above.

Expected: WinRM status Running, HTTP listener enabled, port 5985. Keep the Staff PC running.

Part C — Prepare the Jump Box

4. Configure TrustedHosts

On the Jump Box, open Windows PowerShell 5.1 as Administrator. Use the Staff PC IPv4 address assigned to you. The native WinRM command below is the verified method for this classroom lab. Do not run Enable-PSRemoting on the Jump Box: it only initiates connections and does not need to accept incoming remote sessions.

$staffIP = Read-Host "Enter your Staff PC IPv4 address"
winrm set winrm/config/client ('@{TrustedHosts="' + $staffIP + '"}')
winrm get winrm/config/client

Expected: TrustedHosts displays your Staff PC IP address (for example 10.250.65.234). This command replaces existing TrustedHosts entries. If you need other entries, consult your instructor. If a Set-Item WSMan: command produces a System.Object[] conversion error, use the native winrm command above instead.

5. Check network and WinRM connectivity

From the Jump Box:

Test-NetConnection $staffIP -Port 5985
Test-WSMan $staffIP

Expected: TcpTestSucceeded = True and WSMan identity output. Test-WSMan verifies service reachability, not successful administrator login.

Part D — Interactive remote administration

6. Connect interactively

Use the STAFF PC local administrator account, not the Jump Box account. First, on the Staff PC run hostname and whoami to confirm the exact computer and account names. Example: hostname returns STAFF-PC and whoami returns staff-pc\itadmin. In the credential window, enter STAFF-PC\itadmin and the password of that Staff PC account. Do NOT enter localhost\itadmin, a hostname alone, or the Jump Box credentials unless they are deliberately the same.

Enter-PSSession -ComputerName $staffIP -Credential (Get-Credential)

If authentication fails: verify the Staff PC hostname and account with hostname and whoami on the Staff PC; verify the account is an administrator using Get-LocalGroupMember -Group Administrators; confirm you typed the Staff PC password. Test-WSMan succeeding proves WinRM reachability, not that credentials are valid.

7. Inspect the Staff PC

The prompt should now include the remote IP. Run these commands on the remote Staff PC:

hostname
whoami
Get-Service WinRM
Get-NetIPAddress -AddressFamily IPv4

8. Exit the interactive session

Return to the Jump Box. The prompt should no longer begin with [STAFF_IP].

Exit-PSSession

Part E — Remote software deployment

9. Prepare the installer on the Jump Box

Download the official 7-Zip 64-bit EXE from https://www.7-zip.org/download.html . Create C:\Installers on the Jump Box and rename the downloaded installer to 7zip.exe. Confirm it exists:

New-Item -Path C:\Installers -ItemType Directory -Force
Test-Path C:\Installers\7zip.exe

 10. Create a reusable session

Enter-PSSession changes your prompt to an interactive remote shell. New-PSSession creates a reusable connection object while your prompt stays on the Jump Box. Invoke-Command runs commands through that object; Copy-Item -ToSession transfers files. Always exit the interactive shell before creating the reusable session.

$session = New-PSSession -ComputerName $staffIP -Credential (Get-Credential)
Get-PSSession
# In the credential prompt use the Staff PC local account, e.g. STAFF-PC\itadmin

$session = New-PSSession -ComputerName $staffIP -Credential (Get-Credential)
Get-PSSession

11. Create the destination folder remotely

From the Jump Box (not inside an Enter-PSSession prompt):

Invoke-Command -Session $session -ScriptBlock {
    New-Item -Path C:\Installers -ItemType Directory -Force
}

12. Copy the EXE to the Staff PC

Transfer the file over the PowerShell session and confirm it arrived:

Copy-Item -Path C:\Installers\7zip.exe -Destination C:\Installers\7zip.exe -ToSession $session
Invoke-Command -Session $session -ScriptBlock { Get-Item C:\Installers\7zip.exe }

13. Install 7-Zip silently

The official 7-Zip EXE installer supports /S. Install it on the Staff PC:

Invoke-Command -Session $session -ScriptBlock {
    $p = Start-Process "C:\Installers\7zip.exe" -ArgumentList "/S" -Wait -PassThru
    "Installer exit code: $($p.ExitCode)"
}

Exit code 0 normally means success. If it differs, investigate before continuing. Silent installation does not display an installer window on the Staff PC desktop.

Parameter guide: /S requests a silent 7-Zip installation; -Wait waits for the process to exit; -PassThru returns a process object; $p.ExitCode reports the installer result. An exit code of 0 usually means success, but verify the installed file too.

14. Verify remotely and visually

Check the installed executable from the Jump Box:

Invoke-Command -Session $session -ScriptBlock {
    Test-Path "C:\Program Files\7-Zip\7z.exe"
}

Check if 7-zip was installed on the staff PC, visually

15. Rename and restart the Staff PC (final challenge)

Free the remote session when finished:

Enter-PSSession -ComputerName $staffIP -Credential (Get-Credential)
Rename-Computer -NewName "STAFF-NEW" -Force
Exit-PSSession

To restart your Staff PC remotely from the Jump Box using PowerShell for the new name to take effect:

Restart the Staff PC through a new remote PowerShell command (use its IP address; the new name is not active yet):
Invoke-Command -ComputerName $staffIP -Credential (Get-Credential) -ScriptBlock { Restart-Computer -Force }
The connection will drop during reboot. Wait until the Staff PC is back online, reconnect by IP, and run hostname to verify the new name. Do not restart until all work is saved.

You can visually check the computer name on the staff PC.

16. Close the reusable session

The reusable session may already be disconnected by the restart. Remove it if present; a disconnected session can be removed locally.

Free the remote session when finished:

Remove-PSSession $session
Get-PSSession

Part F — Troubleshooting reference

Student completion checklist

Also confirm: I renamed and restarted my assigned Staff PC, reconnected, and verified its new hostname.

☐ I recorded both VM hostnames and IP addresses.

☐ I enabled and verified WinRM on the Staff PC.

☐ I tested connectivity and established an interactive session.

☐ I demonstrated at least three remote administrative commands.

☐ I transferred, installed, and verified 7-Zip remotely.

☐ I closed the reusable PowerShell session.

Reflection questions

What is the difference between Enter-PSSession and New-PSSession?
________________________________________________________________

Why did the Jump Box need TrustedHosts in this workgroup lab?
________________________________________________________________

Why is a silent installer useful for remote deployment?
________________________________________________________________

How would you confirm that a deployment succeeded without looking at the Staff PC desktop?
________________________________________________________________

Part G — Beyond the lab: Enterprise software deployment

In this lab, you remotely installed 7-Zip on one Staff PC. Organizations managing hundreds or thousands of endpoints typically use centralized tools to distribute software, schedule installations, monitor success, and report failures.

Key connection: These tools automate the same broad workflow practiced here—select target computers, deliver or obtain software, run the installation, and verify results. No additional software is required for this lab.

Jump Box | Windows 11; PowerShell 5.1; local administrator access
Staff PC | Windows 11; same reachable classroom network; local administrator account with password
Network | Use each student’s assigned IP addresses; TCP 5985 for WinRM HTTP
Software | Official 7-Zip 64-bit .exe installer; save as C:\Installers\7zip.exe on Jump Box
Estimated duration | 45–60 minutes
Symptom | Check
TrustedHosts error | Run PowerShell as Administrator; check Get-Service WinRM and Test-WSMan localhost on Jump Box.
TCP 5985 fails | Confirm Staff IP, VM network, WinRM listener, network profile and Staff PC firewall.
Access denied | Check credentials, Staff PC administrator membership, and workgroup remote UAC restrictions; ask instructor before changing security policy.
$session is null | Exit interactive session; create New-PSSession on Jump Box and confirm Get-PSSession shows Opened.
Parser error at [STAFF_IP] | Do not paste the PowerShell prompt or error output; copy commands only.
Installer not found | Check Test-Path on Jump Box and Get-Item through remote session.
Platform | Deployment approach | Typical purpose
Microsoft Intune | Cloud-based endpoint management | Deploy applications and manage enrolled devices over the internet.
Microsoft Configuration Manager | Primarily on-premises, with cloud integration | Deploy applications, updates, and operating systems across managed computers.
PDQ Deploy | Primarily on-premises Windows administration | Deploy and update software across reachable Windows computers.
