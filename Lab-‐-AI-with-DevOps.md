
1. [Environment Overview](#1-environment-overview)
2. [Prerequisites and Installation](#2-prerequisites-and-installation)
3. [Inventory File Structure](#3-inventory-file-structure)
4. [Ansible Configuration](#4-ansible-configuration)
5. [Group 01 Breakdown](#5-group-01-breakdown)
6. [Group 02 Breakdown](#6-group-02-breakdown)
7. [Group 03 Breakdown](#7-group-03-breakdown)
8. [Group 04 Breakdown](#8-group-04-breakdown)
9. [Group 05 Breakdown](#9-group-05-breakdown)
10. [GPO Reference Summary](#10-gpo-reference-summary)
11. [Common Troubleshooting](#11-common-troubleshooting)
12. [Running Order and Usage](#12-running-order-and-usage)

---

## 1. Environment Overview

| Hostname | Role | OS | IP | Domain |
|---|---|---|---|---|
| AD01 | Domain Controller (AD DS, DNS) | Windows Server 2022 Core | 10.0.5.5 | DanielR.local |
| MGMT01 | Member Server (GUI management) | Windows Server 2022 GUI | 10.0.5.10 | DanielR.local |
| WKS01 | Domain-joined workstation | Windows 11 | 10.0.5.x | DanielR.local |
| controller-danielr | Ansible controller | Ubuntu | 10.0.5.90 | Standalone |
| Ansible01 | Target node | Rocky Linux | 10.0.5.x | Standalone |
| Ansible02 | Target node | Rocky Linux | 10.0.5.x | Standalone |

**DNS:** AD01 hosts both the forward lookup zone (`DanielR.local`) and reverse lookup zone. All hosts have A and PTR records. This is critical for Ansible WinRM connectivity, as Windows hosts are addressed by hostname and require DNS resolution to succeed.

**Domain:** `DanielR.local` | Distinguished Name: `DC=DanielR,DC=local`

---

## 2. Prerequisites and Installation

### 2.1 Ansible Controller Setup (Ubuntu)

Ansible is managed via `pip` or the system package manager. The following was used on `controller-danielr`:

```bash
# Update package list
sudo apt update

# Install Python pip and dependencies
sudo apt install -y python3-pip python3-dev

# Install Ansible
pip3 install ansible

# Verify installation
ansible --version
```

Expected output includes the Ansible core version, Python version, and config file path.

#### Install the Windows Collection

Windows host management requires the `ansible.windows` collection:

```bash
ansible-galaxy collection install ansible.windows
```

This provides modules including `win_shell`, `win_regedit`, `win_user`, `win_feature`, `win_service`, and `win_copy` used throughout all five groups.

#### Install pywinrm (WinRM Transport for Python)

WinRM is the transport Ansible uses to communicate with Windows hosts. The `pywinrm` package must be installed on the controller:

```bash
pip3 install pywinrm
```

Without this, every Windows play will fail at connection time with a transport error.

---

### 2.2 WinRM Configuration on Windows Hosts

WinRM must be configured on each Windows host before Ansible can manage it. Run the following on each Windows host (AD01, MGMT01, WKS01) in PowerShell as Administrator. On Server Core (AD01), this runs directly at the console or over a bastion connection.

```powershell
# Enable WinRM with default settings
Enable-PSRemoting -Force

# Allow unencrypted connections (lab only - not production)
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
winrm set winrm/config/service/auth '@{Basic="true"}'

# Verify WinRM is listening
winrm enumerate winrm/config/listener
```

For a lab environment using local or domain credentials, basic auth over HTTP is acceptable. In production, HTTPS with a certificate and Kerberos or NTLM auth would be used instead.

Verify connectivity from the controller:

```bash
ansible windows -m ansible.windows.win_ping -i inventory.yml
```

---

### 2.3 SSH Configuration on Rocky Hosts

Rocky Linux hosts use SSH as the Ansible transport. The controller's SSH public key must be present in `/root/.ssh/authorized_keys` (or the target user's authorized_keys) on Ansible01 and Ansible02.

```bash
# Generate SSH key on the controller if not already present
ssh-keygen -t ed25519 -C "ansible-controller"

# Copy public key to each Rocky host
ssh-copy-id root@ansible01
ssh-copy-id root@ansible02

# Test SSH connectivity
ansible rocky -m ansible.builtin.ping -i inventory.yml
```

---

### 2.4 Group Policy PowerShell Module on AD01

The GroupPolicy module ships as part of the AD DS role. All GPO tasks in the playbooks use cmdlets from this module (`New-GPO`, `New-GPLink`, `Set-GPRegistryValue`, `Get-GPInheritance`). No additional installation is needed on AD01. Confirm availability:

```powershell
Get-Module -ListAvailable -Name GroupPolicy
```

---

## 3. Inventory File Structure

The inventory file lives on the controller at `/etc/ansible/inventory.yml` or in the working directory. The structure used for this lab:

```yaml
all:
  children:
    windows:
      hosts:
        AD01:
          ansible_host: 10.0.5.5
          ansible_user: Administrator
          ansible_password: "YourPasswordHere"
          ansible_connection: winrm
          ansible_winrm_transport: basic
          ansible_winrm_server_cert_validation: ignore
          ansible_port: 5985
        MGMT01:
          ansible_host: 10.0.5.10
          ansible_user: Administrator
          ansible_password: "YourPasswordHere"
          ansible_connection: winrm
          ansible_winrm_transport: basic
          ansible_winrm_server_cert_validation: ignore
          ansible_port: 5985
        WKS01:
          ansible_host: 10.0.5.x
          ansible_user: DanielR\Administrator
          ansible_password: "YourPasswordHere"
          ansible_connection: winrm
          ansible_winrm_transport: basic
          ansible_winrm_server_cert_validation: ignore
          ansible_port: 5985
    rocky:
      hosts:
        Ansible01:
          ansible_host: 10.0.5.x
          ansible_user: root
          ansible_ssh_private_key_file: ~/.ssh/id_ed25519
        Ansible02:
          ansible_host: 10.0.5.x
          ansible_user: root
          ansible_ssh_private_key_file: ~/.ssh/id_ed25519
```

> **Note:** Store credentials in Ansible Vault in any real deployment. For this lab, plaintext in the inventory is acceptable when the file is not shared or committed to a repository.

---

## 4. Ansible Configuration

An `ansible.cfg` file in the working directory controls default behavior:

```ini
[defaults]
inventory          = ./inventory.yml
host_key_checking  = False
retry_files_enabled = False
stdout_callback    = yaml

[privilege_escalation]
become       = false
become_method = sudo
```

`host_key_checking = False` prevents SSH key prompt failures on first connection to Rocky hosts. `stdout_callback = yaml` formats output in a more readable tree structure than the default linear output.

---

## 5. Group 01 Breakdown

**File:** `group_01.yml`

### Tasks Summary

| Section | Target | What it Does |
|---|---|---|
| SysAdmin-1 | Windows | PowerShell `Get-PSDrive` reports all FileSystem drive usage in GB |
| SysAdmin-1 | Rocky | `df -h` with `--output` flag lists filesystem usage per mountpoint |
| SysAdmin-2 | All | Writes a text identity file with hostname, OS, and timestamp to each host |
| Hardening-1 | Windows | Disables the built-in Guest account via `win_user` |
| Hardening-2 | Rocky | Ensures `firewalld` is started and enabled at boot |
| GPO-1 | AD01 | Creates `Lab-G01-Hardening` GPO and links it to `DC=DanielR,DC=local` |
| GPO-2 | AD01 | Sets `NoDriveTypeAutoRun=255` (disables Autorun on all drive types) |
| GPO-3 | AD01 | Sets screensaver timeout (600 sec) and requires password on resume |

### Key Concepts

**changed_when: false** appears on every read-only shell command in this group. Without it, Ansible marks the host as `changed` on every run regardless of whether state was modified. This matters for reports, change tracking, and idempotency checks.

**block/rescue** is used in SysAdmin-2 to handle write failures cleanly. The `rescue` block only executes if a task inside the `block` raises an error. This prevents the play from aborting and instead surfaces a human-readable failure message.

**Identity file path difference:** Windows uses `C:\ansible_host_id.txt` while Rocky uses `/etc/ansible_host_id`. The `when: ansible_os_family ==` conditional on each task scopes execution to the correct family without requiring separate plays.

**GPO creation pattern used throughout all groups:**

```powershell
$gpo = Get-GPO -Name "Lab-G01-Hardening" -ErrorAction SilentlyContinue
if (-not $gpo) { New-GPO -Name "Lab-G01-Hardening" | Out-Null; Write-Output "CREATED" }
else            { Write-Output "EXISTS" }
```

`-ErrorAction SilentlyContinue` prevents PowerShell from throwing a terminating error when the GPO does not exist. The sentinel string (`CREATED` / `EXISTS`) is read by `changed_when` to determine whether Ansible marks the task as changed.

**NoDriveTypeAutoRun = 255 (0xFF):** The bitmask covers all drive type flags: Unknown (1), No Root Directory (4), Removable (4), Fixed (8), Remote (16), CD-ROM (32), RAM Disk (64). OR-ing all bits together produces 255 = disable everything.

**Screensaver values:** `ScreenSaveTimeOut` is stored as `REG_SZ` (string), not DWORD, per the Windows specification. This is a common mistake when setting this value manually. The playbook uses `-Type String` accordingly.

---

## 6. Group 02 Breakdown

**File:** `group_02.yml`

### Tasks Summary

| Section | Target | What it Does |
|---|---|---|
| SysAdmin-1 | Windows | Ensures WinRM is started and set to `auto` start mode |
| SysAdmin-1 | Rocky | Ensures `sshd` is started and enabled |
| SysAdmin-2 | Windows | Creates local account `labuser` (password set only on first creation) |
| SysAdmin-2 | Rocky | Creates local account `labuser` with a SHA-512 hashed password |
| Hardening-1 | Windows | Disables LLMNR by setting `EnableMulticast=0` in the DNS client policy key |
| Hardening-2 | Rocky | Sets `MaxAuthTries 4` and `PermitRootLogin no` in `sshd_config` |
| GPO-1 | AD01 | Sets domain account lockout: threshold=5, duration=30min, window=30min |
| GPO-2 | AD01 | Sets `LegalNoticeCaption` and `LegalNoticeText` on the logon screen |
| GPO-3 | AD01 | Sets `DisableCMD=1` to block `cmd.exe` for standard domain users |

### Key Concepts

**update_password: on_create** on both `win_user` and `ansible.builtin.user` is critical for idempotency. Without this, Ansible resets the account password on every playbook run, which would undo any password changes made between runs and generate unnecessary change events in logs.

**SHA-512 hash generation** for the Rocky labuser password must be done before applying the playbook:

```bash
python3 -c "import crypt; print(crypt.crypt('LabP@ss2024!', crypt.mksalt(crypt.METHOD_SHA512)))"
```

The output (a `$6$...` string) replaces the placeholder in the `lab_pass_hash` variable. The `crypt` module is available in Python 3 standard library on most Linux distributions.

**LLMNR attack context:** Link-Local Multicast Name Resolution is a fallback protocol active when a DNS query fails. Tools like `Responder` listen for LLMNR broadcasts and reply with a poison response, causing the querying host to authenticate to the attacker's machine instead. Setting `EnableMulticast=0` in `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient` disables this broadcast fallback at the policy level.

**sshd handler pattern:** A handler named `Restart sshd` is defined at the play level and notified by both `lineinfile` tasks. Handlers run once at the end of the play regardless of how many times they are notified during the run. This means sshd restarts exactly once even if both directives changed, avoiding the risk of multiple rapid restarts.

**sshd -t validation:** Running `sshd -t` before the handler fires performs a syntax check on the modified config file. If there is a syntax error, the task fails before sshd is restarted, preventing a broken config from taking the SSH service down and locking out remote access.

**DisableCMD values:**
- `1` = disable `cmd.exe` and batch file execution entirely for the user
- `2` = allow `cmd.exe` but block `.bat` and `.cmd` execution
- This policy is User Configuration (HKCU) and only applies to standard (non-admin) domain users

---

## 7. Group 03 Breakdown

**File:** `group_03.yml`

### Tasks Summary

| Section | Target | What it Does |
|---|---|---|
| SysAdmin-1 | Rocky | Installs `net-tools` and `vim` via `dnf` |
| SysAdmin-2 | Windows | Removes the `Telnet-Client` Windows feature |
| Hardening-1 | Windows | Disables SMBv1 server protocol via `Set-SmbServerConfiguration` |
| Hardening-2 | Rocky | Sets `umask 0027` in both `/etc/profile` and `/etc/bashrc` |
| GPO-1 | AD01 | Disables Windows Script Host via `Enabled=0` under WSH settings |
| GPO-2 | AD01 | Sets `NoControlPanel=1` to restrict Control Panel access (User Config) |
| GPO-3 | AD01 | Sets `NoLMHash=1` to stop LAN Manager hash storage in the SAM |

### Key Concepts

**SMBv1 check-before-change pattern:** Rather than calling `Set-SmbServerConfiguration` unconditionally, the play reads the current state first with `Get-SmbServerConfiguration`. The disable command only runs when the result is `True`, and `changed_when` is tied to the sentinel output `DISABLED`. This prevents Ansible from reporting a false change on hosts where SMBv1 is already off.

**EternalBlue context:** SMBv1 is the protocol exploited by MS17-010 (EternalBlue), which was used by WannaCry and NotPetya. Microsoft disabled SMBv1 by default starting with Windows Server 2016 and Windows 10 v1709, but it can still be present on older systems or systems that were upgraded rather than cleanly installed. Explicitly disabling it ensures it cannot be re-enabled by a package update or feature install.

**umask 0027 explained:**

| Digit | Meaning |
|---|---|
| 0 | no restriction on owner (owner gets full rwx on directories, rw on files) |
| 2 | remove write permission from group (group gets read, no write) |
| 7 | remove all permissions from others (no read, write, or execute) |

Both `/etc/profile` (sourced by login shells) and `/etc/bashrc` (sourced by interactive non-login shells) are updated to cover all shell invocation paths. Without updating both, users who open a terminal without logging in (e.g., `su -s /bin/bash`) may still inherit the old umask.

**Windows Script Host attack context:** WSH executes `.vbs`, `.js`, and `.wsf` scripts directly from the filesystem or via double-click. It is a common payload delivery mechanism in phishing: an email attachment is a `.js` or `.vbs` file that downloads and executes a second-stage payload. Setting `Enabled=0` under `HKLM\Software\Microsoft\Windows Script Host\Settings` disables the host system-wide for all users.

**NoLMHash:** LAN Manager hashes split the password into two 7-character chunks and encrypt each independently with DES. This means any password 14 characters or fewer can be cracked as two independent 7-character passwords, reducing the effective search space dramatically. Setting `NoLMHash=1` prevents new LM hashes from being stored at the next password change. Existing hashes remain until passwords are reset.

---

## 8. Group 04 Breakdown

**File:** `group_04.yml`

### Tasks Summary

| Section | Target | What it Does |
|---|---|---|
| SysAdmin-1 | All | Gathers and displays OS family, distribution, architecture, IPs, and uptime |
| SysAdmin-2 | Windows | Stops/disables Print Spooler on AD01; ensures it runs on MGMT01 and WKS01 |
| SysAdmin-2 | Rocky | Ensures `crond` is started and enabled |
| Hardening-1 | Windows | Disables NetBIOS over TCP/IP on all IP-enabled network adapters via WMI |
| Hardening-2 | Rocky | Deploys `/etc/sudoers.d/99-ansible-timeout` with `timestamp_timeout=5` |
| GPO-1 | AD01 | Enables Windows Defender Firewall for Domain, Private, and Public profiles |
| GPO-2 | AD01 | Sets `RestrictAnonymousSAM=1` to block unauthenticated SAM enumeration |
| GPO-3 | AD01 | Sets `LmCompatibilityLevel=5` to require NTLMv2, refusing LM and NTLM |

### Key Concepts

**gather_facts: true in SysAdmin-1:** This is the only play in Group 04 that enables fact gathering on all hosts. The `ansible_all_ipv4_addresses` variable is a list; the Jinja2 `| join(', ')` filter converts it to a printable string. The `default([])` filter prevents an error if the variable is undefined on a host that gathered facts incompletely.

**Print Spooler conditional per host:**

```yaml
when: inventory_hostname == "AD01"
```

This scopes the stop/disable task to the domain controller only within a play targeting all Windows hosts. The inverse condition (`!= "AD01"`) runs on MGMT01 and WKS01. This avoids splitting into separate plays for what is a single conceptual task with host-specific behavior.

**PrintNightmare context (CVE-2021-1675 / CVE-2021-34527):** The Print Spooler service (`spoolsv.exe`) has a remote code execution vulnerability that allows any authenticated domain user to execute arbitrary code as SYSTEM on a domain controller. Microsoft's guidance is to disable and stop the Spooler service on all DCs where printing is not required. MGMT01 and WKS01 may legitimately use printing and retain the service.

**WMI NetBIOS disable:** The `Win32_NetworkAdapterConfiguration.SetTcpipNetbios(2)` method sets NetbiosOptions to `2` (disabled). Return code `0` means success; `84` means the value was already set. The playbook iterates all IP-enabled adapters to handle multi-homed hosts correctly rather than targeting a specific adapter index.

**sudoers.d drop-in pattern:** Writing to `/etc/sudoers.d/` rather than editing `/etc/sudoers` directly preserves the original file and makes the change auditable. The `validate: "visudo -cf %s"` parameter runs the config check before the file is written to disk. If `visudo` returns a non-zero exit code, the task fails without modifying the live sudoers configuration, preventing a broken sudo that locks out privilege escalation.

**LmCompatibilityLevel values:**

| Value | Behavior |
|---|---|
| 0 | Send LM and NTLM; never use NTLMv2 session security |
| 1 | Send LM and NTLM; use NTLMv2 session security if negotiated |
| 2 | Send NTLM only |
| 3 | Send NTLMv2 only |
| 4 | Send NTLMv2; refuse LM from clients |
| 5 | Send NTLMv2; refuse LM and NTLM from clients |

Value `5` is the most restrictive. Setting this on a domain controller prevents downgrade attacks where an attacker intercepts an authentication and forces the client to use the weaker protocol.

---

## 9. Group 05 Breakdown

**File:** `group_05.yml`

### Tasks Summary

| Section | Target | What it Does |
|---|---|---|
| SysAdmin-1 | Rocky | Creates `/etc/cron.d/ansible-disk-report` for a daily 06:00 `df` run |
| SysAdmin-1 | Windows | Counts the newest 1000 Security event log entries for activity baseline |
| SysAdmin-2 | All | Deploys a consistent authorization banner to all hosts |
| Hardening-1 | Windows | Enforces three UAC registry values: EnableLUA, consent prompt, secure desktop |
| Hardening-2 | Rocky | Blacklists `usb-storage` module and rebuilds initramfs via `dracut --force` |
| GPO-1 | AD01 | Sets MinPasswordLength=14, ComplexityEnabled=$true, PasswordHistoryCount=10 |
| GPO-2 | AD01 | Sets `EnableSecuritySignature=1` and `RequireSecuritySignature=1` for SMB |
| GPO-3 | AD01 | Sets `RestrictNullSessAccess=1` and clears `NullSessionPipes` |

### Key Concepts

**cron_file vs user crontab:** Using `cron_file: ansible-disk-report` writes to `/etc/cron.d/ansible-disk-report` rather than the root user's crontab. Files in `/etc/cron.d/` require a username field in the cron expression and are system-level jobs that survive user account deletion. This is the preferred pattern for Ansible-managed cron jobs.

**logger -t disk-report:** The `logger` command writes to syslog. The `-t` flag sets a tag that appears in `/var/log/messages`. This allows the disk report output to be found with:

```bash
grep disk-report /var/log/messages
```

**UAC registry values explained:**

| Key | Value | Effect |
|---|---|---|
| `EnableLUA` | 1 | UAC is active; all processes run with filtered tokens by default |
| `ConsentPromptBehaviorAdmin` | 2 | Admins must enter credentials (not just click through) at UAC prompt |
| `PromptOnSecureDesktop` | 1 | Prompt appears on isolated secure desktop, blocking shatter attacks |

Setting `EnableLUA=0` effectively disables UAC entirely, running every user process as full administrator. This is a common misconfiguration on development workstations that removes a significant defense-in-depth layer.

**usb-storage blacklist and dracut:** Writing to `/etc/modprobe.d/` prevents udev from auto-loading the module when a USB device is connected. However, the initramfs may still contain the module. `dracut --force` regenerates the initramfs for the currently running kernel to bake in the blacklist at boot time. The task uses `when: usb_result.changed` to skip the rebuild on runs where the config file was not modified, avoiding a time-consuming and unnecessary initramfs regeneration.

**SMB signing attack context:** Without SMB signing required, NTLM relay attacks are viable. An attacker captures an authentication (via LLMNR/NBT-NS poisoning or a forced authentication) and relays it to another SMB host. If that host does not require signing, the session proceeds as the captured account. Setting `RequireSecuritySignature=1` on the server service means all inbound sessions must be signed, breaking the relay chain because the attacker cannot forge a valid signature without knowing the session key.

**NullSessionPipes with MultiString empty value:** Setting `NullSessionPipes` to an empty MultiString (`@()` in PowerShell) removes any pipe names from the anonymous access list. Legacy Windows allowed null sessions to access specific named pipes (e.g., `LSARPC`, `SAMR`) for enumeration. Clearing this list, combined with `RestrictNullSessAccess=1`, closes both the mechanism and the list of exceptions simultaneously.

---

## 10. GPO Reference Summary

| GPO Name | Group | Scope | Key Settings |
|---|---|---|---|
| Lab-G01-Hardening | 01 | Domain root | NoDriveTypeAutoRun=255, ScreenSaveTimeOut=600, ScreenSaverIsSecure=1 |
| Lab-G02-Hardening | 02 | Domain root | LockoutThreshold=5, LegalNotice, DisableCMD=1 |
| Lab-G03-Hardening | 03 | Domain root | WSH Enabled=0, NoControlPanel=1, NoLMHash=1 |
| Lab-G04-Hardening | 04 | Domain root | Firewall all profiles=1, RestrictAnonymousSAM=1, LmCompatibilityLevel=5 |
| Lab-G05-Hardening | 05 | Domain root | MinPasswordLength=14, SMB signing required, NullSessionPipes cleared |

All GPOs are linked to `DC=DanielR,DC=local` (domain root) and apply to all domain-joined computers and users by default. If finer-grained targeting is needed (e.g., applying only to workstations), the link target can be changed to a specific OU at the `New-GPLink` call.

Verify all GPOs from AD01 at any time:

```powershell
Get-GPO -All | Select-Object DisplayName, GpoStatus, CreationTime | Sort-Object DisplayName
```

---

## 11. Common Troubleshooting

### WinRM Connection Refused

```
UNREACHABLE! => {"msg": "ntlm: HTTPSConnectionPool..."}
```

**Check:** WinRM listener is running and on the correct port (5985 for HTTP):

```powershell
winrm enumerate winrm/config/listener
netstat -an | findstr 5985
```

If no listener is shown, re-run `Enable-PSRemoting -Force` on the affected Windows host.

---

### win_shell Task Skipped in --check Mode

This is expected behavior. `win_shell` and `win_command` do not support check mode natively because Ansible cannot simulate arbitrary PowerShell. Tasks using these modules are skipped with a warning. Tasks using native modules (`win_regedit`, `win_user`, `win_service`) do support check mode and will show predicted state changes.

---

### GPO Cmdlets Not Found on AD01

```
The term 'Get-GPO' is not recognized
```

The GroupPolicy module is only available when the Group Policy Management feature is installed. On Server Core, verify:

```powershell
Get-WindowsFeature GPMC
```

If not installed:

```powershell
Install-WindowsFeature GPMC
```

---

### SHA-512 Hash Placeholder Not Replaced (Group 02)

If the Rocky `labuser` task fails with a PAM authentication error, the `lab_pass_hash` variable still contains the placeholder value. Generate a real hash:

```bash
python3 -c "import crypt; print(crypt.crypt('LabP@ss2024!', crypt.mksalt(crypt.METHOD_SHA512)))"
```

Replace the `$6$replacethissalt$...` string in `group_02.yml` with the output before running.

---

### dracut Takes Several Minutes (Group 05)

This is normal. `dracut --force` regenerates the full initramfs image. On a minimal Rocky VM with limited RAM it can take 1-3 minutes. The task will not time out under default Ansible settings (async timeout is 10+ minutes), but it will appear to hang. Let it complete.

---

### gpupdate /force Returns Non-Zero Exit on WKS01

WKS01 may report policy application errors if it has not yet received the GPO link due to AD replication delay. Wait 15-30 seconds and re-run the gpupdate play in isolation:

```bash
ansible WKS01 -m ansible.windows.win_shell -a "gpupdate /force" -i inventory.yml
```

---

## 12. Running Order and Usage

### Dry Run (Recommended Before First Apply)

```bash
ansible-playbook group_01.yml --check
ansible-playbook group_02.yml --check
ansible-playbook group_03.yml --check
ansible-playbook group_04.yml --check
ansible-playbook group_05.yml --check
```

Check mode simulates the run without making changes. Note that `win_shell`/`win_command` tasks are skipped in check mode. Review the output for any `FAILED` or `UNREACHABLE` entries before proceeding.

### Apply All Groups in Order

```bash
for group in 01 02 03 04 05; do
    ansible-playbook group_${group}.yml
done
```

### Run a Single Group with Verbose Output

```bash
ansible-playbook group_03.yml -v
```

Adding `-v` through `-vvvv` increases verbosity. `-vvv` shows full module arguments and raw output from remote commands. `-vvvv` adds connection-level debugging.

### Target a Single Host for Testing

```bash
ansible-playbook group_01.yml --limit AD01
```

`--limit` restricts execution to the specified host or group pattern without modifying the playbook.

### Re-run Only Failed Tasks

```bash
ansible-playbook group_02.yml --limit @group_02.retry
```

When a playbook fails, Ansible writes a `.retry` file listing the hosts that failed. The `--limit @filename` syntax re-runs only those hosts.

### Verify GPO State After Applying

After running any group containing GPO tasks, verify from AD01:

```powershell
# List all lab GPOs
Get-GPO -All | Where-Object { $_.DisplayName -like "Lab-G*" } |
  Select-Object DisplayName, GpoStatus

# Check GPO links on domain root
Get-GPInheritance -Target "DC=DanielR,DC=local" |
  Select-Object -ExpandProperty GpoLinks |
  Select-Object DisplayName, Enabled, Enforced
```
