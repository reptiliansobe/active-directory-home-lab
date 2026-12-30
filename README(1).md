# Active Directory Home Lab

A small corporate style Windows domain built in Oracle VirtualBox.

## What this lab does

- Runs a Windows Server 2019 domain controller with Active Directory Domain Services and DNS
- Routes internet traffic for the internal network with RAS/NAT
- Hands out client addresses with DHCP
- Bulk creates about 1,000 users with PowerShell
- Joins a Windows 10 client to the domain and signs in with a domain account

## Network layout

```text
Internet
    |
[NIC 1: NAT]
DC (Windows Server 2019): AD DS, DNS, DHCP, RAS/NAT
[NIC 2: Internal, 172.16.0.1/24]
    |
CLIENT1 (Windows 10): address from DHCP
```

## Configuration

| Setting | Value |
|---|---|
| Domain | mydomain.com |
| Domain controller internal IP | 172.16.0.1 |
| Subnet mask | 255.255.255.0 |
| Preferred DNS on DC | 127.0.0.1 |
| DHCP scope | 172.16.0.100 to 172.16.0.200 |
| Default gateway for clients | 172.16.0.1 |
| Organizational units | `_ADMINS`, `_USERS` |
| Client name | CLIENT1 |

## Build steps

1. Created the DC virtual machine with two network adapters (NAT and Internal).
2. Installed Windows Server 2019 and assigned the internal static IP.
3. Installed AD DS and promoted the server to a domain controller in a new forest.
4. Created an admin OU and a dedicated domain admin account.
5. Configured RAS/NAT.
6. Installed DHCP and created the scope.
7. Ran the PowerShell script to create users in the `_USERS` OU.
8. Built CLIENT1 on the internal network, joined it to the domain, and signed in as a domain user.

## PowerShell script

The user creation script reads a list of names, creates the `_USERS` OU, and creates one account per name. The default password it sets is for an isolated lab only and should never be used on a real network.

## Screenshots

### CLIENT1 sign-in screen

CLIENT1 at the Windows login screen, set to sign in to the `MYDOMAIN` domain.

![CLIENT1 login screen showing Sign in to: MYDOMAIN](images/01-client1-login-screen.png)

### Bulk-created users in Active Directory

Active Directory Users and Computers on the DC, showing the `_USERS` OU filled with the generated accounts.

![Active Directory Users and Computers showing many users in the _USERS OU](images/02-ad-users-and-computers-users-ou.png)

### DHCP lease and client IP configuration

Left: the DHCP address lease on the DC for CLIENT1. Right: `ipconfig` on CLIENT1 showing 172.16.0.100, subnet mask 255.255.255.0, gateway 172.16.0.1 and DNS suffix mydomain.com.

![DHCP address lease on the DC next to ipconfig output on CLIENT1](images/03-dhcp-lease-and-client-ipconfig.png)

### PowerShell user creation

The PowerShell ISE running the user creation script, with Active Directory Users and Computers open alongside.

![PowerShell ISE running the create users script](images/04-powershell-ise-create-users.png)

## What I learned

Learned how to set up a mock small corporate Windows domain using VirtualBox. I learned real life usage of networking by setting up the IP addressing, DHCP, and NAT. Routing internet traffic for the internal network. Use case of PowerShell for automating the creation of 1000 users for the project. The usage of Windows Server 2019 as the domain controller and Active Directory Domain Services.
