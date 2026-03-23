IN THIS LAB I GOTTA DO TS
- Configure a Group Policy Object (GPO) in Active Directory
- Deploy a software package (.msi) domain-wide via GPO

my path: C:/Software/.msi
---

## Environment

| Host    | Role                        |
|---------|-----------------------------|
| AD01    | Active Directory / DNS      |
| MGMT01  | Management workstation (GUI + RSAT) |
| WKS01   | Domain workstation (test target) |

---

## Prerequisites

- AD01 joined and functional (AD DS, DNS roles installed)
- MGMT01 joined to domain with RSAT tools available
- WKS01 joined to domain under a regular named user account
- PowerShell remoting or direct console access to AD01 from MGMT01
- Group Policy Management feature installed on MGMT01

Install Group Policy Management if missing (run on MGMT01):
```powershell
Install-WindowsFeature -Name GPMC -IncludeManagementTools
```

---

<img width="1445" height="765" alt="image" src="https://github.com/user-attachments/assets/1c716256-ce26-46eb-9c26-6262024a1aa6" />


### Create the "Software Deploy" OU

```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=danielr,DC=local"
```

### Move WKS01 computer object into Software Deploy OU

```powershell
Get-ADComputer -Identity "WKS01" | Move-ADObject -TargetPath "OU=Software Deploy,DC=danielr,DC=local"
```

### Move your regular named user account into Software Deploy OU

```powershell
Get-ADUser -Identity "your-username" | Move-ADObject -TargetPath "OU=Software Deploy,DC=danielr,DC=local"
```

Replace `your-username` with your actual AD username.

### Delete the "Test OU"

If the OU has accidental deletion protection enabled, disable it first:
```powershell
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=danielr,DC=local" -ProtectedFromAccidentalDeletion $false
```

Then delete it:
```powershell
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=danielr,DC=local" -Recursive -Confirm:$false
```

### Optional - Wrap all of the above in a .ps1 script

```powershell
# gpo_ou_setup.ps1
$domain = "DC=danielr,DC=local"
$targetOU = "OU=Software Deploy,$domain"

# Create Software Deploy OU
New-ADOrganizationalUnit -Name "Software Deploy" -Path $domain

# Move WKS01
Get-ADComputer -Identity "WKS01" | Move-ADObject -TargetPath $targetOU

# Move named user - update value below
Get-ADUser -Identity "your-username" | Move-ADObject -TargetPath $targetOU

# Remove accidental deletion protection on Test OU then delete
Set-ADOrganizationalUnit -Identity "OU=Test OU,$domain" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,$domain" -Recursive -Confirm:$false

Write-Host "OU setup complete."
```

**Deliverable 1:** Screenshot of PowerShell commands and output on AD01 via MGMT01 showing OU creation, object moves, and Test OU deletion.

---

## Part 2 - Create the Software Share on MGMT01

### Download PuTTY x64 MSI

Download the current PuTTY 64-bit Windows Installer (.msi) from the official site and save it locally on MGMT01.

### Create the 'Software' share via PowerShell (run on MGMT01)

```powershell
# Create the directory
New-Item -ItemType Directory -Path "C:\Software" -Force

# Copy PuTTY MSI into it
Copy-Item -Path "C:\Users\<user>\Downloads\putty-64bit-*.msi" -Destination "C:\Software\"

# Create the SMB share
New-SmbShare -Name "Software" -Path "C:\Software" -FullAccess "Everyone"
```

Alternatively, scope permissions more tightly:
```powershell
New-SmbShare -Name "Software" -Path "C:\Software" `
    -ReadAccess "Domain Computers","Domain Users" `
    -FullAccess "Domain Admins"
```

### Test the share from WKS01 (run on WKS01 under regular named account)

```powershell
# Verify share is reachable and MSI is visible
Get-ChildItem \\MGMT01\Software
```

**Deliverable 2:** Screenshot from WKS01 showing regular named account, hostname, and the Software share with PuTTY's .msi visible.

---

## Part 3 - Create and Link the GPO

All steps below are performed via **Group Policy Management** GUI on MGMT01 unless noted.

### Steps (GUI)

1. Open **Group Policy Management** on MGMT01
2. Navigate to the **Software Deploy** OU
3. Right-click the OU → **Create a GPO in this domain, and Link it here...**
4. Name the GPO: `Deploy SW`
5. Right-click `Deploy SW` → **Edit**
6. Navigate to:
   ```
   Computer Configuration > Policies > Software Settings > Software installation
   ```
7. Right-click **Software installation** → **New** → **Package...**
8. Enter the UNC path to the MSI (use network path, not local):
   ```
   \\MGMT01\Software\putty-64bit-<version>.msi
   ```
9. Select **Assigned** as the deployment method → **OK**
10. Close the Group Policy Management Editor

---

## Part 4 - Apply GPO and Verify Installation on WKS01

### Force group policy update (run on WKS01)

```powershell
gpupdate /force
```

Allow the restart when prompted. PuTTY will install during the machine startup policy processing phase.

### Log back in to WKS01 under your regular named account and confirm PuTTY is installed.

---

## Part 5 - Verify via Event Viewer

### GUI - Event Viewer

1. Open **Event Viewer** on WKS01
2. Navigate to: `Windows Logs > System`
3. Filter by:
   - **Source:** Application Management Group Policy
   - **Level:** Information
4. Locate the event confirming:
   ```
   The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded.
   ```

### PowerShell - Query the same event log entry

```powershell
Get-WinEvent -LogName System |
    Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.LevelDisplayName -eq "Information" } |
    Select-Object -First 1 |
    Format-List TimeCreated, Id, LevelDisplayName, ProviderName, Message
```

Or filter by message content directly:
```powershell
Get-WinEvent -LogName System |
    Where-Object { $_.Message -like "*PuTTY*Deploy SW*" } |
    Format-List TimeCreated, Id, Message
```

**Deliverable 3:**
- Screenshot of the Event Viewer GUI showing the single System Information event from source `Application Management Group Policy` confirming the PuTTY install succeeded
- Screenshot of the PowerShell output showing the same event

