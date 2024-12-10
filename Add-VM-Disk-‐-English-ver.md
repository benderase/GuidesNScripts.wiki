Certainly! Below is the rewritten script with detailed English explanations.

### Prerequisites
1. **PowerCLI Installed** - If PowerCLI is not installed, you can install it with:
   ```powershell
   Install-Module -Name VMware.PowerCLI -Scope CurrentUser
   ```
2. **Access to vCenter** - Ensure you have the necessary permissions to connect to the vCenter and manage VMs.

### The Script

```powershell
# Function to connect to vCenter and add a disk to a VM's datastore
param (
    [Parameter(Mandatory = $true)]
    [string]$vCenterName,  # Name of the vCenter Server

    [Parameter(Mandatory = $true)]
    [string]$vmName,  # Name of the Virtual Machine

    [Parameter(Mandatory = $true)]
    [int]$diskSizeGB  # Size of the new disk in GB
)

# Import PowerCLI module
Import-Module VMware.PowerCLI -ErrorAction Stop

# Disable certificate warnings
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false

try {
    # Connect to vCenter
    Write-Host "Connecting to vCenter: $vCenterName..." -ForegroundColor Yellow
    Connect-VIServer -Server $vCenterName -WarningAction SilentlyContinue

    # Find the Virtual Machine
    Write-Host "Searching for VM: $vmName..." -ForegroundColor Yellow
    $vm = Get-VM -Name $vmName
    if (-not $vm) {
        throw "VM $vmName not found!"
    }

    # Retrieve the datastore associated with the VM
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

### Explanation
1. **Inputs**:
   - `$vCenterName`: The name of the vCenter server to connect to.
   - `$vmName`: The name of the Virtual Machine (VM) to which the disk will be added.
   - `$diskSizeGB`: The size of the disk to be added, specified in GB.

2. **Steps**:
   - **Import PowerCLI Module**: Ensures that VMware.PowerCLI commands are available.
   - **Connect to vCenter**: Connects to the specified vCenter server.
   - **Locate VM**: Searches for the VM by name.
   - **Fetch Datastore**: Identifies the datastore where the VM resides.
   - **Add Disk**: Adds a new virtual disk to the VM on the specified datastore.
   - **Disconnect from vCenter**: Ensures the session is properly closed.

3. **Error Handling**:
   - Checks for errors such as the VM not being found or issues with the datastore.
   - Displays user-friendly messages if an error occurs.

### Example Usage
```powershell
.\Add-VM-Disk.ps1 -vCenterName "vcenter.local" -vmName "MyVM" -diskSizeGB 20
```

Let me know if you have any questions or need further modifications! 😊