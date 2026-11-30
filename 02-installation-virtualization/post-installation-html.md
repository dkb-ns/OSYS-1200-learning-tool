# Post Installation

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

[Skip to lesson](#main)

****
Introduction to Windows Administration

REMOTE LESSON ·

# Windows 11 post-installation

The desktop is only the beginning. Learn the checks that make a Windows VM ready for the next lab.

**Powered by AI:** This lesson and its conceptual illustrations were prepared with generative AI for instructor review. The illustrations are teaching metaphors, not vendor screenshots. Course outcomes, instructor direction and cited vendor documentation remain authoritative.

* [Baseline](#baseline)
* [Updates](#updates)
* [Drivers & Tools](#drivers)
* [Security](#security)
* [Network](#network)
* [Checkpoint](#checkpoint)
* [Discussion](#discussion)
* [Next lab](#lab)
* [References](#references)

## Today’s class

In the lab, you created a VMware VM and began installing Windows. Last remote class covered OOBE, Audit Mode and VMware Tools. The scheduled in-person class did not take place this week because of the holiday.

**Today:** observe the instructor’s demonstration, explain the checks and discuss troubleshooting. You do not need access to the campus VMware machines.

**Next in-person class:** resume your existing VM, complete installation, and apply this checklist.

### Learning goals

* Explain the checks after a Windows installation.
* Identify evidence that a system works.
* Choose a sensible first troubleshooting step.
* Maintain a short support record and prepare a clean VM checkpoint.

Course alignment: installing and configuring Windows, using built-in administration and security tools, and maintaining support documentation.

## 1. Record the Windows baseline

GenAI conceptual illustration

A baseline is a documented working condition that you can compare with later changes.

1. Inside the **Windows guest**, open **Settings > System > About**.
2. Record the Windows edition, version, OS build, device name and installed RAM.
3. Press **Win + R**, enter `winver`, and confirm the version and build.

**Edition** identifies the product and licensed features. **Version** identifies the release. **OS build** identifies its installed revision.

Check the guest, not the physical host. Record actual values rather than assuming the ISO label tells you the current build.

## 2. Check identity and activation

GenAI conceptual illustration

The VMware library name and the Windows computer name are separate identifiers.

1. Use the instructor’s naming convention for the Windows guest.
2. Open **Settings > System > Activation**.
3. Record the activation status. If there is an error, record the exact message or code.

Renaming Windows may require a restart. An installed Education edition does not automatically prove that the VM is activated or correctly licensed. Use the school’s approved licensing process.

## 3. Install approved updates

GenAI conceptual illustration

1. Open **Settings > Windows Update**.
2. Select **Check for updates** and read the result.
3. Install the updates approved for the class.
4. Restart if Windows requests it, then check the status again.

Security updates address vulnerabilities. Quality updates also address reliability. Feature updates change the Windows release. Follow instructor direction for optional, preview and feature updates.

**Evidence:** record the displayed update status and any outstanding restart requirement.

## 4. Confirm update completion

GenAI conceptual illustration

Downloading an update and completing its installation are different stages. Some updates require a restart to finish.

1. Read the restart prompt before acting.
2. Allow the update to finish.
3. Sign in again and revisit Windows Update.
4. If it fails, record the error code and investigate connectivity or disk space as appropriate.

A paused progress percentage does not by itself prove that the VM is frozen. Avoid forcing the power off during an update.

**Discuss:** Why can Windows still work while an update says “restart required”?

## 5. Inspect drivers in Device Manager

GenAI conceptual illustration

A driver lets Windows communicate with hardware, including the virtual hardware VMware provides.

1. Right-click **Start** and open **Device Manager**.
2. Expand **Display adapters** and **Network adapters**.
3. Look for warning symbols and unknown devices.
4. Open a device’s **Properties** and read its status.

A warning is a starting point for diagnosis. Prefer Windows Update and approved vendor packages to random driver download websites.

## 6. Verify VMware Tools

GenAI conceptual illustration

Last remote class introduced VMware Tools. The next lab will include completing its installation and checking the result.

1. Complete the instructor-directed VMware Tools installation.
2. Restart the guest if prompted.
3. Check whether the guest display resizes appropriately.
4. Check mouse movement between the guest and host.
5. Review virtual device drivers and record anything that still fails.

Menu labels and installation media availability vary with the Workstation version. Clipboard behaviour also depends on guest isolation settings and policy. VMware Tools alone does not guarantee internet access.

## 7. Review Windows Security

GenAI conceptual illustration

1. Open **Windows Security**.
2. Review **Virus & threat protection**, protection updates and any item requiring attention.
3. Run a **Quick scan** as directed.
4. Open **Firewall & network protection**. Identify the active profile and confirm the firewall is on.

**Public** networks use more restrictive settings. **Private** networks represent trusted environments. The **Domain** profile relates to domain-authenticated connectivity.

Choose the profile for the actual environment. Keep the firewall enabled while gathering evidence about a network problem.

Organization policy or another antivirus product may manage some settings. A clean quick scan is useful evidence, but it does not guarantee that a system can never be compromised.

## 8. Verify guest networking

GenAI conceptual illustration

1. Confirm the virtual network adapter is connected in VMware.
2. Use the class **NAT** setting.
3. Open a command prompt **inside the guest** and run `ipconfig`.
4. Identify the IPv4 address and default gateway. Use `ipconfig /all` when you need more detail, including DNS information.
5. Test an instructor-approved website in the guest browser.

NAT normally lets the guest use the host’s connection. An IP address alone does not prove that web access works. A failed ping alone does not prove the internet is down.

## 9. Check time, storage and a normal restart

GenAI conceptual illustration

* **Time:** check **Settings > Time & language > Date & time**. Confirm the date and the correct local time zone.
* **Guest storage:** check available space on the guest’s C: drive through **Settings > System > Storage**.
* **Host storage:** check space on the physical drive holding the VM files.
* **Restart:** confirm a normal Windows restart returns to the expected sign-in screen and desktop.

The guest can show free disk space while the host’s physical disk is nearly full. Check both locations.

## 10. Create the clean base checkpoint

GenAI conceptual illustration

1. Finish approved updates and all required restarts.
2. Verify the desktop, VMware Tools, security status and networking.
3. Disconnect installation media after installation is complete. Eject VMware Tools media after its setup finishes.
4. For this classroom base checkpoint, shut down the guest normally.
5. Use VMware’s snapshot controls to create `Clean-Windows-11-Base`.
6. Add the date, Windows build and completed checks to its description.

A clean checkpoint gives you a known working state before later administration labs.

## 11. Suspend, snapshot and backup

GenAI conceptual illustration

Choosing the right recovery option

| Option | Purpose | Important limit |
| --- | --- | --- |
| Suspend | Resume the running session later. | Does not create an independent backup. |
| Snapshot | Return the VM to an earlier state. | Depends on underlying VM files. Reverting can remove later work. |
| Backup | Recover if VM files are lost or damaged. | Store independently using an approved backup method. |

For a file-based Workstation VM backup, shut the guest down rather than leaving it running or suspended.

**Discuss:** Which option can protect against failure of the physical drive containing the VM?

## 12. Maintain a support record

GenAI conceptual illustration

Document what you changed, how you tested it, and what still needs attention.

```
Date: __________________________
Windows edition / version / build: __________________________
VMware Tools and restart status: __________________________
Windows Update status: __________________________
Security / firewall status: __________________________
Network test and result: __________________________
Snapshot name and date: __________________________
Outstanding issue / exact error: __________________________
Next action: __________________________
```

Keep passwords, product keys and recovery secrets out of the ordinary support log.

## 13. Troubleshooting discussion

GenAI conceptual illustration

### Scenario A: the tiny desktop

Windows starts, but the guest display is tiny. Resizing the VMware window changes nothing.

**Respond:** What would you inspect first? What evidence would confirm the fix?

Review the reasoning after discussion

Check VMware Tools installation and the required restart, the guest display driver, and Workstation display or autofit settings. Verify by resizing the window and checking the guest resolution. More RAM is not the first response to this symptom.

### Scenario B: the guest has no internet

The host can browse websites, but the Windows guest cannot.

**Respond:** What would you check inside VMware? What would you check inside Windows?

Review the reasoning after discussion

Check the virtual adapter’s connection and class NAT setting. Then inspect the guest adapter, IP configuration, gateway and DNS/browser results. Keep the firewall enabled while gathering evidence. Change one setting at a time and record the result.

## 14. Next in-person class

GenAI conceptual illustration

Resume your existing VM from its actual stopping point. Students may be at different stages.

1. Resume the VM and finish the Windows installation.
2. Complete normal OOBE using the instructor-directed account and settings.
3. Reach the desktop and install VMware Tools.
4. Complete the post-installation checks in this lesson.
5. Document the results and create the clean base snapshot.

Audit Mode and Sysprep remain instructor-directed deployment topics. Do not use them on your own VM unless directed.

## Your next-lab checklist

* Finish installation and instructor-directed OOBE.
* Install VMware Tools and restart if required.
* Record the Windows baseline and activation status.
* Complete approved updates and required restarts.
* Review Device Manager and Windows Security.
* Verify the network, time zone and storage.
* Confirm a normal restart works.
* Disconnect completed installation media.
* Create Clean-Windows-11-Base and record its description.
* Document any outstanding issue and next action.

## Exit ticket

Respond in chat or as directed by your instructor:

1. Name one post-installation check and explain why it matters.
2. Describe the evidence that shows the check passed.
3. Explain the difference between a snapshot and an independent backup.

## References

* [Microsoft Support: Install Windows updates](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/install-windows-updates)
* [Microsoft Support: Windows Update FAQ](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/windows-update-faq)
* [Microsoft Support: Update drivers through Device Manager](https://support.microsoft.com/en-us/windows/update-drivers-through-device-manager-in-windows-ec62f46c-ff14-c91d-eead-d7126dc1f7b6)
* [Microsoft Support: Activate Windows](https://support.microsoft.com/en-us/windows/activation/activate-windows)
* [Microsoft Support: Stay protected with Windows Security](https://support.microsoft.com/en-us/windows/security/windows-security/stay-protected-with-the-windows-security-app)
* [Microsoft Support: Firewall and network protection](https://support.microsoft.com/en-us/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app)
* [Broadcom / VMware: technical documentation](https://techdocs.broadcom.com/)
* [Broadcom: Best practices when backing up a VMware VM](https://knowledge.broadcom.com/external/article/304707/best-practices-when-backing-up-a-vmware.html)
* Instructor-provided Week 3 lessons: Virtualization & VMware, and OOBE, Audit Mode & VMware Tools.

Sources consulted . Windows paths and available options may vary with edition, updates and organization policy.

[Back to the lesson](#main)
