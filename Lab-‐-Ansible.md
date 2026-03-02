
## Environment Overview

| Host | IP | Role | OS |
|---|---|---|---|
| controller | 10.0.5.90 | Controller | Ubuntu |
| ansible1 | 10.0.5.91 | Managed Node (Rocky) | Ubuntu |
| ansible2 | 10.0.5.92 | Managed Node (Rocky) | Rocky Linux |
| mgmt01 | 10.0.5.10 | Windows Management | Windows Server |
| wks01 | 10.0.5.x | Windows Workstation | Windows |
| ad01| 10.0.5.5 | Domain Controller / DNS | Windows Server |
| fw01 | 10.0.5.2 | Firewall | pfSense |

**Domain:** `DanielR.local`

---

## Pre-Lab DNS Setup (ad01)

Before anything else, add DNS A records for the new hosts on ad01.

1. RDP or console into `ad01`
2. Open **DNS Manager** (`dnsmgmt.msc`)
3. Navigate to: `Forward Lookup Zones` > `DanielR.local`
4. Add A records for each new host:

| Name | IP |
|---|---|
| controller-danielr | 10.0.5.90 |
| ansible1-danielr | 10.0.5.91 |
| ansible2-danielr | 10.0.5.92 |

Right-click the zone > **New Host (A or AAAA)** for each. Check "Create associated PTR record" if your reverse lookup zone is configured.

Verify from any domain-joined host:

```powershell
nslookup controller ad01
nslookup ansible01 ad01
nslookup ansible02 ad01
```

---

Set static IPs via netplan (Ubuntu) or nmtui (Rocky). Example for Ubuntu (`/etc/netplan/00-installer-config.yaml`):

```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 10.0.5.90/24
      gateway4: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - DanielR.local
```

```bash
sudo netplan apply
```

For Rocky 

```bash
sudo nmcli con mod ens18 ipv4.addresses 10.0.5.92/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.1
sudo nmcli con mod ens18 ipv4.dns 10.0.5.5
sudo nmcli con mod ens18 ipv4.method manual
sudo nmcli con up ens18
```

Set hostnames:

```bash
sudo hostnamectl set-hostname controller01   # on controller
sudo hostnamectl set-hostname ansible01    # on ansible1
sudo hostnamectl set-hostname ansible02    # on ansible2
```

Join to domain or at minimum confirm DNS resolution against `ad01-danielr` works:

```bash
nslookup controller ad01
```

---

## Create Linux Accounts

### On controller01

```bash
# Create your named sudo user
sudo adduser daniel
sudo usermod -aG sudo daniel
```

### On ansible01 and ansible02

SSH in as your initial admin account and run:

```bash
sudo adduser daniel
sudo usermod -aG sudo daniel
```

Use the same password for `daniel` across all three hosts.

```bash
sudo apt update && sudo apt upgrade -y     # Ubuntu host
sudo dnf update -y                          # Rocky hosts

# Set timezone
sudo timedatectl set-timezone America/New_York

# Confirm hostname resolution
hostname -f
```


From `mgmt01-danielr`, SSH to controller:

```bash
ssh daniel@controller-danielr
```

Once on controller, run:

```bash
nslookup controller-danielr ad01-danielr
ping -c1 ansible1-danielr
ping -c1 ansible2-danielr
ping -c1 champlain.edu
```

Expected: DNS resolves `controller01` to `10.0.5.90`, all pings succeed.


While SSH'd into controller as daniel:

```bash
sudo -i
```

On `controller-danielr` as your named sudo user:

```bash
sudo apt install ansible sshpass python3-paramiko -y
ansible --version
```


---

Configure Passwordless sudo for daniel

Create `/etc/sudoers.d/sys265` on **all three Linux hosts** (controller, ansible1, ansible2):

```bash
echo "daniel ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/sys265
# Note: the lab doc references 'deployer' here — we're using 'daniel' instead
sudo chmod 440 /etc/sudoers.d/sys265
```

Verify the sudoers file is valid:

```bash
sudo visudo -c
```

---

## SSH Key Setup for daniel

### Generate RSA keypair on controller (as daniel)

```bash
ssh-keygen -t rsa    # enter a passphrase when prompted
```

### Copy public key to ansible1 and ansible2

```bash
ssh-copy-id daniel@ansible1-danielr
ssh-copy-id daniel@ansible2-danielr
```

Enter daniel's password when prompted. This adds the controller's public key to each node's `~/.ssh/authorized_keys`.

### Load key into ssh-agent (4-hour lifetime)

```bash
eval $(ssh-agent)
ssh-add -t 14400 ~/.ssh/id_rsa
# Enter passphrase once here
```

### Test passwordless SSH

```bash
ssh daniel@ansible01
sudo -i         # should elevate without password
exit
exit

ssh daniel@ansible02
sudo -i
exit
exit
```

Passwordless SSH + root elevation on both nodes


---

##  Ansible Directory Structure and Inventory

As the `daniel` user on controller:

```bash
mkdir -p ~/ansible/roles
cd ~/ansible
```

Create `inventory.txt`:

```bash
echo "ansible01" >> inventory.txt
echo "ansible02" >> inventory.txt
```

### Run the ping module against all hosts

```bash
ansible all -m ping -i inventory.txt
```

Expected output: both hosts return `"ping": "pong"` with `SUCCESS`.

### Bonus: Capture with tcpdump

In a second terminal:

```bash
sudo tcpdump -i ens18 host ansible01 -w /tmp/ansible_ping.pcap
```

Run the ansible ping, then stop tcpdump. The capture will show SSH sessions (TCP port 22) — Ansible communicates entirely over SSH, not ICMP. You'll see the TCP three-way handshake, encrypted SSH data, and clean teardown for each managed host.

### Ad-hoc commands

```bash
ansible all -a "id" -i inventory.txt
ansible all -a "uptime" -i inventory.txt
ansible all -a "df -h" -i inventory.txt
ansible all -a "free -m" -i inventory.txt
```


---

## Inventory Groups — Add [webmin] tag

Update `inventory.txt`:

```ini
ansible01

[webmin]
ansible02
```

Test ping against only the webmin group:

```bash
ansible webmin -m ping -i inventory.txt
```

---

##  Webmin Playbook via Ansible Galaxy

### Install the Galaxy role

```bash
cd ~/ansible
ansible-galaxy install semuadmin.webmin -p roles/
ls roles/
```

> Note: The `semuadmin.webmin` role may be deprecated. If the install fails or the role doesn't work, either search galaxy.ansible.com for an alternative or write the playbook manually (see manual approach below).

### Create the playbook: `roles/webmin.yml`

```yaml
---
- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewalld_enable: true
  roles:
    - semuadmin.webmin
  tasks:
    - name: add firewall rule
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
```

### If the Galaxy role is deprecated — manual webmin playbook for Rocky

```yaml
---
- name: Install Webmin on Rocky
  hosts: webmin
  become: true
  tasks:
    - name: Add webmin repo
      yum_repository:
        name: webmin
        description: Webmin Distribution Neutral
        baseurl: https://download.webmin.com/download/yum
        gpgcheck: yes
        gpgkey: https://download.webmin.com/jcameron-key.asc
        enabled: yes

    - name: Install webmin
      dnf:
        name: webmin
        state: present

    - name: Enable and start webmin service
      systemd:
        name: webmin
        enabled: yes
        state: started

    - name: Open firewall port 10000
      firewalld:
        port: 10000/tcp
        permanent: true
        state: enabled
        immediate: true
```

### Run the playbook

```bash
ansible-playbook -i inventory.txt roles/webmin.yml
```

### Access Webmin

From `mgmt01`, open a browser:

```
https://ansible02.DanielR.local:10000
```

Login as `root` with root's password on ansible2.

###  Webmin logged-in interface

<img width="740" height="723" alt="image" src="https://github.com/user-attachments/assets/af77a708-e206-4ca0-890d-7736ee3eafce" />

---

## Ansible Galaxy — Deploy a Role to ansible01

###  Deploy a different Galaxy role to ansible01

Search galaxy.ansible.com for a role compatible with Ubuntu. Good candidates:

- `geerlingguy.ntp` — NTP time sync
- `geerlingguy.git` — Git installation
- `geerlingguy.nodejs` — Node.js

Example using `geerlingguy.ntp`:

```bash
ansible-galaxy install geerlingguy.ntp -p roles/
```

Create `roles/ntp.yml`:

```yaml
---
- name: Install NTP on ansible01
  hosts: ansible01
  become: true
  roles:
    - geerlingguy.ntp
```

Run it:

```bash
ansible-playbook -i inventory.txt roles/ntp.yml
```

SSH into ansible1 and verify:

```bash
ssh daniel@ansible01
systemctl status ntpd
ntpq -p
```


---

##  Windows Automation — Prepare mgmt01

### Verify OpenSSH is running on mgmt01

On `mgmt01`, open an administrative PowerShell:

```powershell
Get-Service sshd
```

If not installed:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

### Set PowerShell as default SSH shell

```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### Add daniel's public key to mgmt01

From controller, copy daniel's public key:

```bash
cat ~/.ssh/id_rsa.pub
```

On mgmt01, create the authorized_keys file for your admin account:

```powershell
# Run as administrator on mgmt01
$authorizedKeysPath = "C:\ProgramData\ssh\administrators_authorized_keys"
Add-Content -Path $authorizedKeysPath -Value "<paste daniel public key here>"

# Fix permissions (required by OpenSSH on Windows)
icacls $authorizedKeysPath /inheritance:r /grant "SYSTEM:(F)" /grant "Administrators:(F)"
```

### Add DNS record for mgmt01 on ad01

If not already present, add an A record for `mgmt01` pointing to `10.0.5.10` in DNS Manager on ad01.


From controller as daniel:

```bash
ssh Administrator@mgmt01.DanielR.local
```

---

## Add Windows Hosts to Inventory

Update `~/ansible/inventory.txt`:

```ini
ansible01

[webmin]
ansible02

[windows]
mgmt01

[windows:vars]
ansible_shell_type=powershell
```

### Run win_ping against mgmt01

```bash
ansible windows -i inventory.txt -m win_ping -u Administrator@DanielR.local --ask-pass
```

### Add wks01 to windows group

Update `inventory.txt`:

```ini
[windows]
mgmt01
wks01
```

If you get a host key checking error, create `ansible.cfg` in `~/ansible/`:

```ini
[defaults]
host_key_checking = false
```

Rerun win_ping:

```bash
ansible windows -i inventory.txt -m win_ping -u Administrator@DanielR.local --ask-pass
```

---

## Software Deployment via win_chocolatey

> **Warning:** Chocolatey's public servers rate-limit connections. If you get failures, wait before retrying.

### Create `roles/windows_software.yml`

```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

### Run the playbook

```bash
ansible-playbook -i inventory.txt roles/windows_software.yml -u Administrator@DanielR.local --ask-pass
```

### Verify installed packages on mgmt01

SSH into mgmt01:

```bash
ssh daniel-adm@mgmt01-danielr.DanielR.local
```

In the PowerShell session:

```powershell
C:\ProgramData\chocolatey\bin\choco.exe list --local-only
```

Expected output includes: `firefox`, `7zip`, `notepadplusplus`.

---


### Directory layout on controller

```
/home/daniel/ansible/
├── ansible.cfg
├── inventory.txt
└── roles/
    ├── webmin.yml
    ├── ntp.yml
    ├── windows_software.yml
    ├── semuadmin.webmin/
    └── geerlingguy.ntp/
```

### `ansible.cfg`

```ini
[defaults]
host_key_checking = false
```

### `inventory.txt` (final state)

```ini
ansible01

[webmin]
ansible02

[windows]
mgmt01
wks01

[windows:vars]
ansible_shell_type=powershell
```

---

## Quick Reference: Common Ansible Commands

```bash
# Ad-hoc ping all hosts
ansible all -m ping -i inventory.txt

# Ad-hoc shell command
ansible all -a "uptime" -i inventory.txt

# Run a playbook
ansible-playbook -i inventory.txt roles/webmin.yml

# Run against windows with password auth
ansible windows -i inventory.txt -m win_ping -u Administrator@DanielR.local --ask-pass

# Install a Galaxy role
ansible-galaxy install <author.rolename> -p roles/

# Check playbook syntax before running
ansible-playbook --syntax-check roles/webmin.yml

# Dry run
ansible-playbook -i inventory.txt roles/webmin.yml --check
```
