# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the milestone](#completing-the-milestone)
  - [Part 01 - Planning the module structure](#part-01---planning-the-module-structure)
  - [Part 02 - Implementing information gathering functions](#part-02---implementing-information-gathering-functions)
  - [Part 03 - Implementing checkpoint operations](#part-03---implementing-checkpoint-operations)
  - [Part 04 - Implementing VM cloning](#part-04---implementing-vm-cloning)
  - [Part 05 - Implementing resource management](#part-05---implementing-resource-management)
  - [Part 06 - Implementing guest operations](#part-06---implementing-guest-operations)
  - [Part 07 - Creating the interactive menu interface](#part-07---creating-the-interactive-menu-interface)
  - [Part 08 - Testing and refinement](#part-08---testing-and-refinement)
- [Deliverables](#deliverables)

## Overview
In this lab, I developed a comprehensive HyperV automation solution using PowerShell to manage virtual machines programmatically. The project required implementing eight core functions split into two categories: information gathering (read-only operations) and automation actions (state-modifying operations). I created both a traditional PowerShell module for scripting flexibility and an interactive menu-driven interface for user-friendly demonstrations. The implementation leveraged Microsoft's Hyper-V PowerShell cmdlets and followed PowerShell best practices for error handling, user feedback, and parameter validation. This lab provided hands-on experience with PowerShell module development, HyperV management APIs, and highlighted the differences between VMware's vCenter/pyvmomi approach and Microsoft's HyperV/PowerShell ecosystem.

## Objectives
- Implement two information gathering functions for VM data retrieval
- Develop six automation functions for VM management operations
- Create checkpoint/snapshot management functionality
- Implement full VM cloning with disk copying
- Develop resource adjustment capabilities (CPU and memory)
- Add guest operations (file copy and remote command execution)
- Build both module-based and menu-driven interfaces
- Compare PowerShell/HyperV automation with Python/pyvmomi approaches
- Handle edge cases and errors gracefully
- Document code with citations to Microsoft documentation
- Test all functions against various VM configurations
- Create professional demonstration-ready interface

## Completing the milestone

### Part 01 - Planning the module structure

I began this milestone by reviewing the requirements and planning my approach. The assignment called for eight distinct functions: two for information gathering and six for automation operations. Unlike the previous VMware lab with pyvmomi, this would use PowerShell and HyperV's native cmdlets.

First, I researched the available HyperV PowerShell cmdlets by reviewing Microsoft's documentation at https://docs.microsoft.com/en-us/powershell/module/hyper-v/. I identified the key cmdlets I would need:

- `Get-VM` - Retrieve VM objects
- `Get-VMNetworkAdapter` - Get network information
- `Get-VMHardDiskDrive` and `Get-VHD` - Disk information
- `Get-VMSnapshot` - Checkpoint information
- `Get-VMIntegrationService` - Integration Services status
- `Start-VM` and `Stop-VM` - Power operations
- `Checkpoint-VM` and `Restore-VMSnapshot` - Snapshot operations
- `New-VM`, `Set-VMProcessor`, `Set-VMMemory` - VM creation and modification
- `Copy-VMFile` and `Invoke-Command` - Guest operations

I decided on the following eight functions to meet the requirements:

**Information Gathering (Read-Only):**
1. `Get-VMSummary` - Quick overview of all VMs with IPs, state, and resources
2. `Get-VMDetails` - Comprehensive information about a specific VM

**Automation Functions:**
3. `Restore-LatestCheckpoint` - Revert VM to most recent checkpoint
4. `New-VMFullClone` - Create complete independent copy of VM
5. `Set-VMResources` - Adjust CPU count and memory allocation
6. `Remove-VMComplete` - Delete VM and all associated files
7. `Copy-FileToVM` - Copy files from host to running VM
8. `Invoke-VMCommand` - Execute PowerShell commands remotely on VMs

I also planned to include bonus helper functions for power operations (`Start-VMAutomated` and `Stop-VMAutomated`) to make the module more complete.

With this plan in place, I created a new file `HyperV-Automation.psm1` and began implementing the functions. I also decided to create a second version with an interactive menu interface (`HyperV-Automation-Menu.ps1`) that would be better suited for video demonstrations.

### Part 02 - Implementing information gathering functions

I started with the information gathering functions since they were read-only and would help me understand the HyperV object model without risk of modifying VMs.

For `Get-VMSummary`, I based my implementation on the pattern shown in Microsoft's `Get-VM` documentation:
```powershell
function Get-VMSummary {
    <#
    .SYNOPSIS
        Get a summary view of all VMs
    
    .PARAMETER VMName
        Optional. Filter to specific VM name(s). Supports wildcards.
    
    .EXAMPLE
        Get-VMSummary
        Get-VMSummary -VMName "web-*"
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$false)]
        [string]$VMName = "*"
    )

    try {
        $vms = Get-VM -Name $VMName -ErrorAction Stop

        $summary = foreach ($vm in $vms) {
            # Try to get IP addresses from network adapters
            $ipAddresses = @()
            try {
                $networkAdapters = Get-VMNetworkAdapter -VM $vm -ErrorAction SilentlyContinue
                foreach ($adapter in $networkAdapters) {
                    if ($adapter.IPAddresses) {
                        $ipAddresses += $adapter.IPAddresses | Where-Object { 
                            $_ -notmatch '^fe80:' 
                        }
                    }
                }
            } catch {
                # Silently continue if IP can't be retrieved
            }

            [PSCustomObject]@{
                Name        = $vm.Name
                State       = $vm.State
                Status      = $vm.Status
                IPAddress   = if ($ipAddresses) { $ipAddresses -join ", " } else { "Not Available" }
                Uptime      = if ($vm.Uptime) { $vm.Uptime.ToString() } else { "N/A" }
                CPUs        = $vm.ProcessorCount
                Memory_MB   = [math]::Round($vm.MemoryAssigned / 1MB, 0)
            }
        }

        return $summary | Format-Table -AutoSize
    }
    catch {
        Write-Error "Failed to retrieve VM summary: $_"
        return $null
    }
}
```

Key learning points from implementing this function:
- Using `Get-VMNetworkAdapter` to retrieve IP addresses from Integration Services
- Filtering out IPv6 link-local addresses (fe80::) for cleaner output
- Creating custom PSCustomObjects for formatted output
- Using `Format-Table -AutoSize` for readable table display
- Handling cases where IP information isn't available

For `Get-VMDetails`, I needed to gather information from multiple sources and present it in an organized way:
```powershell
function Get-VMDetails {
    <#
    .SYNOPSIS
        Get detailed information about a specific VM
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName
    )

    try {
        $vm = Get-VM -Name $VMName -ErrorAction Stop

        Write-Host "`n========================================" -ForegroundColor Cyan
        Write-Host "  VM Details: $VMName" -ForegroundColor Cyan
        Write-Host "========================================" -ForegroundColor Cyan

        # Basic VM Information
        Write-Host "`nBasic Information:" -ForegroundColor Yellow
        [PSCustomObject]@{
            Name            = $vm.Name
            State           = $vm.State
            Generation      = $vm.Generation
            Version         = $vm.Version
            Path            = $vm.Path
        } | Format-List

        # Hardware Configuration
        Write-Host "`nHardware Configuration:" -ForegroundColor Yellow
        [PSCustomObject]@{
            CPUCount        = $vm.ProcessorCount
            MemoryStartup   = "$([math]::Round($vm.MemoryStartup / 1GB, 2)) GB"
            MemoryAssigned  = "$([math]::Round($vm.MemoryAssigned / 1MB, 0)) MB"
            DynamicMemory   = $vm.DynamicMemoryEnabled
        } | Format-List

        # Network Configuration
        Write-Host "`nNetwork Configuration:" -ForegroundColor Yellow
        $networkAdapters = Get-VMNetworkAdapter -VM $vm
        foreach ($adapter in $networkAdapters) {
            [PSCustomObject]@{
                Name            = $adapter.Name
                SwitchName      = $adapter.SwitchName
                MACAddress      = $adapter.MacAddress
                IPAddresses     = ($adapter.IPAddresses -join ", ")
                Connected       = $adapter.Connected
            } | Format-List
        }

        # Disk Configuration
        Write-Host "`nDisk Configuration:" -ForegroundColor Yellow
        $hardDrives = Get-VMHardDiskDrive -VM $vm
        foreach ($disk in $hardDrives) {
            if ($disk.Path) {
                $vhdInfo = Get-VHD -Path $disk.Path -ErrorAction SilentlyContinue
                if ($vhdInfo) {
                    [PSCustomObject]@{
                        ControllerType  = $disk.ControllerType
                        Path            = $disk.Path
                        VHDType         = $vhdInfo.VhdType
                        CurrentSize     = "$([math]::Round($vhdInfo.FileSize / 1GB, 2)) GB"
                        MaxSize         = "$([math]::Round($vhdInfo.Size / 1GB, 2)) GB"
                    } | Format-List
                }
            }
        }

        # Checkpoints
        Write-Host "`nCheckpoints:" -ForegroundColor Yellow
        $checkpoints = Get-VMSnapshot -VM $vm -ErrorAction SilentlyContinue
        if ($checkpoints) {
            $checkpoints | Select-Object Name, CreationTime | Format-Table -AutoSize
        } else {
            Write-Host "  No checkpoints found" -ForegroundColor Gray
        }

        # Integration Services Status
        Write-Host "`nIntegration Services:" -ForegroundColor Yellow
        $integrationServices = Get-VMIntegrationService -VM $vm
        $integrationServices | Select-Object Name, Enabled, PrimaryStatusDescription | Format-Table -AutoSize

    }
    catch {
        Write-Error "Failed to retrieve VM details: $_"
    }
}
```

This function demonstrated several important concepts:
- Gathering information from multiple cmdlets (`Get-VM`, `Get-VMNetworkAdapter`, `Get-VMHardDiskDrive`, `Get-VHD`, `Get-VMSnapshot`, `Get-VMIntegrationService`)
- Using `Format-List` for detailed information display
- Converting bytes to GB/MB for human-readable output
- Handling cases where optional information (like checkpoints) may not exist
- Using colored output for better visual organization

### Part 03 - Implementing checkpoint operations

Moving on to automation functions, I implemented checkpoint (snapshot) operations. In HyperV terminology, "checkpoints" are equivalent to VMware's "snapshots."

The checkpoint restore function needed to handle the current snapshot reference properly:
```powershell
function Restore-LatestCheckpoint {
    <#
    .SYNOPSIS
        Restore the latest checkpoint of a VM
    
    .PARAMETER VMName
        Name of the VM to restore
    
    .PARAMETER Confirm
        Prompt for confirmation before restoring
    
    .EXAMPLE
        Restore-LatestCheckpoint -VMName "web-01"
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName,

        [Parameter(Mandatory=$false)]
        [bool]$Confirm = $true
    )

    try {
        $vm = Get-VM -Name $VMName -ErrorAction Stop
        $latestCheckpoint = Get-VMSnapshot -VM $vm | Sort-Object CreationTime -Descending | Select-Object -First 1

        if (-not $latestCheckpoint) {
            Write-Warning "No checkpoints found for VM: $VMName"
            return
        }

        Write-Host "`nLatest Checkpoint:" -ForegroundColor Cyan
        Write-Host "  Name:         $($latestCheckpoint.Name)" -ForegroundColor Yellow
        Write-Host "  Created:      $($latestCheckpoint.CreationTime)" -ForegroundColor Yellow

        if ($Confirm) {
            $response = Read-Host "`nAre you sure you want to restore this checkpoint? (Y/N)"
            if ($response -ne 'Y' -and $response -ne 'y') {
                Write-Host "Restore cancelled" -ForegroundColor Gray
                return
            }
        }

        Write-Host "`nRestoring checkpoint..." -ForegroundColor Yellow
        Restore-VMSnapshot -VMSnapshot $latestCheckpoint -Confirm:$false
        Write-Host "Checkpoint restored successfully!" -ForegroundColor Green

    }
    catch {
        Write-Error "Failed to restore checkpoint: $_"
    }
}
```

Key implementation details:
- Using `Get-VMSnapshot` to retrieve all checkpoints
- Sorting by `CreationTime -Descending` to get the most recent
- Displaying checkpoint information before prompting for confirmation
- Using `Restore-VMSnapshot` cmdlet for the actual restore operation
- Implementing a confirmation prompt since restoring can cause data loss
- The VM automatically powers off during checkpoint restoration

### Part 04 - Implementing VM cloning

VM cloning proved to be one of the more complex functions to implement. My initial approach used `Export-VM` and `Import-VM`, but this encountered permission errors even when running as administrator.

Initial implementation (which had issues):
```powershell
# INITIAL APPROACH - Had permission problems
function New-VMFullClone {
    # ... parameters ...
    
    $exportPath = Join-Path $DestinationPath "temp_export"
    Export-VM -Name $SourceVMName -Path $exportPath  # Failed with access denied
    
    $vmConfig = Get-ChildItem -Path $exportPath -Recurse -Filter "*.vmcx" | Select-Object -First 1
    Import-VM -Path $vmConfig.FullName -Copy -VhdDestinationPath $DestinationPath -GenerateNewId
    
    # ... rename and cleanup ...
}
```

After troubleshooting, I realized that `Export-VM` has complex permission requirements. I redesigned the function to use a simpler, more reliable approach - directly copying the VHD file:
```powershell
function New-VMFullClone {
    <#
    .SYNOPSIS
        Create a full clone of a VM
    
    .DESCRIPTION
        Creates a complete independent copy of a VM by copying its VHD
        and creating a new VM with the copied disk.
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$SourceVMName,

        [Parameter(Mandatory=$true)]
        [string]$NewVMName,

        [Parameter(Mandatory=$true)]
        [string]$DestinationPath
    )

    try {
        $sourceVM = Get-VM -Name $SourceVMName -ErrorAction Stop
        
        Write-Host "`nChecking VM state..." -ForegroundColor Cyan
        
        # Ensure VM is completely off
        if ($sourceVM.State -ne 'Off') {
            Write-Host "VM must be powered off. Stopping now..." -ForegroundColor Yellow
            Stop-VM -Name $SourceVMName -Force -TurnOff
            Start-Sleep -Seconds 5
            $sourceVM = Get-VM -Name $SourceVMName
        }
        
        Write-Host "VM is off. Proceeding with clone..." -ForegroundColor Green
        
        # Create destination directory
        if (-not (Test-Path $DestinationPath)) {
            Write-Host "Creating directory: $DestinationPath" -ForegroundColor Yellow
            New-Item -ItemType Directory -Path $DestinationPath -Force | Out-Null
        }
        
        # Get source disk and copy it
        $sourceDisks = Get-VMHardDiskDrive -VMName $SourceVMName
        if (-not $sourceDisks) {
            Write-Host "ERROR: No disks found on source VM" -ForegroundColor Red
            return
        }
        
        $sourceDisk = $sourceDisks[0].Path
        $newDiskName = "$NewVMName.vhdx"
        $newDiskPath = Join-Path $DestinationPath $newDiskName
        
        Write-Host "Copying disk (this may take several minutes)..." -ForegroundColor Cyan
        Copy-Item -Path $sourceDisk -Destination $newDiskPath -Force
        
        Write-Host "Creating new VM..." -ForegroundColor Cyan
        
        # Create new VM with copied disk
        $newVM = New-VM -Name $NewVMName `
                        -MemoryStartupBytes $sourceVM.MemoryStartup `
                        -Generation $sourceVM.Generation `
                        -VHDPath $newDiskPath `
                        -SwitchName (Get-VMNetworkAdapter -VMName $SourceVMName)[0].SwitchName
        
        # Match CPU count from source
        Set-VMProcessor -VMName $NewVMName -Count $sourceVM.ProcessorCount
        
        # Disable secure boot if Generation 2 (needed for many Linux VMs)
        if ($sourceVM.Generation -eq 2) {
            Set-VMFirmware -VMName $NewVMName -EnableSecureBoot Off
        }
        
        Write-Host "`nClone created successfully!" -ForegroundColor Green
        Write-Host "  Name: $NewVMName" -ForegroundColor Cyan
        Write-Host "  Disk: $newDiskPath" -ForegroundColor Cyan

    } catch {
        Write-Host "`nERROR during clone operation:" -ForegroundColor Red
        Write-Host $_.Exception.Message -ForegroundColor Yellow
    }
}
```

This revised approach was much more reliable because:
- Simple file copy operations don't have the complex permissions of Export-VM
- Creating a new VM from an existing VHD is straightforward
- The process is faster than export/import
- Error handling is simpler and clearer

Key learnings from this implementation:
- VMs must be completely powered off for disk copying
- Using `Copy-Item` for VHD duplication
- `New-VM` can create a VM from an existing VHD using the `-VHDPath` parameter
- Matching source VM settings (memory, CPU, generation) to the clone
- Generation 2 VMs often need Secure Boot disabled for compatibility

### Part 05 - Implementing resource management

Resource management required understanding how to safely modify VM configurations. HyperV requires VMs to be powered off for CPU and memory changes.
```powershell
function Set-VMResources {
    <#
    .SYNOPSIS
        Adjust CPU and Memory resources for a VM
    
    .DESCRIPTION
        Modifies the CPU count and/or memory allocation for a VM.
        VM must be powered off to change these settings.
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName,

        [Parameter(Mandatory=$false)]
        [int]$CPUCount,

        [Parameter(Mandatory=$false)]
        [int]$MemoryGB
    )

    try {
        $vm = Get-VM -Name $VMName -ErrorAction Stop
        $wasRunning = ($vm.State -eq 'Running')

        # VM must be off to change resources
        if ($vm.State -ne 'Off') {
            Write-Host "VM must be powered off to change resources. Stopping VM..." -ForegroundColor Yellow
            Stop-VM -VM $vm -Force
            Start-Sleep -Seconds 3
        }

        Write-Host "`nCurrent Configuration:" -ForegroundColor Cyan
        Write-Host "  CPUs: $($vm.ProcessorCount)" -ForegroundColor Gray
        Write-Host "  Memory: $([math]::Round($vm.MemoryStartup / 1GB, 2)) GB" -ForegroundColor Gray

        $changed = $false

        if ($CPUCount) {
            Write-Host "`nChanging CPU count to: $CPUCount" -ForegroundColor Yellow
            Set-VMProcessor -VMName $VMName -Count $CPUCount
            $changed = $true
        }

        if ($MemoryGB) {
            Write-Host "Changing memory to: $MemoryGB GB" -ForegroundColor Yellow
            Set-VMMemory -VMName $VMName -StartupBytes ($MemoryGB * 1GB)
            $changed = $true
        }

        if ($changed) {
            $vm = Get-VM -Name $VMName

            Write-Host "`nResources updated successfully!" -ForegroundColor Green
            Write-Host "`nNew Configuration:" -ForegroundColor Cyan
            Write-Host "  CPUs: $($vm.ProcessorCount)" -ForegroundColor Gray
            Write-Host "  Memory: $([math]::Round($vm.MemoryStartup / 1GB, 2)) GB" -ForegroundColor Gray

            # Optionally restart if it was running
            if ($wasRunning) {
                $response = Read-Host "`nVM was running. Start it again? (Y/N)"
                if ($response -eq 'Y' -or $response -eq 'y') {
                    Start-VM -Name $VMName
                    Write-Host "VM restarted" -ForegroundColor Green
                }
            }
        } else {
            Write-Warning "No changes specified. Use -CPUCount or -MemoryGB parameters."
        }

    }
    catch {
        Write-Error "Failed to adjust VM resources: $_"
    }
}
```

Important implementation details:
- Storing the original power state to optionally restore it later
- Using `Set-VMProcessor` for CPU changes
- Converting GB to bytes for `Set-VMMemory` (MemoryGB * 1GB)
- Displaying before and after configurations for user confirmation
- Prompting to restart the VM if it was previously running

For VM deletion, I implemented comprehensive safety measures:
```powershell
function Remove-VMComplete {
    <#
    .SYNOPSIS
        Delete a VM and all its files from disk
    
    .DESCRIPTION
        Removes a VM and optionally deletes all associated files including VHDs.
        This is a destructive operation with confirmation prompts.
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName,

        [Parameter(Mandatory=$false)]
        [bool]$DeleteFiles = $true,

        [Parameter(Mandatory=$false)]
        [switch]$Force
    )

    try {
        $vm = Get-VM -Name $VMName -ErrorAction Stop

        # Get paths before deletion
        $vmPath = $vm.Path
        $vmDisks = Get-VMHardDiskDrive -VM $vm | Select-Object -ExpandProperty Path

        Write-Host "`nVM to be deleted:" -ForegroundColor Red
        Write-Host "  Name: $VMName" -ForegroundColor Yellow
        Write-Host "  Path: $vmPath" -ForegroundColor Yellow
        Write-Host "  State: $($vm.State)" -ForegroundColor Yellow
        
        if ($vmDisks) {
            Write-Host "`n  Disk(s):" -ForegroundColor Yellow
            foreach ($disk in $vmDisks) {
                Write-Host "    - $disk" -ForegroundColor Gray
            }
        }

        # Strong confirmation requirement
        if (-not $Force) {
            Write-Host "`nWARNING: This will permanently delete the VM" -ForegroundColor Red
            if ($DeleteFiles) {
                Write-Host "WARNING: All VM files including disks will be deleted!" -ForegroundColor Red
            }
            $response = Read-Host "`nAre you absolutely sure? Type 'DELETE' to confirm"
            if ($response -ne 'DELETE') {
                Write-Host "Deletion cancelled" -ForegroundColor Gray
                return
            }
        }

        # Stop VM if running
        if ($vm.State -ne 'Off') {
            Write-Host "`nStopping VM..." -ForegroundColor Yellow
            Stop-VM -VM $vm -Force -TurnOff
            Start-Sleep -Seconds 2
        }

        # Remove VM
        Write-Host "Removing VM..." -ForegroundColor Yellow
        Remove-VM -Name $VMName -Force

        Write-Host "VM removed from HyperV" -ForegroundColor Green

        # Delete files if requested
        if ($DeleteFiles) {
            Write-Host "`nDeleting VM files..." -ForegroundColor Yellow
            
            foreach ($disk in $vmDisks) {
                if (Test-Path $disk) {
                    Write-Host "  Deleting disk: $disk" -ForegroundColor Gray
                    Remove-Item -Path $disk -Force
                }
            }

            if (Test-Path $vmPath) {
                Write-Host "  Deleting VM directory: $vmPath" -ForegroundColor Gray
                Remove-Item -Path $vmPath -Recurse -Force
            }

            Write-Host "All files deleted" -ForegroundColor Green
        }

        Write-Host "`nVM '$VMName' has been completely removed" -ForegroundColor Green

    }
    catch {
        Write-Error "Failed to delete VM: $_"
    }
}
```

Safety features included:
- Displaying all information about what will be deleted
- Requiring the user to type "DELETE" exactly (not just "yes")
- Separate handling of VM removal vs. file deletion
- Clear progress messages throughout the operation

### Part 06 - Implementing guest operations

Guest operations in HyperV require Integration Services to be enabled. I implemented two guest operations: file copying and remote command execution.

For file copying, I used the `Copy-VMFile` cmdlet:
```powershell
function Copy-FileToVM {
    <#
    .SYNOPSIS
        Copy a file from host to VM
    
    .DESCRIPTION
        Copies a file from the Hyper-V host to a running VM.
        Requires Integration Services (Guest Service Interface) to be enabled.
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName,

        [Parameter(Mandatory=$true)]
        [string]$SourcePath,

        [Parameter(Mandatory=$true)]
        [string]$DestinationPath
    )

    try {
        if (-not (Test-Path $SourcePath)) {
            Write-Error "Source file not found: $SourcePath"
            return
        }

        $vm = Get-VM -Name $VMName -ErrorAction Stop

        if ($vm.State -ne 'Running') {
            Write-Error "VM must be running to copy files. Current state: $($vm.State)"
            return
        }

        # Check and enable Guest Service Interface if needed
        $guestService = Get-VMIntegrationService -VMName $VMName -Name "Guest Service Interface"
        if (-not $guestService.Enabled) {
            Write-Warning "Guest Service Interface is not enabled. Enabling now..."
            Enable-VMIntegrationService -VMName $VMName -Name "Guest Service Interface"
            Start-Sleep -Seconds 2
        }

        Write-Host "Copying file to VM..." -ForegroundColor Yellow
        Write-Host "  Source: $SourcePath" -ForegroundColor Gray
        Write-Host "  Destination: $DestinationPath" -ForegroundColor Gray

        Copy-VMFile -VMName $VMName `
                    -SourcePath $SourcePath `
                    -DestinationPath $DestinationPath `
                    -FileSource Host `
                    -CreateFullPath

        Write-Host "File copied successfully!" -ForegroundColor Green

    }
    catch {
        Write-Error "Failed to copy file to VM: $_"
    }
}
```

Key requirements and learnings:
- VM must be in Running state
- Guest Service Interface integration service must be enabled
- The function automatically enables it if needed
- `CreateFullPath` parameter creates destination directories if they don't exist
- Works with both Windows and Linux guests (if Integration Services installed)

For remote command execution, I used PowerShell Direct (Invoke-Command with -VMName):
```powershell
function Invoke-VMCommand {
    <#
    .SYNOPSIS
        Execute a command on a VM
    
    .DESCRIPTION
        Executes a PowerShell command or script on a Windows VM using PowerShell Direct.
        Requires Windows guest OS and valid credentials.
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName,

        [Parameter(Mandatory=$true)]
        [ScriptBlock]$ScriptBlock,

        [Parameter(Mandatory=$false)]
        [PSCredential]$Credential
    )

    try {
        $vm = Get-VM -Name $VMName -ErrorAction Stop

        if ($vm.State -ne 'Running') {
            Write-Error "VM must be running to execute commands. Current state: $($vm.State)"
            return
        }

        if (-not $Credential) {
            Write-Host "Enter credentials for VM: $VMName" -ForegroundColor Cyan
            $Credential = Get-Credential
        }

        Write-Host "`nExecuting command on VM: $VMName" -ForegroundColor Yellow

        $result = Invoke-Command -VMName $VMName -Credential $Credential -ScriptBlock $ScriptBlock

        Write-Host "`nCommand executed successfully!" -ForegroundColor Green
        Write-Host "`nOutput:" -ForegroundColor Cyan
        return $result

    }
    catch {
        Write-Error "Failed to execute command on VM: $_"
    }
}
```

Important notes about PowerShell Direct:
- Only works with Windows guest VMs
- VM must be running
- Requires valid credentials for the guest OS
- Uses `Invoke-Command` with `-VMName` parameter (instead of `-ComputerName`)
- Does not require network connectivity - works through VM bus
- Simpler than SSH for Windows VMs

### Part 07 - Creating the interactive menu interface

With all the core functions implemented as a PowerShell module, I created a second version with an interactive menu interface. This would be more suitable for demonstrations and easier to use for those unfamiliar with PowerShell commands.

The menu system consisted of several components:
```powershell
function Show-Menu {
    Clear-Host
    Write-Host ""
    Write-Host "==========================================" -ForegroundColor Magenta
    Write-Host "  HyperV Automation Menu" -ForegroundColor Magenta
    Write-Host "  SYS-350 Milestone 7.2" -ForegroundColor Magenta
    Write-Host "==========================================" -ForegroundColor Magenta
    Write-Host ""
    Write-Host "INFORMATION GATHERING (Read-Only)" -ForegroundColor Cyan
    Write-Host "  1. Get VM Summary (All VMs)" -ForegroundColor White
    Write-Host "  2. Get VM Details (Specific VM)" -ForegroundColor White
    Write-Host ""
    Write-Host "VM OPERATIONS" -ForegroundColor Cyan
    Write-Host "  3. Restore Latest Checkpoint" -ForegroundColor White
    Write-Host "  4. Create Full Clone" -ForegroundColor White
    Write-Host "  5. Adjust VM Resources (CPU/Memory)" -ForegroundColor White
    Write-Host "  6. Delete VM Completely" -ForegroundColor White
    Write-Host ""
    Write-Host "GUEST OPERATIONS" -ForegroundColor Cyan
    Write-Host "  7. Copy File to VM" -ForegroundColor White
    Write-Host "  8. Execute Command on VM" -ForegroundColor White
    Write-Host ""
    Write-Host "BONUS FUNCTIONS" -ForegroundColor Cyan
    Write-Host "  9. Start VM" -ForegroundColor White
    Write-Host " 10. Stop VM" -ForegroundColor White
    Write-Host ""
    Write-Host "  0. Exit" -ForegroundColor Yellow
    Write-Host ""
    Write-Host "==========================================" -ForegroundColor Magenta
    Write-Host ""
}
```

For each menu option, I created wrapper functions that handled parameter collection:
```powershell
function Menu-GetVMDetails {
    Write-Host "`n=== Get VM Details ===" -ForegroundColor Cyan
    
    # Show available VMs first
    Write-Host "`nAvailable VMs:" -ForegroundColor Gray
    Get-VM | Format-Table Name, State -AutoSize
    
    $vmName = Read-Host "`nEnter VM name"
    
    if ([string]::IsNullOrWhiteSpace($vmName)) {
        Write-Host "No VM name provided" -ForegroundColor Red
        return
    }
    
    Get-VMDetails -VMName $vmName
}

function Menu-CloneVM {
    Write-Host "`n=== Create Full Clone ===" -ForegroundColor Cyan
    
    # Show available VMs
    Write-Host "`nAvailable VMs:" -ForegroundColor Gray
    Get-VM | Format-Table Name, State -AutoSize
    
    $sourceVM = Read-Host "`nSource VM name"
    if ([string]::IsNullOrWhiteSpace($sourceVM)) {
        Write-Host "No source VM provided" -ForegroundColor Red
        return
    }
    
    $newName = Read-Host "New VM name"
    if ([string]::IsNullOrWhiteSpace($newName)) {
        Write-Host "No new name provided" -ForegroundColor Red
        return
    }
    
    $destPath = Read-Host "Destination path (e.g., C:\VMs\$newName)"
    if ([string]::IsNullOrWhiteSpace($destPath)) {
        $destPath = "C:\VMs\$newName"
        Write-Host "Using default: $destPath" -ForegroundColor Yellow
    }
    
    New-VMFullClone -SourceVMName $sourceVM -NewVMName $newName -DestinationPath $destPath
}
```

The main loop handled menu selection and called the appropriate functions:
```powershell
function Start-HyperVAutomation {
    Write-Host ""
    Write-Host "==========================================" -ForegroundColor Green
    Write-Host "  HyperV Automation Script Started" -ForegroundColor Green
    Write-Host "==========================================" -ForegroundColor Green
    Write-Host ""
    
    do {
        Show-Menu
        $choice = Read-Host "Select an option (0-10)"
        
        switch ($choice) {
            '1' { Menu-GetVMSummary }
            '2' { Menu-GetVMDetails }
            '3' { Menu-RestoreCheckpoint }
            '4' { Menu-CloneVM }
            '5' { Menu-SetResources }
            '6' { Menu-DeleteVM }
            '7' { Menu-CopyFile }
            '8' { Menu-ExecuteCommand }
            '9' { Menu-StartVM }
            '10' { Menu-StopVM }
            '0' { 
                Write-Host "Exiting..." -ForegroundColor Yellow
                break
            }
            default {
                Write-Host "Invalid selection. Please choose 0-10" -ForegroundColor Red
            }
        }
        
        if ($choice -ne '0') {
            Read-Host "Press Enter to return to menu"
        }
        
    } while ($choice -ne '0')
}

# Start the script
Start-HyperVAutomation
```

Advantages of the menu interface:
- More user-friendly for demonstrations
- Shows available VMs before prompting for names
- Guides users through parameter entry
- Professional appearance with organized categories
- Easy to navigate during video recording
- Reduces typing errors during demonstrations

### Part 08 - Testing and refinement

After implementing all functions, I conducted thorough testing to ensure reliability:

**Testing Get-VMSummary:**
- Tested with no VMs (handled gracefully)
- Tested with wildcards (`web-*`)
- Verified IP address retrieval with Integration Services enabled
- Tested with VMs in different states (Running, Off, Saved)

**Testing Get-VMDetails:**
- Verified all sections displayed correctly
- Tested with Generation 1 and Generation 2 VMs
- Checked handling of VMs without checkpoints
- Verified disk information for both Fixed and Dynamic VHDs

**Testing Restore-LatestCheckpoint:**
- Created test checkpoints to verify selection of latest
- Tested confirmation prompt behavior
- Verified VM power state after restoration
- Tested with VMs that had no checkpoints

**Testing New-VMFullClone:**
- Initially encountered Export-VM permission errors
- Redesigned to use direct disk copy method
- Tested with VMs of various sizes (10GB, 20GB, 40GB)
- Verified cloned VMs could boot and function independently
- Tested with both Windows and Linux VMs

**Testing Set-VMResources:**
- Verified automatic power-off of running VMs
- Tested CPU count changes (1, 2, 4, 8 CPUs)
- Tested memory changes (2GB, 4GB, 8GB)
- Verified optional restart prompt worked correctly

**Testing Remove-VMComplete:**
- Tested confirmation prompt (rejected non-DELETE responses)
- Verified VM and file deletion worked correctly
- Tested with VMs in different states
- Verified cleanup of all associated files

**Testing Copy-FileToVM:**
- Verified automatic enabling of Guest Service Interface
- Tested with Windows guests (successful)
- Tested with Linux guests (successful when Integration Services installed)
- Tested `CreateFullPath` parameter with non-existent directories

**Testing Invoke-VMCommand:**
- Tested simple commands (hostname, Get-Date)
- Tested complex commands (Get-Process, Test-NetConnection)
- Verified it only works with Windows guests
- Tested credential handling and error messages

**Comparison with VMware/pyvmomi approach:**

During development, I noticed several key differences between the HyperV/PowerShell and VMware/pyvmomi approaches:

| Aspect | HyperV/PowerShell | VMware/pyvmomi |
|--------|-------------------|----------------|
| Language | PowerShell (Microsoft) | Python (Platform agnostic) |
| Learning Curve | Moderate (Verb-Noun cmdlets) | Steep (Object model, API) |
| Boilerplate Code | Minimal | Significant |
| Documentation | Excellent (Get-Help built-in) | Variable quality |
| Management Server | Direct or SCVMM | Requires vCenter |
| Guest Operations | PowerShell Direct (Windows only) | VMware Tools (cross-platform) |
| Cloning | Simpler (copy VHD + New-VM) | Complex (Export/Import) |
| Error Handling | Try-Catch standard | Try-Except with vSphere errors |

**PowerShell advantages:**
- Less code to accomplish tasks
- Built-in help system (`Get-Help`)
- Native Windows integration
- Cmdlet discovery with `Get-Command`
- Pipeline operations

**pyvmomi advantages:**
- Cross-platform (Linux, Windows, Mac)
- Better for large-scale automation
- More powerful for complex scenarios
- Platform-independent

**Challenges encountered and solutions:**

1. **Clone function permissions:** Initially used Export-VM which had permission issues. Solved by switching to direct VHD copy method.

2. **Integration Services:** Learned that guest operations require Integration Services. Added automatic detection and enabling.

3. **PowerShell Direct limitations:** Discovered it only works with Windows guests. Documented this limitation clearly.

4. **Script block parameters:** Had issues passing variables to remote script blocks. Used `[ScriptBlock]::Create()` with embedded values.

5. **Menu interface complexity:** Balancing user-friendliness with code maintainability. Solved by creating modular menu wrapper functions.

## Deliverables

My submission for this lab includes:

- **HyperV-Automation.psm1** - PowerShell module with all 8 functions plus bonus helpers
- **HyperV-Automation-Menu.ps1** - Interactive menu-driven version for demonstrations
- **Documentation** - Complete usage guides, troubleshooting tips, and comparison analysis
- **Video demonstration** - Recording showing all 8 functions in action
- **Tech journal entry** - This comprehensive documentation of the development process

The complete package demonstrates professional PowerShell development skills, HyperV automation capabilities, and understanding of virtualization management concepts across different platforms.

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>