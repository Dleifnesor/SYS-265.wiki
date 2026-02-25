
## Setup - Navigate to Apache Logs Directory

```powershell
# Open PowerShell ISE as Administrator, then set working directory
Set-Location "C:\xampp\apache\logs"

# Verify contents
Get-ChildItem
```

---

## Deliverable 1 - Screenshot of Web Page Access

No script required. Access your XAMPP web pages via browser and screenshot.

---

## Deliverable 2 - List Only the Last 5 Apache Log Entries

```powershell
Get-Content "C:\xampp\apache\logs\access.log" | Select-Object -Last 5
```

---

## Deliverable 3 - Display Only Logs Containing 404 or 400

```powershell
Get-Content "C:\xampp\apache\logs\access.log" | Where-Object { $_ -match " 404 " -or $_ -match " 400 " }
```

---

## Deliverable 4 - Display Only Logs That Do NOT Contain 200

```powershell
Get-Content "C:\xampp\apache\logs\access.log" | Where-Object { $_ -notmatch " 200 " }
```

---

## Deliverable 5 - Get Error Logs from Every `.log` File with Line Numbers

```powershell
Get-ChildItem -Path "C:\xampp\apache\logs\" -Filter "*.log" | ForEach-Object {
    Select-String -Path $_.FullName -Pattern "error"
}
```

`Select-String` outputs results in the format `filename:lineNumber:content` by default, satisfying the line number requirement.

---

## Deliverable 6 - Display Only IP Addresses for 404 Records

```powershell
$logs = Get-Content "C:\xampp\apache\logs\access.log"
$logs | Where-Object { $_ -match " 404 " } | ForEach-Object {
    if ($_ -match "^(\d{1,3}(?:\.\d{1,3}){3})") {
        $matches[1]
    }
}
```

---

## Deliverable 7 - Count IPs from Deliverable 6

```powershell
$ips = Get-Content "C:\xampp\apache\logs\access.log" | Where-Object { $_ -match " 404 " } | ForEach-Object {
    if ($_ -match "^(\d{1,3}(?:\.\d{1,3}){3})") {
        $matches[1]
    }
}

$ips | Group-Object | Select-Object Name, Count
```

To get a simple total count:

```powershell
$ips.Count
```

---

## Full Combined Script

```powershell
$logPath = "C:\xampp\apache\logs\access.log"
$logDir  = "C:\xampp\apache\logs\"

Write-Host "`n--- Deliverable 2: Last 5 Log Entries ---"
Get-Content $logPath | Select-Object -Last 5

Write-Host "`n--- Deliverable 3: 404 and 400 Entries ---"
Get-Content $logPath | Where-Object { $_ -match " 404 " -or $_ -match " 400 " }

Write-Host "`n--- Deliverable 4: Non-200 Entries ---"
Get-Content $logPath | Where-Object { $_ -notmatch " 200 " }

Write-Host "`n--- Deliverable 5: Error Lines from All .log Files (with line numbers) ---"
Get-ChildItem -Path $logDir -Filter "*.log" | ForEach-Object {
    Select-String -Path $_.FullName -Pattern "error"
}

Write-Host "`n--- Deliverable 6: IP Addresses for 404 Records ---"
$ips = Get-Content $logPath | Where-Object { $_ -match " 404 " } | ForEach-Object {
    if ($_ -match "^(\d{1,3}(?:\.\d{1,3}){3})") {
        $matches[1]
    }
}
$ips

Write-Host "`n--- Deliverable 7: Count of 404 IPs ---"
$ips | Group-Object | Select-Object Name, Count
Write-Host "Total 404 IP entries: $($ips.Count)"
```
