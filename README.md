# DHCP-Configuration

A hands-on lab that sets up a Windows Server DHCP service the way a corporate network would: three scopes for three kinds of network, exclusions that protect infrastructure addresses, scope options for the gateway and DNS, lease duration and how it should fit each kind of device, and a reservation for a printer. It builds on the domain from my [first Active Directory lab](https://github.com/MattheuSegura/active-directory-lab-vmware), my [second lab on directories and identities](https://github.com/MattheuSegura/Active-Directory-Lab-Directories-Identities) and my [third lab on authentication and DNS](https://github.com/MattheuSegura/Active-Directory-Lab-Authentication-DNS).

---

## 1. Summary

I installed the DHCP Server role on my existing domain controller, `DC01`, and configured it entirely from the DHCP management console. DHCP is the service that hands IP addresses and network settings to devices automatically, so nobody has to type them in by hand. A DHCP server does nothing until it has at least one **scope**: a range of addresses for one network, plus the rules for handing them out.

I built three scopes for a pretend corporate network: a Users LAN, a Corporate Voice network and a Guest Wi-Fi network. Each one has an exclusion range that keeps part of the address pool away from clients, a lease duration, and options that tell clients their gateway, DNS server and domain name. I then created one reservation so a printer always receives the same address.

The lab suggests a different lease duration for each network: 8 hours, 1 day and 2 hours. I left all three scopes at the wizard's default of 8 days, so the lease durations below are the defaults, and the lab's suggested values are explained as the design reasoning.

This lab is server-side only. The lab is written for a cloud environment where virtual machine network cards get their addresses from the platform and ignore a Windows DHCP server, and my VMware network does not have clients on these pretend subnets either. Success here means the configuration is correct and can be validated from the server, not that a client received a lease.

## 2. Lab Environment

This lab reuses the environment from the previous labs. No new machines were added and nothing on the network changed.

| Component | Details |
|---|---|
| **Host OS** | Windows 11 Pro |
| **Hypervisor** | VMware Workstation Pro |
| **DC01** | Windows Server 2025 Standard Evaluation, 8 GB RAM, 2 vCPU. Roles: AD DS, DNS, Global Catalog, and now DHCP Server. Static IP: `192.168.161.128` / `255.255.255.0` |
| **Lab network** | VMware NAT network, `192.168.161.0/24` |
| **Domain** | `lab.local` (NetBIOS: `LAB`) |
| **New in this lab** | DHCP Server role on `DC01`, with three IPv4 scopes and one reservation |

The lab guide calls the server `dc1`. In my environment it is `DC01` (`dc01.lab.local`).

The three scopes describe pretend networks. None of them is the real `192.168.161.0/24` network that my VMs use:

| Network | Subnet | Default gateway (option 003) |
|---|---|---|
| Users LAN | `192.168.1.0/24` | `192.168.1.254` |
| Corporate Voice | `192.168.2.0/24` | `192.168.2.254` |
| Guest Wi-Fi | `192.168.3.0/24` | `192.168.3.254` |

No device has the `.254` address in any of these subnets. In a real network that address would usually belong to the firewall or router at the edge of each network. In a real network, routers or Layer 3 switches would also relay each subnet's DHCP requests to this server.

## 3. Build Walkthrough

### 3.1 Install the DHCP Server role
On `DC01`, in **Server Manager**, selected **Manage > Add Roles and Features** and chose a role-based installation on `DC01` from the server pool. I checked **DHCP Server**, accepted the management tools with **Add Features**, and clicked through to **Install**. Afterward, **Tools** in Server Manager listed **DHCP**, and the dashboard shows a DHCP tile, which confirms the role is installed.

After the install, Server Manager prompted for a post-install configuration step. I completed it and authorized the DHCP server in Active Directory. A DHCP server that belongs to a domain must be authorized before it can hand out addresses. That is a security control: it stops an unauthorized server from handing out leases on the network.

At this point DHCP is installed and authorized but has no scopes. Until a scope exists, it hands out nothing.

### 3.2 Open the DHCP console
In Server Manager, selected **Tools > DHCP**. The console shows `dc01.lab.local` with **IPv4** and **IPv6** underneath. Every screenshot below is from this console.

### 3.3 Create the Users LAN scope
Right-clicked **IPv4 > New Scope** and entered:

| Setting | Value |
|---|---|
| Name | Users LAN |
| Start / end address | `192.168.1.10` to `192.168.1.200` |
| Subnet mask | `255.255.255.0` (length 24) |
| Exclusion | `192.168.1.10` to `192.168.1.20` |
| Lease duration | 8 days (default). The lab suggests 8 hours. |

![Users LAN address range](screenshots/01_users_lan_ip_range.png)

The **Length** and **Subnet mask** fields are two ways of writing the same thing: 24 bits of network, which is `255.255.255.0`.

The exclusion range is added on the next page. It lists `192.168.1.10 to 192.168.1.20` as an excluded range. This block is meant for printers, access points and other devices with fixed addresses.

![Users LAN exclusion](screenshots/02_users_lan_exclusion.png)

The wizard then asks for the lease duration. I left it at the default of 8 days. The lab suggests 8 hours for this employee-workstation scope, which suits desktops that connect and disconnect during a working day.

![Lease Duration page of the New Scope Wizard](screenshots/03_users_lan_lease_page.png)

I activated the scope at the end of the wizard. The lab notes that a subnet this size would not normally need exclusions inside the pool. I added them for practice.

### 3.4 Create the Corporate Voice scope
Created a second scope under **IPv4** with the same wizard:

| Setting | Value |
|---|---|
| Name | Corporate Voice |
| Start / end address | `192.168.2.10` to `192.168.2.150` |
| Subnet mask | `255.255.255.0` (length 24) |
| Exclusion | `192.168.2.10` to `192.168.2.30` |
| Lease duration | 8 days (default). The lab suggests 1 day. |

![Corporate Voice address range](screenshots/04_corporate_voice_ip_range.png)

The excluded block is for voice gateways and call managers. VoIP phones depend heavily on DHCP and often share a subnet with voice equipment that has a fixed address.

![Corporate Voice exclusion](screenshots/05_corporate_voice_exclusion.png)

### 3.5 Create the Guest Wi-Fi scope
Created a third scope:

| Setting | Value |
|---|---|
| Name | Guest Wi-Fi |
| Start / end address | `192.168.3.50` to `192.168.3.250` |
| Subnet mask | `255.255.255.0` (length 24) |
| Exclusion | `192.168.3.50` to `192.168.3.60` |
| Lease duration | 8 days (default). The lab suggests 2 hours. |

![Guest Wi-Fi address range](screenshots/06_guest_wifi_ip_range.png)

The excluded block is for wireless controllers and captive-portal appliances. Guest networks favor short leases because devices come and go constantly, so a short lease returns an address to the pool quickly. With the default 8 days, a guest device that leaves keeps its address reserved for far longer than needed.

![Guest Wi-Fi exclusion](screenshots/07_guest_wifi_exclusion.png)

After the third scope, the console lists all three under **IPv4**: Guest Wi-Fi (`192.168.3.0`), Corporate Voice (`192.168.2.0`) and Users LAN (`192.168.1.0`).

![Three scopes created](screenshots/08_three_scopes_created.png)

Putting the three scopes side by side shows what each exclusion does to the pool:

| Scope | Pool | Excluded | Addresses clients can receive |
|---|---|---|---|
| Users LAN | `.10` to `.200` | `.10` to `.20` | `.21` to `.200` (180) |
| Corporate Voice | `.10` to `.150` | `.10` to `.30` | `.31` to `.150` (120) |
| Guest Wi-Fi | `.50` to `.250` | `.50` to `.60` | `.61` to `.250` (190) |

An exclusion only matters when it sits inside the pool. The server never offers an excluded address, so that range stays free for devices that are set up by hand.

### 3.6 Configure scope options
A scope says which addresses to give out. **Options** say what else the client should be told. For each scope, expanded it and right-clicked **Scope Options > Configure Options**, then set:

| Option | Meaning | Value |
|---|---|---|
| 003 Router | The client's default gateway | `192.168.X.254` for that scope's subnet |
| 006 DNS Servers | Which DNS server to use | `192.168.161.128` (`DC01`) |
| 015 DNS Domain Name | The client's DNS domain | `lab.local` |

Guest Wi-Fi (`003` = `192.168.3.254`):

![Guest Wi-Fi scope options](screenshots/09_guest_wifi_scope_options.png)

Corporate Voice (`003` = `192.168.2.254`):

![Corporate Voice scope options](screenshots/10_corporate_voice_scope_options.png)

Users LAN (`003` = `192.168.1.254`):

![Users LAN scope options](screenshots/11_users_lan_scope_options.png)

All three show the same DNS server and domain name, and each has its own gateway. The gateway has to differ because a gateway must live inside the client's own subnet. DNS is the same everywhere because every client in this design should use the domain controller's DNS, which is the same lesson as in the authentication lab: a domain member needs a DNS server that knows the domain's zone.

The option `Policy Name` column reads `None` for all three, which means these are plain scope options and not policy-specific ones.

### 3.7 Create a reservation
Expanded the Users LAN scope, right-clicked **Reservations > New Reservation**, and created an entry for `192.168.1.15`, named `Printer`, with a placeholder MAC address, since no real printer exists in this lab.

![Printer reservation](screenshots/12_printer_reservation.png)

A reservation ties an address to a device's MAC address. The device still asks for its address through DHCP, but it always receives the same one. That is better than typing a static address into the device, because the assignment stays visible and managed in one place, and the gateway, DNS and other options still reach it.

### 3.8 Validate the configuration from the server
Since clients cannot test a lease here, I validated from the server side. The final screenshot shows Server Manager on the left, with the DHCP tile reporting manageability, and the DHCP console on the right with all three scopes marked **\*\* Active \*\***.

![Validation: all three scopes active](screenshots/13_validation_scopes_active.png)

| Check | Evidence |
|---|---|
| All scopes show Active | Users LAN, Corporate Voice and Guest Wi-Fi each show `** Active **` in the console |
| Exclusions fall inside the scope ranges | `.10`-`.20` inside `.10`-`.200`; `.10`-`.30` inside `.10`-`.150`; `.50`-`.60` inside `.50`-`.250` (screenshots 01 to 07) |
| Options reflect the correct gateway and DNS | Screenshots 09 to 11 show `003` as `.254` for each subnet, `006` as `192.168.161.128`, and `015` as `lab.local` |
| Reservation appears under the correct scope | `[192.168.1.15] Printer` under Users LAN (screenshot 12) |
| DHCP service is running | I restarted the DHCP service and confirmed it was running. The DHCP tile in Server Manager shows manageability with no events or services flagged (screenshot 13) |

In the first screenshots, the IPv4 icon in the console carries a red arrow and the right pane carries an **Authorize the DHCP Server** notice. After I restarted the DHCP service, the console showed the server as running with all three scopes active and ready to distribute addresses. The final screenshot shows the IPv4 icon with a green indicator.

## 4. Key Takeaways

- A DHCP server needs at least one scope before it hands out anything, and a domain member's DHCP server must also be authorized in Active Directory.
- A scope represents one subnet. Exclusions protect addresses inside that subnet for devices configured by hand.
- An exclusion only matters when it sits inside the scope's address pool.
- Lease duration should match how quickly devices come and go: short for guest Wi-Fi, longer for stable devices.
- Options deliver the rest of the settings: gateway (003), DNS servers (006) and DNS domain name (015). The gateway differs per subnet, and DNS usually does not.
- A reservation gives a device a consistent address and keeps it centrally managed, which a hand-typed static address does not.
- Correct configuration can be validated from the server without any client: scope state, ranges, exclusions, options, reservations and the service itself.

## 5. Troubleshooting Approach

When a client does not get an address or gets the wrong one, I would work from the client outward:
1. Check what the client actually has with `ipconfig /all`. An address starting `169.254` means it never received a lease.
2. Confirm the client can reach the DHCP server, or a relay agent on its subnet that forwards requests to it. DHCP starts with a broadcast, which routers do not forward by themselves.
3. On the server, confirm the DHCP Server service is running and that the server is authorized in Active Directory.
4. Confirm a scope exists for the client's subnet and shows Active. A server only answers requests from a subnet it has a scope for.
5. Check whether the pool is exhausted: look at the scope's address leases and the size of the pool left after exclusions.
6. Check whether the address was excluded or reserved for another device.
7. Check that options 003 and 006 are correct for that subnet, because a client can get an address and still be unable to reach anything.
8. Release and renew on the client (`ipconfig /release` then `ipconfig /renew`) only after the server side is confirmed.

## 6. Skills Demonstrated

- Installing and managing a Windows Server role through Server Manager
- Designing and creating multiple DHCP scopes for different network types
- Using exclusions to protect infrastructure addresses, and calculating the usable pool after exclusions
- Configuring DHCP options (003 router, 006 DNS servers, 015 DNS domain name) per scope
- Understanding how lease duration should match device behavior
- Creating DHCP reservations and explaining when to use them instead of static addresses
- Validating a service from the server side when client testing is not possible
- Understanding DHCP authorization in Active Directory and DHCP relay across subnets

## 7. Next Steps

- Set the lease durations to the lab's suggested values (8 hours, 1 day, 2 hours) and confirm them with `Get-DhcpServerv4Scope | Select-Object Name, LeaseDuration`
- Authorize and verify DHCP on a network with a real client, and watch a lease happen
- Practice a DHCP relay agent so a second subnet can reach this server
- Learn DHCP failover or split scopes for a second DHCP server
- Manage the same scopes with PowerShell
- Link Group Policy objects and troubleshoot them with `gpresult`
