
## Network Architecture

- **WAN Network**: Assigned public IP via Canvas
- **LAN Network**: 10.0.5.0/24
- **WAN Gateway**: 10.0.17.2
- **Domain**: DanielR.local

## System Configurations

### FW01 - pfSense Firewall

**Virtual Networking**
- VMX0/em0: WAN interface
- VMX1/em1: LAN interface

**Network Configuration**
```
WAN Interface: [Assigned IP from Canvas]
WAN Gateway: 10.0.17.2
LAN Interface: 10.0.5.2/24
```

**Initial Setup via Console**
1. Configure interfaces (no VLANs)
2. Assign VMX0/em0 as WAN, VMX1/em1 as LAN
3. Set static WAN IP from assignment
4. Set LAN to 10.0.5.2/24
5. Disable IPv6 on both interfaces
6. Disable DHCP server on LAN
7. Verify connectivity: `ping google.com` from shell (option 8)

**Web Interface Configuration**
Navigate to https://10.0.5.2 (credentials: admin/pfsense)

Setup wizard changes:
- Hostname: fw01
- Domain: danielr.local
- Primary DNS: 8.8.8.8
- Uncheck "Block RFC1918 Private Networks" (Step 4)

### WKS01 - Windows 11 Workstation

**Virtual Networking**
- Network Adapter 1: SYS265-LAN

**Initial Configuration**
1. First boot: Select "No" for "Connect Now to Save Time Later"
2. Create local admin user
3. Disable all privacy settings

**Network Settings**
```
IP Address: 10.0.5.100
Subnet Mask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.2
Hostname: wks01
```

**Verification**
- Ping 10.0.5.2 (gateway)
- Resolve and ping google.com

### AD01 - Domain Controller (Server Core)

**Virtual Networking**
- Network Adapter 1: SYS265-LAN

**Network Configuration via sconfig**
```
IP Address: 10.0.5.5
Subnet Mask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.2
Computer Name: ad01
Windows Update: Manual
```

**Active Directory Installation**

Enter PowerShell from sconfig and run:
```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName "danielr.local"
```

Follow prompts and allow automatic reboot.

**Verification**
Check domain admin status after reboot:
```powershell
whoami
```
Should show: DANIELR\Administrator (not local admin)

### MGMT01 - Management Server (GUI)

**Virtual Networking**
- Network Adapter 1: SYS265-LAN

**Configuration via sconfig**
```
IP Address: 10.0.5.10
Subnet Mask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.5 (AD01)
Computer Name: mgmt01
Windows Update: Manual
Domain: danielr.local
```

**Required Features**
Install via Server Manager:
- Active Directory Users and Computers
- DNS Management Tools
- Group Policy Management

**Server Management**
Add ad01 to managed servers list in Server Manager.

## Active Directory Configuration

### Domain Users

Create the following accounts via Active Directory Users and Computers:

```
Standard User: DanielR@danielr.local
Administrative User: DanielR-adm@danielr.local
```

Add DanielR-adm to Domain Admins group.

### DNS Configuration

**Reverse Lookup Zone**
1. Create reverse lookup zone for 10.0.5.0/24 network
2. Create A record for fw01 (10.0.5.2)
3. Create corresponding PTR record
4. Manually add PTR records for ad01 and mgmt01

### Domain Join WKS01

Prerequisites:
- Set DNS on WKS01 to 10.0.5.5 (AD01)

Join wks01 to danielr.local domain using standard domain user credentials.

## Deliverables

### 1. Query Active Directory Computers

On MGMT01 as domain admin:
```powershell
Get-ADComputer -Filter * | Select-Object Name, DNSHostName
```

### 2. Enumerate Domain Users

```powershell
Get-ADUser -Filter {Name -like "*daniel*"} | Select-Object Name, SamAccountName, Enabled
```

### 3. DNS Server and A Records

```powershell
Get-DnsServerResourceRecord -ZoneName "danielr.local" -RRType A
```

### 4. Network Route Verification

```powershell
Test-NetConnection -ComputerName 8.8.8.8 -TraceRoute | Select-Object -ExpandProperty TraceRoute
```

Expected path:
- Hop 1: 10.0.5.2 (fw01 LAN)
- Hop 2: 10.0.17.2 (WAN gateway)
- Hop 3: 192.168.4.x (CYBER.LOCAL gateway)

### 5. Enumerate PTR Records

```powershell
Get-DnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -RRType PTR -ComputerName ad01
```

Alternative via PowerShell remoting:
```powershell
Invoke-Command -ComputerName ad01 -ScriptBlock {
    Get-DnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -RRType PTR
}
```

Verify zone exists:
```powershell
Get-DnsServerZone -ComputerName ad01 | Select-Object ZoneName, ZoneType
```

## Reference Information

### SYS255 pfSense Configuration
Reference lab document for detailed pfSense setup if issues occur.

### Key Concepts
- Server Core management via PowerShell and sconfig
- Active Directory forest installation via CLI
- Remote server management from GUI system
- DNS forward and reverse lookup zones
- Domain integration and authentication

## Notes

- DHCP timeout during pfSense interface configuration is normal
- Do not rename servers after Active Directory installation
- Login to mgmt01 using domain admin account (DanielR-adm@danielr.local)
- Activation keys can be skipped during installation
- champuser is the deployer account; create separate local admin on wks01
