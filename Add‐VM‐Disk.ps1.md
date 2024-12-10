כמובן, הנה תוכנית ב-PowerShell המשתמשת ב-VMware PowerCLI כדי להתחבר ל-vCenter, לזהות את ה-VM host ולהוסיף דיסק חדש מתוך ה-Datastore שבו נמצא ה-VM.

### דרישות מוקדמות
1. **PowerCLI מותקן** - אם אין לך את PowerCLI מותקן, תוכל להתקין אותו באמצעות PowerShell:
   ```powershell
   Install-Module -Name VMware.PowerCLI -Scope CurrentUser
   ```
2. **גישה ל-vCenter** - ודא שיש לך הרשאות מתאימות כדי להתחבר ל-vCenter ולנהל VM.

### הקוד

```powershell
# Function to connect to vCenter and add a disk to a VM's datastore
param (
    [Parameter(Mandatory = $true)]
    [string]$vCenterName,

    [Parameter(Mandatory = $true)]
    [string]$vmName,

    [Parameter(Mandatory = $true)]
    [int]$diskSizeGB
)

# Import PowerCLI module
Import-Module VMware.PowerCLI -ErrorAction Stop

# Disable certificate warnings
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false

try {
    # Connect to vCenter
    Write-Host "Connecting to vCenter: $vCenterName..." -ForegroundColor Yellow
    Connect-VIServer -Server $vCenterName -WarningAction SilentlyContinue

    # Find the VM
    Write-Host "Searching for VM: $vmName..." -ForegroundColor Yellow
    $vm = Get-VM -Name $vmName
    if (-not $vm) {
        throw "VM $vmName not found!"
    }

    # Get the datastore where the VM is located
    Write-Host "Fetching datastore for VM..." -ForegroundColor Yellow
    $datastore = Get-Datastore -RelatedObject $vm
    if (-not $datastore) {
        throw "No datastore found for VM $vmName!"
    }

    # Add a new disk to the VM
    Write-Host "Adding a $diskSizeGB GB disk to VM $vmName on datastore $datastore..." -ForegroundColor Yellow
    New-HardDisk -VM $vm -CapacityGB $diskSizeGB -Datastore $datastore -Persistence Persistent

    Write-Host "Disk added successfully to VM $vmName." -ForegroundColor Green
} catch {
    Write-Host "Error: $_" -ForegroundColor Red
} finally {
    # Disconnect from vCenter
    Disconnect-VIServer -Server $vCenterName -Confirm:$false
}
```

### הסבר הקוד
1. **קלטים**:
   - `$vCenterName` - שם ה-vCenter.
   - `$vmName` - שם ה-VM שאליו יתווסף הדיסק.
   - `$diskSizeGB` - גודל הדיסק (בג'יגה-בייט).

2. **תהליך**:
   - התחברות ל-vCenter.
   - זיהוי ה-VM וה-Datastore המשויך אליו.
   - הוספת דיסק חדש מתוך ה-Datastore שנמצא בשימוש ה-VM.

3. **ניהול שגיאות**:
   - התוכנית תדווח אם יש בעיות במציאת ה-VM או ה-Datastore.
   - התחברות ל-vCenter וסגירת חיבור בסיום.

### דוגמה להפעלה
```powershell
.\Add-VM-Disk.ps1 -vCenterName "vcenter.local" -vmName "MyVM" -diskSizeGB 20
```

תודיע אם יש שאלות או התאמות נוספות! 😊