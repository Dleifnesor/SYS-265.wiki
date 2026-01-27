# Lab: Network Management

In this lab, we are going to configure SNMP services on fw01, web01 and ad01. We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.

## Prerequisites

- Set up web01: 10.0.5.200/24; web01-Name; usual setup
- AD is happy, & DNS Names are resolving

## Configure fw01's SNMP Service

Figure out how to enable SNMP services on pfSense. Fill out the SNMP Daemon settings, and pay attention to the community string. Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact.

Figure out how to restart the SNMP service.

## Configure nmon01

You should have a newly provisioned Linux server called nmon01.

**Configuration:**
- IP: 10.0.5.11/24
- DNS: DNS's IP
- Add domain to the search suffix in network
- Hostname: nmon01.DanielR.local
- FQDN: nmon01.DanielR.local
- DNS records
- sudo named user
- disable root SSH
- manage with your sudo account via PuTTY or Powershell/SSH from mgmt01 (FYI: last reminder)

### Disable Root SSH Login

1. Edit the SSH configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```

2. Find and modify the following line (or add it if it doesn't exist):

```bash
PermitRootLogin no
```

3. Restart the SSH service:

```bash
sudo systemctl restart sshd
```

### Domain Join nmon01 to DanielR.local

1. Install required packages:

```bash
sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common-tools -y
```

2. Discover the domain:

```bash
sudo realm discover DanielR.local
```

3. Join the domain (you'll be prompted for AD administrator credentials):

```bash
sudo realm join -U Administrator DanielR.local
```

4. Verify the domain join:

```bash
sudo realm list
```

5. Configure SSSD to allow domain users:

```bash
sudo nano /etc/sssd/sssd.conf
```

Add or modify to include:

```ini
use_fully_qualified_names = False
fallback_homedir = /home/%u
```

6. Restart SSSD:

```bash
sudo systemctl restart sssd
```

7. Test domain authentication:

```bash
id administrator
```

8. Grant sudo privileges to domain admins (optional):

```bash
sudo visudo
```

Add:

```bash
%domain\ admins ALL=(ALL) ALL
```

## Install and Test SNMP Client on nmon01

**Heads Up:** As discussed earlier, there's Doc Drift throughout, so please focus & proceed accordingly.

### Deliverable 1

Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname). The output should look similar to this:

```bash
snmpwalk -v 2c -c SYS265 fw01.DanielR.local system
```

## Install SNMPD (a SNMP Server) on web01

By now you should be remotely managing your Linux systems from MGMT01 via PuTTY or Powershell/SSH and a named sudo account.

**Steps:**

1. Install snmpd package
2. The default snmp configuration does not suit our purpose. Make a backup copy of `/etc/snmp/snmpd.conf` and create a new/blank version.

```bash
sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup
sudo truncate -s 0 /etc/snmp/snmpd.conf
```

3. Edit your new `snmpd.conf` to reflect the following contents (these should be the only four lines in the file):

```bash
rocommunity SYS265 10.0.5.11
syslocation "SYS265 Lab"
syscontact DanielR
sysservices 72
```

4. Enable and start the snmpd service
5. Check the status of the snmpd service and debug any errors
6. Allow port 161/udp or the snmp service through the firewall permanently

```bash
sudo firewall-cmd --permanent --add-service=snmp
sudo firewall-cmd --reload
```

### From nmon01, query web01

### Deliverable 2

Provide the output from the following command run on nmon01:

```bash
snmpwalk -v 2c -c SYS265 web01.DanielR.local system
```

## Install SNMP Service on AD01

Figure out how to install the SNMP Service Feature on AD01 using Server Manager on MGMT.

## Install SNMP Tools on MGMT01

Figure out how to install the SNMP-Tools Remote Administration Feature on MGMT01.

## Enable Remote Management on AD01

Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.

You will need to fix this by invoking a remote PowerShell session with AD01 from mgmt01:

```powershell
Enter-PSSession -ComputerName ad01.DanielR.local
```

Change the firewall rules by enabling the "Remote Event Log Management" Firewall group:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
```

Try your Remote Computer Management session again and the error should go away.

## SNMP Service Security Properties on AD01

Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01.

**Configuration:**
- Community String: SYS265
- Allowed hosts: 10.0.5.11 (nmon01)

## Restart the SNMP Service on ad01

```powershell
Restart-Service SNMP
```

## Query AD01 from nmon01

From nmon01, find out how much snmp information is available. In this case, thousands of lines may be returned from the SNMP query to ad01.

```bash
snmpwalk -v 2c -c SYS265 ad01.DanielR.local | wc -l
```

### Deliverable 3

Provide the output of the SNMP system values on ad01 with the following command:

```bash
snmpwalk -v 2c -c SYS265 ad01.DanielR.local system
```

## Capturing snmp packets nmon01->web01

On web01, run tcpdump listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in ASCII format:

```bash
sudo tcpdump -i <interface> -A -c 10 port 161
```

On nmon01, run your previous system query against web01:

```bash
snmpwalk -v 2c -c SYS265 web01.DanielR.local system
```

### Deliverable 4

Provide a screenshot from the tcpdump session on web01 that shows the clear text community string. Remember, anyone in a position to grab packets between nmon01 and the target can see this string.

## Deliverable 5: Tech Journal Entry

This week's journal should include notes re: SNMP (in far more detail than the example). Make sure you include at least 3 topics/articles from the lecture or lab that you were unfamiliar with and your research results. Be sure to add your instructor's GitHub account as a collaborator if your wiki is not public.

## Deliverable 6: Submission Guidelines

Your deliverable meets the submission guidelines.
