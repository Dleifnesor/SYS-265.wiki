
## Overview

Instead of raw string filtering, this approach parses each Apache log line word-by-word into a `PSCustomObject`. This gives you named properties (`IP`, `Method`, `Page`, `StatusCode`, etc.) that you can query cleanly with `Where-Object`.

Apache Combined Log Format reference:

```
IP - - [Timestamp] "METHOD /page HTTP/1.1" StatusCode Size "Referrer" "UserAgent"
```

---

## File 1 — `ApacheLogs1.ps1` (Function Definition)

```powershell
function Get-ApacheLogs {
    param (
        [string]$LogPath = "C:\xampp\apache\logs\access.log"
    )

    $logLines = Get-Content -Path $LogPath
    $parsedLogs = @()

    foreach ($line in $logLines) {
        # Split the line into words/tokens
        $words = $line -split ' '

        # Guard against malformed lines
        if ($words.Count -lt 10) { continue }

        # Build a PSCustomObject mapping field names to values
        $logEntry = [PSCustomObject]@{
            IP         = $words[0]
            Ident      = $words[1]
            Auth       = $words[2]
            Timestamp  = ($words[3] + " " + $words[4]) -replace '[\[\]]', ''
            Method     = $words[5] -replace '"', ''
            Page       = $words[6]
            Protocol   = $words[7] -replace '"', ''
            StatusCode = $words[8]
            Size       = $words[9]
            Referrer   = if ($words.Count -gt 10) { $words[10] -replace '"', '' } else { '-' }
            UserAgent  = if ($words.Count -gt 11) { ($words[11..($words.Count - 1)] -join ' ') -replace '"', '' } else { '-' }
        }

        $parsedLogs += $logEntry
    }

    return $parsedLogs
}
```

---

## File 2 — `main.ps1` (Caller with Dot Notation)

```powershell
# Dot-source the function file so Get-ApacheLogs is available in this scope
. .\ApacheLogs1.ps1

# --- Deliverable 1 ---
# Call the function and store all parsed logs in a variable
$logs = Get-ApacheLogs -LogPath "C:\xampp\apache\logs\access.log"

# Print every log entry
Write-Host "`n=== Deliverable 1: All Parsed Logs ===" -ForegroundColor Cyan
$logs | Format-Table -AutoSize

# --- Deliverable 2 ---
# Filter: Page contains "page2.html" AND Referrer contains "index.html"
Write-Host "`n=== Deliverable 2: page2.html Referrer'd from index.html ===" -ForegroundColor Cyan
$logs | Where-Object { $_.Page -ilike "*page2.html*" -and $_.Referrer -ilike "*index.html*" } | Format-Table -AutoSize
```

---

## Notes

**Dot notation** (`. .\ApacheLogs1.ps1`) runs the function file in the current scope, making `Get-ApacheLogs` available to `main.ps1` without importing a module.

**Log field index map** (0-based after splitting on space):

| Index | Field      |
|-------|------------|
| 0     | IP         |
| 1     | Ident      |
| 2     | Auth       |
| 3     | Date       |
| 4     | Time+Zone  |
| 5     | Method     |
| 6     | Page       |
| 7     | Protocol   |
| 8     | StatusCode |
| 9     | Size       |
| 10    | Referrer   |
| 11+   | UserAgent  |

**Filtering for 10.x network** (optional bonus query):

```powershell
$logs | Where-Object { $_.IP -ilike "10.*" }
```

**GitHub repo structure:**

```
repo/
├── ApacheLogs1.ps1   # function definition
└── main.ps1          # dot-sources function, calls it, applies Where-Object filters
```
