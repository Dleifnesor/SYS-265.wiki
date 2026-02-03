# Zabbix Network Monitoring Solution - Implementation Guide
## SYS265 Network Management Project

**Domain:** DanielR.local  
**Network:** 10.0.5.0/24  
**Monitoring Server:** nmon01.DanielR.local (10.0.5.11)  
**Web Server:** web01.DanielR.local (10.0.5.25)  
**Zabbix Version:** 7.0 LTS  
**Documentation Version:** 1.1  
**Last Updated:** January 2026

---

## Table of Contents
1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Server Installation (nmon01)](#server-installation)
4. [Windows Agent Installation](#windows-agent-installation)
5. [Linux Agent Installation](#linux-agent-installation)
6. [pfSense/Firewall Monitoring](#pfsense-monitoring)
7. [Dashboard Configuration](#dashboard-configuration)
8. [Alert Configuration - Host Down](#alert-host-down)
9. [Alert Configuration - Disk Space](#alert-disk-space)
10. [Testing & Validation](#testing-validation)
11. [Troubleshooting](#troubleshooting)

---

## Overview

This guide implements Zabbix 7.0 LTS as a network monitoring solution for the DanielR.local environment. Zabbix will monitor:

- **fw01** - pfSense Firewall (10.0.5.2) - SNMP monitoring
- **ad01** - Windows Server 2022 Core (10.0.5.5) - Zabbix Agent
- **mgmt01** - Windows Server 2022 GUI (10.0.5.10) - Zabbix Agent
- **web01** - Rocky Linux (TBD IP) - Zabbix Agent
- **nmon01** - Rocky Linux (TBD IP) - Zabbix Server + Agent

### Architecture
```
                    Internet
                       |
                 [fw01 - pfSense]
                    10.0.5.2
                       |
        --------------------------------
        |              |               |
    [nmon01]       [ad01]         [mgmt01]
  Zabbix Server    Win Core       Win GUI
  10.0.5.11        10.0.5.5       10.0.5.10
        |
    [web01]
   Rocky Linux
   10.0.5.25
```

---

## Prerequisites

### Network Configuration
- All hosts must be able to communicate with nmon01
- Firewall rules allowing:
  - TCP 10050 (Zabbix Agent)
  - TCP 10051 (Zabbix Server)
  - TCP 80/443 (Web Interface)
  - UDP 161 (SNMP for pfSense)

### Required Access
- Root/Administrator access to all systems
- Static IP addresses configured
- DNS resolution working in DanielR.local

### Time Requirements
- Server installation: 45-60 minutes
- Agent installation per host: 15-20 minutes
- Configuration and testing: 2-3 hours

---

## Server Installation (nmon01)

### Step 1: Prepare Rocky Linux System

```bash
# Update system
sudo dnf update -y

# Set hostname
sudo hostnamectl set-hostname nmon01.DanielR.local

# Configure static IP (adjust interface name as needed)
# First, find your connection name
nmcli con show

# Then configure (replace 'System eth0' with your actual connection name)
sudo nmcli con mod "System eth0" ipv4.addresses 10.0.5.11/24
sudo nmcli con mod "System eth0" ipv4.gateway 10.0.5.2
sudo nmcli con mod "System eth0" ipv4.dns "10.0.5.5"
sudo nmcli con mod "System eth0" ipv4.method manual
sudo nmcli con up "System eth0"

# Verify IP is set correctly
ip addr show

# Disable SELinux (or configure policies)
sudo setenforce 0
sudo sed -i 's/SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config

# Configure firewall
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=10050/tcp
sudo firewall-cmd --permanent --add-port=10051/tcp
sudo firewall-cmd --reload
```

### Step 2: Install Database (MariaDB)

```bash
# Install MariaDB
sudo dnf install -y mariadb-server mariadb

# Start and enable MariaDB
sudo systemctl start mariadb
sudo systemctl enable mariadb

# Secure MariaDB installation
sudo mysql_secure_installation
# - Set root password: <choose strong password>
# - Remove anonymous users: Y
# - Disallow root login remotely: Y
# - Remove test database: Y
# - Reload privilege tables: Y

# Create Zabbix database
sudo mysql -u root -p
```

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'StrongZabbixPassword123!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
FLUSH PRIVILEGES;
EXIT;
```

### Step 3: Install Zabbix Server

```bash
# Add Zabbix repository
sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rocky/9/x86_64/zabbix-release-7.0-2.el9.noarch.rpm

# Clean DNF cache
sudo dnf clean all

# Install Zabbix server, frontend, agent
sudo dnf install -y zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-sql-scripts zabbix-selinux-policy zabbix-agent2

# Import initial schema and data
sudo zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
# Enter the password: StrongZabbixPassword123!

# Disable log_bin_trust_function_creators after import
sudo mysql -u root -p -e "SET GLOBAL log_bin_trust_function_creators = 0;"
```

### Step 4: Configure Zabbix Server

```bash
# Edit Zabbix server configuration
sudo nano /etc/zabbix/zabbix_server.conf
```

Update the following lines:
```
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=StrongZabbixPassword123!
```

```bash
# Configure PHP for Zabbix frontend
sudo nano /etc/php-fpm.d/zabbix.conf
```

Uncomment and set timezone:
```
php_value[date.timezone] = America/New_York
```

### Step 5: Start Zabbix Services

```bash
# Start and enable services
sudo systemctl restart zabbix-server zabbix-agent2 httpd php-fpm
sudo systemctl enable zabbix-server zabbix-agent2 httpd php-fpm

# Check service status
sudo systemctl status zabbix-server
sudo systemctl status zabbix-agent2
```

### Step 6: Web Interface Setup

1. Open web browser and navigate to: `http://10.0.5.11/zabbix` or `http://nmon01.DanielR.local/zabbix`
2. Follow the installation wizard:
   - **Welcome screen**: Click "Next step"
   - **Pre-requisites**: Verify all OK, click "Next step"
   - **Database connection**:
     - Database type: MySQL
     - Database host: localhost
     - Database port: 0 (default)
     - Database name: zabbix
     - User: zabbix
     - Password: StrongZabbixPassword123!
     - Click "Next step"
   - **Zabbix server details**:
     - Host: localhost
     - Port: 10051
     - Name: DanielR Monitoring
     - Click "Next step"
   - **Pre-installation summary**: Review and click "Next step"
   - **Installation**: Click "Finish"

3. **Login**:
   - Default username: `Admin`
   - Default password: `zabbix`
   - **IMMEDIATELY CHANGE THE PASSWORD!**

4. **Change Admin Password**:
   - Click on "Admin" in top right
   - Go to "Users" → "Admin"
   - Click "Change password"
   - Set new secure password

---

## Windows Agent Installation (ad01 & mgmt01)

### For Windows Server Core (ad01)

**Step 1: Download Zabbix Agent**

On a machine with GUI (like mgmt01), download:
- URL: https://www.zabbix.com/download_agents
- Version: 7.0 LTS
- OS: Windows (MSI, 64-bit)
- Download: `zabbix_agent2-7.0.0-windows-amd64-openssl.msi`

**Step 2: Transfer to ad01**

```powershell
# From mgmt01 or another machine, copy to ad01
Copy-Item -Path "C:\Downloads\zabbix_agent2-7.0.0-windows-amd64-openssl.msi" -Destination "\\ad01\c$\temp\" -Force
```

**Step 3: Install on ad01 (via PowerShell)**

```powershell
# Connect to ad01
Enter-PSSession -ComputerName ad01

# Install Zabbix Agent silently
msiexec /i C:\temp\zabbix_agent2-7.0.0-windows-amd64-openssl.msi /qn SERVER=10.0.5.11 SERVERACTIVE=10.0.5.11 HOSTNAME=ad01.DanielR.local

# Verify installation
Get-Service "Zabbix Agent 2"

# Configure firewall
New-NetFirewallRule -DisplayName "Zabbix Agent" -Direction Inbound -LocalPort 10050 -Protocol TCP -Action Allow

# Start service
Start-Service "Zabbix Agent 2"
Set-Service "Zabbix Agent 2" -StartupType Automatic

# Exit session
Exit-PSSession
```

**Step 4: Verify Configuration**

```powershell
# Check configuration file
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.conf" | Select-String -Pattern "Server=|ServerActive=|Hostname="
```

Expected output:
```
Server=10.0.5.11
ServerActive=10.0.5.11
Hostname=ad01.DanielR.local
```

### For Windows Server GUI (mgmt01)

**Step 1: Download and Install**

1. Download agent from https://www.zabbix.com/download_agents
2. Run MSI installer
3. During installation, enter:
   - **Server**: `10.0.5.11`
   - **ServerActive**: `10.0.5.11`
   - **Hostname**: `mgmt01.DanielR.local`
4. Complete installation

**Step 2: Configure Firewall**

```powershell
# Open PowerShell as Administrator
New-NetFirewallRule -DisplayName "Zabbix Agent" -Direction Inbound -LocalPort 10050 -Protocol TCP -Action Allow
```

**Step 3: Verify Service**

```powershell
Get-Service "Zabbix Agent 2"
Start-Service "Zabbix Agent 2"
Set-Service "Zabbix Agent 2" -StartupType Automatic
```

**Step 4: Test Connectivity from nmon01**

```bash
# From nmon01, test agent connectivity
zabbix_get -s 10.0.5.5 -k agent.version    # ad01
zabbix_get -s 10.0.5.10 -k agent.version   # mgmt01
```

---

## Linux Agent Installation (web01)

### Step 1: Prepare System

```bash
# Set static IP and hostname
sudo hostnamectl set-hostname web01.DanielR.local

# Configure static IP (find your connection name first)
nmcli con show

# Configure IP (replace 'System eth0' with your actual connection name)
sudo nmcli con mod "System eth0" ipv4.addresses 10.0.5.25/24
sudo nmcli con mod "System eth0" ipv4.gateway 10.0.5.2
sudo nmcli con mod "System eth0" ipv4.dns "10.0.5.5"
sudo nmcli con mod "System eth0" ipv4.method manual
sudo nmcli con up "System eth0"

# Verify
ip addr show

# Update system
sudo dnf update -y
```

### Step 2: Install Zabbix Agent

```bash
# Add Zabbix repository
sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rocky/9/x86_64/zabbix-release-7.0-2.el9.noarch.rpm

# Install agent
sudo dnf install -y zabbix-agent2

# Configure firewall
sudo firewall-cmd --permanent --add-port=10050/tcp
sudo firewall-cmd --reload
```

### Step 3: Configure Agent

```bash
# Edit configuration
sudo nano /etc/zabbix/zabbix_agent2.conf
```

Update the following lines:
```
Server=10.0.5.11
ServerActive=10.0.5.11
Hostname=web01.DanielR.local
```

### Step 4: Start Service

```bash
# Start and enable agent
sudo systemctl start zabbix-agent2
sudo systemctl enable zabbix-agent2

# Verify status
sudo systemctl status zabbix-agent2
```

### Step 5: Test from nmon01

```bash
# Test connectivity
zabbix_get -s 10.0.5.25 -k agent.version
```

---

## pfSense Monitoring (fw01)

Zabbix can monitor pfSense using SNMP (agentless).

### Step 1: Enable SNMP on pfSense

1. Login to pfSense web interface (https://10.0.5.2)
2. Navigate to **Services** → **SNMP**
3. Enable SNMP:
   - **Enable**: ✓ Check
   - **Polling Port**: 161
   - **System Location**: DanielR.local Datacenter
   - **System Contact**: admin@DanielR.local
   - **Community String**: public (or use secure string like "DanielR_SNMP_2026")
   - **Enable SNMP Trap**: (optional)
4. Click **Save**

### Step 2: Configure Firewall Rule

1. Navigate to **Firewall** → **Rules** → **LAN**
2. Add rule:
   - **Action**: Pass
   - **Interface**: LAN
   - **Protocol**: UDP
   - **Source**: 10.0.5.11 (nmon01)
   - **Destination**: LAN address (10.0.5.2)
   - **Destination Port**: 161
   - **Description**: Zabbix SNMP Monitoring
3. **Save** and **Apply Changes**

### Step 3: Test SNMP from nmon01

```bash
# Install SNMP utilities
sudo dnf install -y net-snmp-utils

# Test SNMP connectivity
snmpwalk -v2c -c public 10.0.5.2 system

# Expected output should show system information
```

---

## Dashboard Configuration

### Step 1: Add Hosts to Zabbix

**Add ad01 (Windows Server Core)**

1. Login to Zabbix web interface
2. Navigate to **Data collection** → **Hosts**
3. Click **Create host**
4. Configure:
   - **Host name**: ad01.DanielR.local
   - **Templates**: 
     - Click "Select" next to Templates
     - Search for "Windows by Zabbix agent"
     - Select and add
   - **Groups**: 
     - Windows servers (create if not exists)
   - **Interfaces**:
     - Type: Agent
     - IP address: 10.0.5.5
     - Port: 10050
5. Click **Add**

**Add mgmt01 (Windows Server GUI)**

1. Click **Create host**
2. Configure:
   - **Host name**: mgmt01.DanielR.local
   - **Templates**: Windows by Zabbix agent
   - **Groups**: Windows servers
   - **Interfaces**:
     - Type: Agent
     - IP address: 10.0.5.10
     - Port: 10050
3. Click **Add**

**Add web01 (Rocky Linux)**

1. Click **Create host**
2. Configure:
   - **Host name**: web01.DanielR.local
   - **Templates**: Linux by Zabbix agent
   - **Groups**: Linux servers (create if not exists)
   - **Interfaces**:
     - Type: Agent
     - IP address: 10.0.5.25
     - Port: 10050
3. Click **Add**

**Add fw01 (pfSense)**

1. Click **Create host**
2. Configure:
   - **Host name**: fw01.DanielR.local
   - **Templates**: 
     - Generic SNMP
     - Network Generic Device SNMP
   - **Groups**: Network devices (create if not exists)
   - **Interfaces**:
     - Type: SNMP
     - IP address: 10.0.5.2
     - Port: 161
     - SNMP version: SNMPv2
     - SNMP community: {$SNMP_COMMUNITY} (or direct: public)
3. Click **Add**

### Step 2: Verify Host Status

1. Navigate to **Monitoring** → **Hosts**
2. Wait 2-3 minutes for data collection
3. Verify "Availability" column shows green "ZBX" icon for all hosts
4. If red, check:
   - Agent service running
   - Firewall rules
   - Configuration files
   - Zabbix server logs: `sudo tail -f /var/log/zabbix/zabbix_server.log`

### Step 3: Create Custom Dashboard

1. Navigate to **Monitoring** → **Dashboards**
2. Click **Create dashboard**
3. Name: "DanielR Network Overview"
4. Click **Add widget**

**Widget 1: Host Status**
- Type: System information
- Click **Add**

**Widget 2: Problem Summary**
- Type: Problems
- Show: Problems
- Host groups: All
- Click **Add**

**Widget 3: Server Availability**
- Type: Host availability
- Host groups: Select your groups
- Click **Add**

**Widget 4: Disk Space Graph**
- Type: Graph (classic)
- Select items from different hosts showing disk usage
- Click **Add**

**Widget 5: Network Traffic (fw01)**
- Type: Graph (classic)
- Host: fw01.DanielR.local
- Select network interface traffic items
- Click **Add**

5. Arrange widgets by dragging
6. Click **Save changes**

---

## Alert Configuration - Host Down

This alert will trigger when **TWO OR MORE** hosts become unavailable.

### Step 1: Create Action for Host Down Alerts

1. Navigate to **Alerts** → **Actions** → **Trigger actions**
2. Click **Create action**

**Action Tab:**
- **Name**: "Alert: Multiple Hosts Down"

**Operations Tab:**
Click **Add** under Operations:
- **Send to user groups**: Zabbix administrators
- **Send only to**: Email (or all media types)
- Click **Add**

**Conditions Tab:**
Click **Add** under Conditions:

Condition 1:
- Type: Problem is suppressed
- Operator: equals
- Value: No

Condition 2:
- Type: Trigger severity
- Operator: is greater than or equals
- Value: High

**Custom Conditions (for counting hosts):**

Actually, Zabbix handles multi-host failures differently. We'll create TWO separate approaches:

### Approach 1: Individual Host Triggers

For each critical host, ensure the default triggers are enabled:
- "Host is unavailable by Zabbix agent"

These will fire individually. For demonstration, you can manually show two hosts going down.

### Approach 2: Create a Calculated Item (Advanced)

1. Navigate to **Data collection** → **Hosts**
2. Select **nmon01.DanielR.local** (monitoring server itself)
3. Go to **Items** → **Create item**

Configure:
- **Name**: Hosts Unavailable Count
- **Type**: Calculated
- **Key**: custom.hosts.unavailable
- **Formula**: 
```
last(/ad01.DanielR.local/agent.ping)+last(/mgmt01.DanielR.local/agent.ping)+last(/web01.DanielR.local/agent.ping)+last(/fw01.DanielR.local/icmpping)
```

This counts how many hosts are responding (1 = up, 0 = down). The lower the number, the more hosts are down.

4. **Create Trigger**:
   - Click **Triggers** → **Create trigger**
   - **Name**: Two or More Hosts Are Down
   - **Severity**: High
   - **Expression**: 
```
last(/nmon01.DanielR.local/custom.hosts.unavailable)<=2
```

This will trigger when 2 or fewer hosts respond (meaning 2+ are down).

### Step 2: Configure Email Notifications (Optional but Recommended)

1. Navigate to **Alerts** → **Media types**
2. Find "Email" → Click
3. Configure SMTP settings:
   - **SMTP server**: (your mail server)
   - **SMTP server port**: 25 or 587
   - **SMTP helo**: DanielR.local
   - **SMTP email**: zabbix@DanielR.local
4. Click **Update**

5. Navigate to **Users** → **Admin**
6. Go to **Media** tab
7. Click **Add**:
   - Type: Email
   - Send to: your-email@example.com
   - When active: 1-7,00:00-24:00
   - Use if severity: All checked
8. Click **Add** → **Update**

### Step 3: Test Host Down Alert

**Test on Linux (web01):**
```bash
# SSH to web01
ssh web01

# Stop Zabbix agent
sudo systemctl stop zabbix-agent2
```

**Test on Windows (mgmt01):**
```powershell
# From mgmt01 PowerShell as Administrator
Stop-Service "Zabbix Agent 2"
```

Wait 2-3 minutes, then check:
1. **Monitoring** → **Problems**
2. You should see triggers for both hosts being down

**Restore services:**
```bash
# On web01
sudo systemctl start zabbix-agent2
```

```powershell
# On mgmt01
Start-Service "Zabbix Agent 2"
```

---

## Alert Configuration - Disk Space

This alert will trigger when a monitored disk reaches a specified threshold.

### Step 1: Verify Disk Monitoring is Enabled

1. Navigate to **Data collection** → **Hosts**
2. Select a host (e.g., **mgmt01.DanielR.local**)
3. Click **Items**
4. Search for "disk" or "filesystem"
5. Verify items like:
   - "Disk space usage"
   - "Free disk space"
   - "Disk space utilization %"

These should be enabled by default with Windows/Linux templates.

### Step 2: Create Custom Disk Space Trigger

**For Windows (mgmt01):**

1. Navigate to **Data collection** → **Hosts** → **mgmt01.DanielR.local**
2. Click **Triggers** → **Create trigger**

Configure:
- **Name**: Critical Disk Space on C: Drive (mgmt01)
- **Severity**: High
- **Expression**: Click "Add"
  - Item: Search "C: Space" or filesystem item
  - Function: `last()`
  - Threshold: `< 10G` (less than 10GB free)
  
Alternative expression for percentage:
```
last(/mgmt01.DanielR.local/vfs.fs.size[C:,pfree])<20
```
This triggers when less than 20% free space.

3. **Description**: 
```
Disk space on mgmt01 C: drive has dropped below threshold.
Current space: {ITEM.VALUE}
```

4. Click **Add**

**For Linux (web01):**

1. Navigate to **Data collection** → **Hosts** → **web01.DanielR.local**
2. Click **Triggers** → **Create trigger**

Configure:
- **Name**: Critical Disk Space on / (root) (web01)
- **Severity**: High
- **Expression**:
```
last(/web01.DanielR.local/vfs.fs.size[/,pfree])<20
```

3. Click **Add**

### Step 3: Test Disk Space Alert

**Test on Linux (web01):**

```bash
# SSH to web01
ssh web01

# Check current disk usage
df -h /

# Create a large file to fill disk (adjust size based on available space)
# This creates a 5GB file
sudo dd if=/dev/zero of=/tmp/testfile bs=1M count=5000

# Monitor Zabbix for alert
# Wait 2-3 minutes for next data collection cycle
```

**View in Zabbix:**
1. Navigate to **Monitoring** → **Problems**
2. You should see the disk space trigger

**Clean up:**
```bash
# Remove test file
sudo rm /tmp/testfile
```

**Test on Windows (mgmt01):**

```powershell
# Open PowerShell as Administrator
# Check current space
Get-PSDrive C

# Create large file (adjust size as needed - this creates 5GB)
$file = New-Object byte[] 5GB
[System.IO.File]::WriteAllBytes("C:\largefile.tmp", $file)

# Wait for Zabbix alert (2-3 minutes)
```

**Clean up:**
```powershell
Remove-Item C:\largefile.tmp -Force
```

### Step 4: Configure Action for Disk Alerts

1. Navigate to **Alerts** → **Actions** → **Trigger actions**
2. Click **Create action**

**Action Tab:**
- **Name**: "Alert: Critical Disk Space"

**Conditions Tab:**
Click **Add**:
- Type: Trigger name
- Operator: contains
- Value: "Disk" or "disk space"

**Operations Tab:**
- Send notification to administrators
- Recovery operations: Send recovery message

---

## Testing & Validation

### Checklist Before Demo

**1. All Hosts Green:**
- [ ] nmon01.DanielR.local - ZBX green
- [ ] ad01.DanielR.local - ZBX green
- [ ] mgmt01.DanielR.local - ZBX green
- [ ] web01.DanielR.local - ZBX green
- [ ] fw01.DanielR.local - SNMP green

**2. Dashboard Shows:**
- [ ] All hosts visible
- [ ] Problem widget showing no issues
- [ ] Graphs displaying data
- [ ] Recent data being collected (check "Latest data")

**3. Host Down Test:**
- [ ] Stop agents on 2 hosts
- [ ] Verify triggers fire in Problems view
- [ ] Take screenshots
- [ ] Restart agents
- [ ] Verify recovery

**4. Disk Space Test:**
- [ ] Create large file on test system
- [ ] Verify trigger fires
- [ ] Take screenshot
- [ ] Remove file
- [ ] Verify recovery

**5. Video Demo Requirements:**
- [ ] Show dashboard with all hosts monitoring
- [ ] Navigate to Latest Data showing collection
- [ ] Execute and show host down test (both Linux and Windows)
- [ ] Execute and show disk space test
- [ ] Discuss pros/cons
- [ ] Show recovery of systems

### Demo Script

**Introduction (1-2 minutes):**
- Introduce team members
- Overview of chosen solution (Zabbix)
- Show network topology

**Dashboard Tour (2-3 minutes):**
- Login to Zabbix web interface
- Show custom dashboard
- Navigate through host list
- Show data is being collected for all hosts
- Show Latest Data with recent metrics

**Host Down Demonstration (3-4 minutes):**

*Linux Test:*
```bash
# Show web01 is up in Zabbix
ssh web01
sudo systemctl stop zabbix-agent2
# Return to Zabbix, wait, show Problems view
# Show trigger firing
sudo systemctl start zabbix-agent2
```

*Windows Test:*
```powershell
# Show mgmt01 is up
Stop-Service "Zabbix Agent 2"
# Show in Zabbix Problems
Start-Service "Zabbix Agent 2"
```

**Disk Space Demonstration (2-3 minutes):**

Choose Linux or Windows, execute test as documented above:
- Show current disk usage
- Create large file
- Show trigger in Zabbix
- Show alert details
- Clean up and show recovery

**Pros and Cons Discussion (2-3 minutes):**

**Pros:**
- Enterprise-grade, fully open source
- Excellent Windows and Linux support
- Built-in templates reduce configuration time
- Strong web interface with customization
- Robust alerting and trending
- Large community and good documentation
- Auto-discovery capabilities
- Supports multiple monitoring methods (agent, SNMP, IPMI, etc.)

**Cons:**
- Initial installation complexity
- Steeper learning curve for advanced features
- Can be resource-intensive with many hosts
- Database management required
- Complex expression syntax for custom triggers
- Web UI can feel overwhelming initially

**Recommendation:**
*"We recommend Zabbix for this environment because it provides enterprise-grade monitoring capabilities with excellent cross-platform support. While the initial setup requires effort, the built-in templates and extensive documentation make it manageable. For the DanielR.local network with mixed Windows/Linux hosts and pfSense firewall, Zabbix provides comprehensive monitoring with minimal ongoing maintenance. The investment in learning Zabbix is worthwhile for any IT professional, as it's widely used in enterprise environments."*

**Conclusion (1 minute):**
- Recap what was demonstrated
- Thank viewers
- Questions?

---

## Troubleshooting

### Zabbix Server Won't Start

```bash
# Check logs
sudo tail -f /var/log/zabbix/zabbix_server.log

# Common issues:
# 1. Database connection
sudo mysql -u zabbix -p zabbix  # Test DB access

# 2. Port already in use
sudo netstat -tulpn | grep 10051

# 3. SELinux blocking
sudo tail -f /var/log/audit/audit.log
```

### Agent Not Connecting

**Windows:**
```powershell
# Check service
Get-Service "Zabbix Agent 2"

# Check logs
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.log" -Tail 50

# Test from agent machine to server
Test-NetConnection -ComputerName 10.0.5.11 -Port 10051

# Verify firewall
Get-NetFirewallRule -DisplayName "Zabbix*"
```

**Linux:**
```bash
# Check service and logs
sudo systemctl status zabbix-agent2
sudo journalctl -u zabbix-agent2 -f

# Test connectivity to server
telnet 10.0.5.11 10051

# Check firewall
sudo firewall-cmd --list-all

# Verify configuration
sudo cat /etc/zabbix/zabbix_agent2.conf | grep -E "^Server|^ServerActive|^Hostname"
```

### Host Shows Red X Instead of Green ZBX

1. **Verify agent is running** on target host
2. **Check firewall** allows TCP 10050 inbound
3. **Test from Zabbix server:**
```bash
zabbix_get -s <HOST_IP> -k agent.version
```
4. **Check host configuration** in Zabbix web interface:
   - Correct IP address
   - Correct port (10050)
   - Agent interface type selected

### SNMP Not Working for pfSense

1. **Verify SNMP enabled** in pfSense
2. **Test from nmon01:**
```bash
snmpwalk -v2c -c public 10.0.5.2 system
```
3. **Check pfSense firewall rule** allows UDP 161 from nmon01
4. **Verify template** assigned (Generic SNMP)

### No Data Being Collected

1. **Check item status:**
   - Navigate to host → Items
   - Look for red items (disabled or errors)
   - Check "Info" column for errors

2. **Verify template items are enabled**

3. **Check collection interval:**
   - Default is usually 1m (1 minute)
   - Wait full interval before troubleshooting

4. **Review server logs:**
```bash
sudo tail -f /var/log/zabbix/zabbix_server.log | grep ERROR
```

### Triggers Not Firing

1. **Verify trigger is enabled:**
   - Host → Triggers → Check status

2. **Test expression manually:**
   - Configuration → Hosts → Host → Triggers
   - Click on trigger → "Test" button

3. **Check threshold values:**
   - Ensure realistic thresholds
   - Review Latest Data to see actual values

4. **Verify action is configured:**
   - Alerts → Actions → Trigger actions
   - Check conditions match your trigger

### Dashboard Widgets Empty

1. **Check time range** on widgets
2. **Verify hosts are selected** in widget configuration
3. **Ensure data collection is working** (check Latest data)
4. **Wait for sufficient data collection** (at least 5-10 minutes)

---

## Additional Resources

- **Official Zabbix Documentation**: https://www.zabbix.com/documentation/7.0/
- **Zabbix Community Forum**: https://www.zabbix.com/forum/
- **Templates**: https://www.zabbix.com/integrations/
- **Rocky Linux Documentation**: https://docs.rockylinux.org/
- **pfSense SNMP Guide**: https://docs.netgate.com/pfsense/en/latest/services/snmp.html

---

## Appendix A: Quick Reference Commands

### Zabbix Server Management
```bash
# Start/Stop/Restart
sudo systemctl start zabbix-server
sudo systemctl stop zabbix-server
sudo systemctl restart zabbix-server

# Check status
sudo systemctl status zabbix-server

# View logs
sudo tail -f /var/log/zabbix/zabbix_server.log

# Check database
sudo mysql -u zabbix -p zabbix
```

### Agent Management (Linux)
```bash
# Start/Stop/Restart
sudo systemctl start zabbix-agent2
sudo systemctl stop zabbix-agent2
sudo systemctl restart zabbix-agent2

# Check status
sudo systemctl status zabbix-agent2

# View logs
sudo journalctl -u zabbix-agent2 -f

# Test agent
zabbix_get -s localhost -k agent.ping
```

### Agent Management (Windows PowerShell)
```powershell
# Start/Stop/Restart
Start-Service "Zabbix Agent 2"
Stop-Service "Zabbix Agent 2"
Restart-Service "Zabbix Agent 2"

# Check status
Get-Service "Zabbix Agent 2"

# View logs
Get-Content "C:\Program Files\Zabbix Agent 2\zabbix_agent2.log" -Tail 50 -Wait

# Test agent
Test-NetConnection -ComputerName nmon01.DanielR.local -Port 10050
```

### Useful Zabbix CLI Tools
```bash
# Get item value
zabbix_get -s <HOST_IP> -k <ITEM_KEY>

# Examples:
zabbix_get -s 10.0.5.5 -k agent.version
zabbix_get -s 10.0.5.5 -k system.cpu.load
zabbix_get -s 10.0.5.5 -k vfs.fs.size[C:,free]

# SNMP test
snmpwalk -v2c -c public <SNMP_HOST> system
```

---

## Appendix B: Network Diagram

```
                         Internet
                            |
                      [fw01 - pfSense]
                      10.0.5.2
                      SNMP: UDP 161
                            |
        +-------------------+-------------------+
        |                   |                   |
   [ad01]              [mgmt01]            [nmon01]
   Win Core            Win GUI             Rocky Linux
   10.0.5.5            10.0.5.10           10.0.5.11
   Agent: 10050        Agent: 10050        Server: 10051
                                           Agent: 10050
                                           Web: 80/443
                                                |
                                            [web01]
                                           Rocky Linux
                                           10.0.5.25
                                           Agent: 10050
```

**Monitoring Relationships:**
- nmon01 (10.0.5.11) → ad01 (Zabbix Agent, Port 10050)
- nmon01 (10.0.5.11) → mgmt01 (Zabbix Agent, Port 10050)
- nmon01 (10.0.5.11) → web01 (Zabbix Agent, Port 10050)
- nmon01 (10.0.5.11) → fw01 (SNMP, Port 161)
- nmon01 (10.0.5.11) → nmon01 (Self-monitoring via local agent)

---

## Document Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-27 | Initial documentation | SYS265 Team |
| 1.1 | 2026-01-27 | Updated with specific IPs (nmon01: 10.0.5.11, web01: 10.0.5.25) | SYS265 Team |

---
