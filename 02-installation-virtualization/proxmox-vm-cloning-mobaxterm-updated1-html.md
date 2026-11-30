# Proxmox VM Cloning  MobaXterm UPDATED1

> Converted source text. Images omitted; classroom network addresses replaced with illustrative values. Use instructor-assigned settings for actual labs.

Powered by AI • instructor reviewed

Proxmox VE • Student VM Guide

# How to Clone a VM from a Proxmox Template

Use this guide to create a Windows 11 or Ubuntu Server VM from the approved Proxmox templates and connect it to your assigned student network.

## Before you begin

You have an assigned **VM ID range**, **lab resource pool**, and **lab VNet/VLAN**. Use only the resources assigned to you.

**Student lab VMs must use Linked Clone.** Do not create a Full Clone unless your instructor specifically tells you to.

Step 1

## Log in to Proxmox

Use the instructor-approved access procedure and server address.

Use the instructor-approved access procedure and server address.

Use the Proxmox VE authentication server realm when signing in.

Step 2

## Choose the correct template

Once logged in, look on the left side of the Proxmox interface. Use the Windows 11 or Ubuntu Server template assigned for your lab.

The approved Windows 11 and Ubuntu Server templates appear under the Proxmox node.

Step 3

## Start the clone

Right-click the template you want to use, then select **Clone**.

Right-click the template and select Clone.

Step 4

## Enter the VM details

In the Clone VM window, use a VM ID within your assigned range. For example, if your range is `1000-1100`, your first VM can use `1000`, the next `1001`, and so on.

**Name:** Begin the VM name with your initials followed by a hyphen so ownership is easy to identify. Examples: `xx-win11` or `xx-ubuntu01`.

**Resource Pool:** Select the pool that matches your assigned lab, for example `lab-example`. The resource pool has already been created for you.

**Mode:** Select **Linked Clone**.

Example clone settings. Use your own assigned VM ID, initials, and lab pool.

VMs that cannot be identified by name may be removed. Always start the VM name with your initials.

Step 5

## Change the network bridge before starting the VM

After the clone appears, **do not start it yet**. Select the new VM, open **Hardware**, and then open **Network Device (net0)**.

Open Hardware and select Network Device (net0).

Change the **Bridge** from `vmbr0` to the VNet/bridge that matches your assigned lab, for example `lab-example`.

**Leave VLAN Tag set to “no VLAN.”** The VLAN mapping is already handled by Proxmox SDN. Do not enter your VLAN number in this field.

Select your lab VNet/bridge and leave VLAN Tag set to no VLAN.

Step 6

## Start the VM

Verify that **net0** now shows your lab VNet/bridge. Then click **Start** to boot the VM.

Confirm the bridge before starting the VM.

Step 7

## Use a static IP address

Your student network does **not** provide DHCP by default. Configure a static IP address unless a later lab specifically instructs you to deploy a DHCP server.

Each student is assigned a VLAN and a matching `10.250.x.0/24` network. Replace `x` with your assigned VLAN number.

| Purpose | Addressing |
| --- | --- |
| Network | `10.250.x.0/24` |
| Default gateway | `10.250.x.1` |
| Server addresses | `10.250.x.100` to `10.250.x.199` |
| Desktop/client addresses | `10.250.x.200` to `10.250.x.253` |

**Example:** If your VLAN is `65`, your network is `10.250.65.0/24` and your default gateway is `10.250.65.1`.

## After the clone starts: configure the guest network

The Proxmox VNet/bridge selects your VLAN, but the operating system inside the VM still needs a unique IP address from your assigned subnet.

Do not reuse an IP address that is already assigned to another VM.

### Windows 11 clone

The Windows 11 template is prepared so that clones do not inherit the template's temporary static IP. Because your lab VNet has no DHCP service, configure a unique static IPv4 address after the clone boots.

* Open the Windows network settings for the Ethernet adapter and edit the IPv4 assignment manually.
* Use an address from the desktop/client range: `10.250.x.200` to `10.250.x.253`.
* Use subnet prefix `/24` (subnet mask `255.255.255.0`).
* Use `10.250.x.1` as the default gateway.
* Use the DNS server specified by your instructor or lab instructions.

**Example for VLAN 65:** `10.250.65.200/24` with gateway `10.250.65.1`.

### Ubuntu Server clone

After cloning Ubuntu Server, check and update Netplan so the clone uses a unique static IP address on your assigned network. The exact Netplan filename can vary, so first identify the existing YAML file.

```
ls /etc/netplan
```

Edit the existing `.yaml` file shown by that command:

```
sudo nano /etc/netplan/<your-netplan-file>.yaml
```

* Change the IP address so it is unique and within the server range: `10.250.x.100` to `10.250.x.199`.
* Use `/24` for the subnet prefix.
* Use `10.250.x.1` as the default gateway.
* Keep the existing network interface name shown in the Netplan file; do not guess or rename it.

**YAML formatting matters.** Indentation is significant in Netplan files. Be careful not to change spacing or alignment accidentally.

Before applying the change, validate it when possible:

```
sudo netplan try
```

Then apply the configuration:

```
sudo netplan apply
```

Verify the address and routing:

```
ip -br addr
ip route
```

**Example for VLAN 65:** a server could use `10.250.65.100/24` with gateway `10.250.65.1`, provided that address is not already in use.

### After networking works: switch to MobaXterm

Use the Proxmox console/noVNC viewer for the initial boot and Netplan change. Once your Ubuntu Server has its assigned static IP and network connectivity is working, move to **MobaXterm** and connect to the VM using SSH for the rest of the lab.

**Why switch?** The Proxmox console is useful when the VM has no network connection, but it is less convenient for normal server administration. MobaXterm gives you a full SSH terminal with easier scrolling, selecting text, and copy/paste for longer commands and scripts.

1. Verify the VM has the correct IP address with `ip -br addr`.
2. Verify the default route with `ip route`.
3. Test the gateway, for example: `ping -c 4 10.250.x.1`.
4. Open **MobaXterm** on your workstation.
5. Create an **SSH** session.
6. Enter the Ubuntu Server's assigned IP address as the remote host.
7. Enter your Ubuntu username and connect.
8. Accept the SSH host-key prompt if asked.
9. Continue the Linux command review and GLPI installation from the MobaXterm terminal.

**Keep the Proxmox console available as a recovery tool.** If Netplan is incorrect or SSH cannot connect, return to the Proxmox console to repair the network configuration.

## Final check

* The VM ID is inside your assigned range.
* The VM is in your lab resource pool.
* The clone mode was **Linked Clone**.
* `net0` uses your lab VNet/bridge, not `vmbr0`.
* The VLAN Tag field in Proxmox is left at **no VLAN**.
* The guest operating system has a unique static IP from the correct server or client range.
* The default gateway is `10.250.x.1` for your assigned VLAN.
* After networking is verified, I can connect to the Ubuntu Server with MobaXterm over SSH.

## Why this matters

Cloning a template saves setup time, but each cloned VM still needs its own identity and network configuration. Correct VM IDs, naming, resource pools, VNet selection, and unique IP addresses keep the shared Proxmox environment organized and prevent conflicts.

Powered by AI • Instructor reviewed
