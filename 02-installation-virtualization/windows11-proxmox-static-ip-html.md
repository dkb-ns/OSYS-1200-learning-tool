# Windows11 Proxmox Static IP

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

# Give your Proxmox VM a static IP address

Configure the Windows 11 guest, then verify its connection.

## What you are doing

Our student networks have **no DHCP service** to provide addresses automatically. You will enter a static IPv4 address so your Windows VM can communicate on your assigned network.

**Work inside the Windows VM through its Proxmox Console.** Your physical laptop or classroom computer keeps its existing network settings.

**Client address range: 10.250.x.200–10.250.x.253**
Replace **x** with your assigned student VLAN number. Choose an address allocated to this VM that no other device in that VLAN uses. Do not type the letter x or the entire range into Windows.

## 1. Write down your network settings

The following example uses **VLAN 53** and an available client address ending in **.200**. Substitute your assigned VLAN and client address.

Class addressing plan and worked example

| Windows field | Your lab setting | Example: VLAN 53 |
| --- | --- | --- |
| IP address | One unused address in 10.250.x.200–253 | **10.250.53.200** |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Gateway | 10.250.x.1 | 10.250.53.1 |
| Preferred DNS | Google DNS | 8.8.8.8 |
| Alternate DNS | Leave blank for this lab | Blank |

**Mask or prefix?** If your Windows build asks for **Subnet prefix length**, enter **24**. If it asks for **Subnet mask**, enter **255.255.255.0**. These describe the same /24 network.

IP address
:   Identifies this VM. Each VM needs its own address within its VLAN.

Subnet mask
:   Defines which addresses belong to the local subnet. With this /24 plan, the first three numbers identify the network.

Gateway
:   The router address Windows uses to reach other networks.

DNS server
:   Resolves names such as www.microsoft.com to IP addresses.

**Address reminders:** .100–.199 is the server range. This client exercise uses .200–.253 only. Do not choose .254 for this exercise. In our /24 subnet, .0 identifies the network and .255 is the broadcast address. The gateway already uses .1.

## 2. Check the VM’s Proxmox network

1. Select **your Windows 11 VM** in Proxmox.
2. Open **Hardware** and inspect **Network Device** (usually net0).
3. Confirm that it uses the instructor-assigned bridge or VNet and the correct student VLAN. Where this lab uses a VLAN tag, it must match your assigned VLAN.
4. Confirm the virtual network device is connected. Start the VM, open **Console**, and sign in to Windows with an account permitted to change network settings.

**Both settings must agree.** A VM attached to VLAN 53 uses the 10.250.53.0/24 network. Typing a 10.250.54.x address in Windows does not move that VM to VLAN 54. Keep the assigned bridge/VNet; ask your instructor if its name or VLAN is unclear.

## 3. Open Windows Ethernet settings

1. Inside the VM, select **Start → Settings**.
2. Open **Network & internet → Ethernet**. Select the connected Ethernet adapter if Windows shows a choice.
3. Find **IP assignment** and select its **Edit** button.

The Proxmox virtual network adapter normally appears as **Ethernet**, even when your physical laptop uses Wi-Fi.

**Screenshot 1.** Select Edit beside **IP assignment**. Source: GL.iNet documentation. The pictured 10.1.4.x address is a source example, not our lab address.

## 4. Enter the static IPv4 configuration

1. Change **Automatic (DHCP)** to **Manual**.
2. Turn **IPv4** on.
3. Enter your chosen IP address, subnet mask and gateway from the table in Step 1.
4. Enter **8.8.8.8** for Preferred DNS. Leave Alternate DNS blank. For this introductory lab, use **DNS over HTTPS: Off** if that option appears.
5. Review every number, then select **Save**.

If DNS fields are in a separate window on your build, save the IP settings first. Then select **Edit** beside **DNS server assignment**, choose Manual, enable IPv4, enter 8.8.8.8, and save.

Configure IPv4 for this activity. Leave the adapter’s existing IPv6 configuration unchanged.

**Use your lab values, not the screenshot’s numbers.**
For our VLAN 53 example: IP **10.250.53.200**, mask **255.255.255.0**, gateway **10.250.53.1**, DNS **8.8.8.8**. Your own VLAN may be different.

**Screenshot 2.** Use these field labels to enter your lab settings. This source screenshot shows the same IP-entry dialog over a Wi-Fi page; your VM uses Ethernet. The top of the dialog is scrolled past the Manual and IPv4 controls. Source: GL.iNet documentation.

## 5. Verify before you finish

1. Return to the Ethernet page. Confirm **IP assignment: Manual**.
2. Check the displayed IPv4 address and DNS server. Reopen Edit to confirm the mask and gateway if they are not visible on the summary.
3. Inside the VM, open a browser and visit <https://www.microsoft.com/>. A successful load checks useful end-to-end connectivity, including name resolution.
4. If your instructor provides an internal service address, test that too. Reachability depends on the service and the lab’s network rules.
5. Record your VM name, VLAN and chosen IP so you do not reuse that address for another clone.

**Keep evidence:** capture the Ethernet page showing the manual IPv4 address and DNS, plus your successful browser test. Avoid capturing passwords or unrelated personal information.

## If it does not work

| What you see | What to check |
| --- | --- |
| No Ethernet adapter | Inspect the VM’s Network Device in Proxmox. If the VM uses VirtIO, Windows needs its network driver. Ask your instructor to check the template/driver before changing adapter models. |
| 169.254.x.x address | The intended static address is not active on that adapter. Recheck IP assignment, the adapter you edited, and whether Save succeeded. |
| Correct-looking IP, no connection | Check the Proxmox VLAN/bridge, the /24 mask, and the gateway’s third number. Confirm the address is not already assigned to another VM. |
| An internal IP works, website names fail | Check DNS is 8.8.8.8. DNS reachability and the internet route may also need instructor investigation. |
| Settings will not save | Use numbers and dots only in address fields. Check mask versus prefix length, required fields, and administrator authorization. |

If the connection fails, return to the same Settings page through **Proxmox Console** and correct the values. Leaving the VM on DHCP will not provide an address on this lab network.

## Completion check

* My VM uses my assigned student VLAN.
* My client address ends in **200–253** and is unique in that VLAN.
* My mask is **255.255.255.0** (or prefix **24**).
* My gateway is **10.250.x.1** and DNS is **8.8.8.8**.
* I saved the settings and recorded my connection-test result.

**Explain it:** Why do two VMs in the same VLAN need different IP addresses? What does the gateway do that DNS does not?

## Sources and screenshot credits

* [Microsoft Support: Essential Network Settings and Tasks in Windows](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows) — Windows IP assignment, DNS and verification.
* [GL.iNet: Manually configure static IP on client devices](https://docs.gl-inet.com/router/en/4/tutorials/manually_configure_static_ip/) — Windows 11 screenshots reproduced from this guide, with its existing red field highlights. Interface labels can vary by Windows build. Screenshots are reference examples, not captures of the class VM.
* [Proxmox VE: Network Configuration](https://pve.proxmox.com/wiki/Network_Configuration) — bridges and guest VLAN assignment.
* [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf) — virtual network adapters and guest drivers.

Lab addressing follows the instructor’s plan. Client range for this guide: **10.250.x.200–253**. References accessed .

AI generated, instructor reviewed
