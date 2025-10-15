# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the milestone](#completing-the-milestone)
  - [Part 01 - Extending the VM management program](#part-01---extending-the-vm-management-program)
  - [Part 02 - Implementing power management operations](#part-02---implementing-power-management-operations)
  - [Part 03 - Implementing snapshot operations](#part-03---implementing-snapshot-operations)
  - [Part 04 - Implementing VM configuration changes](#part-04---implementing-vm-configuration-changes)
  - [Part 05 - Implementing VM deletion](#part-05---implementing-vm-deletion)
  - [Part 06 - Testing and validation](#part-06---testing-and-validation)

## Overview
In this milestone, I extended my Milestone 4.1 vCenter VM Manager program to perform actions on virtual machines rather than just reading information. The project focused on implementing six distinct actions that could be performed on filtered sets of VMs: power management (on/off), snapshot creation and restoration, resource modification (CPU/Memory), network changes, and VM deletion. I built upon the foundation from Milestone 4.1 by adding an actions submenu that allows users to filter VMs by name and then perform batch operations on the filtered results. The implementation continued to leverage code patterns from the pyvmomi-community-samples repository to ensure proper API usage and error handling.

## Objectives
- Extend existing Milestone 4.1 program with action capabilities
- Implement power management operations (power on/off VMs)
- Create snapshot functionality for filtered VMs
- Implement snapshot restoration to revert VMs to latest snapshot
- Develop resource modification capability (CPU and memory changes)
- Add network adapter reconfiguration functionality
- Implement VM deletion with proper safety confirmations
- Create helper methods for task waiting and network searching
- Build actions submenu system for filtered VM operations
- Test all six actions against various VM configurations
- Document code with citations to community sample sources

## Completing the milestone

### Part 01 - Extending the VM management program

I started this milestone by opening my existing Milestone 4.1 program in Visual Studio Code. Rather than creating an entirely new program, I would be extending the existing `vcenter_vm_manager.py` file with new action methods.

First, I reviewed the assignment requirements to understand what actions I needed to implement. The assignment required six actions total, where paired operations like power on/off counted as a single action. I decided on the following six actions:

1. Power On/Off (paired operation)
2. Create Snapshot
3. Revert to Latest Snapshot
4. Change CPU/Memory (paired operation)
5. Change Network
6. Delete VM

Before adding new code, I opened the pyvmomi-community-samples repository to identify which samples would be most useful. I reviewed several sample scripts including:

- `vm_power_on.py` - For power operations
- `snapshot_operations.py` - For snapshot management
- `create_snapshot.py` - For snapshot creation
- `destroy_vm.py` - For VM deletion and power off patterns
- `change_vm_cd_backend.py` - For ReconfigVM_Task patterns
- `change_vm_nic_state.py` and `add_nic_to_vm.py` - For network changes

With these references available, I began planning the structure of my additions. I would need:

- Six action methods (some containing paired operations)
- Helper methods for task waiting and network searching
- An actions submenu system
- Modifications to the main menu to support the new workflow

### Part 02 - Implementing power management operations

I started implementing actions by adding power management functionality, as this would be the most straightforward and would help me understand the pattern for other actions.

First, I added the `power_on_vms()` method based on the `vm_power_on.py` community sample:

```python
def power_on_vms(self, vms):
    """
    Action 1: Power on VMs from filtered list
    Based on: vm_power_on.py (line 35)
    """
    if not vms:
        print("No VMs to power on")
        return
        
    print(f"\nAttempting to power on {len(vms)} VM(s)...")
    
    for vm in vms:
        try:
            if vm.runtime.powerState == "poweredOn":
                print(f"  {vm.name} is already powered on")
            else:
                print(f"  Powering on {vm.name}...")
                task = vm.PowerOn()
                self.wait_for_task(task)
                print(f"  {vm.name} powered on successfully")
        except Exception as e:
            print(f"  Error powering on {vm.name}: {e}")
```

The key elements I learned from the community sample were:
- Using `vm.PowerOn()` to initiate the power on task
- Checking `vm.runtime.powerState` before attempting to power on
- Using a task waiting mechanism to ensure operations complete

Next, I implemented `power_off_vms()` based on the `destroy_vm.py` sample, which demonstrated the `PowerOffVM_Task()` method:

```python
def power_off_vms(self, vms):
    """
    Action 1 (continued): Power off VMs from filtered list
    Based on: destroy_vm.py (line 52)
    """
    if not vms:
        print("No VMs to power off")
        return
        
    print(f"\nAttempting to power off {len(vms)} VM(s)...")
    
    for vm in vms:
        try:
            if vm.runtime.powerState == "poweredOff":
                print(f"  {vm.name} is already powered off")
            else:
                print(f"  Powering off {vm.name}...")
                task = vm.PowerOffVM_Task()
                self.wait_for_task(task)
                print(f"  {vm.name} powered off successfully")
        except Exception as e:
            print(f"  Error powering off {vm.name}: {e}")
```

I noticed that both operations required a `wait_for_task()` helper method, so I implemented that as well:

```python
def wait_for_task(self, task):
    """
    Wait for a vCenter task to complete
    Based on: snapshot_operations.py (WaitForTask pattern)
    """
    while task.info.state not in ['success', 'error']:
        pass
        
    if task.info.state == 'error':
        raise Exception(task.info.error.msg)
```

This helper method polls the task state until it reaches either success or error, then raises an exception if the task failed.

<img src="placeholder-power-operations-code.png" alt="Screenshot showing power operation methods in VS Code" />

### Part 03 - Implementing snapshot operations

With power operations working, I moved on to snapshot functionality. I reviewed both `create_snapshot.py` and `snapshot_operations.py` to understand the snapshot API.

I implemented `create_snapshot()` to allow users to create named snapshots of filtered VMs:

```python
def create_snapshot(self, vms):
    """
    Action 2: Create snapshots for filtered VMs
    Based on: create_snapshot.py (lines 35-36) and snapshot_operations.py (lines 90-95)
    """
    if not vms:
        print("No VMs to snapshot")
        return
        
    snap_name = input("Enter snapshot name: ").strip()
    if not snap_name:
        print("Snapshot name cannot be empty")
        return
        
    snap_desc = input("Enter snapshot description (optional): ").strip()
    
    print(f"\nCreating snapshot '{snap_name}' for {len(vms)} VM(s)...")
    
    for vm in vms:
        try:
            print(f"  Creating snapshot for {vm.name}...")
            task = vm.CreateSnapshot_Task(
                name=snap_name,
                description=snap_desc,
                memory=False,
                quiesce=False
            )
            self.wait_for_task(task)
            print(f"  Snapshot created for {vm.name}")
        except Exception as e:
            print(f"  Error creating snapshot for {vm.name}: {e}")
```

The key parameters I learned about were:
- `name` - The snapshot name
- `description` - Optional description
- `memory=False` - Don't include memory state (faster snapshots)
- `quiesce=False` - Don't quiesce the file system

Next, I implemented `revert_to_snapshot()` based on the revert pattern from `snapshot_operations.py`:

```python
def revert_to_snapshot(self, vms):
    """
    Action 3: Revert VMs to their latest snapshot
    Based on: snapshot_operations.py (lines 113-114)
    """
    if not vms:
        print("No VMs to revert")
        return
        
    confirm = input(f"Revert {len(vms)} VM(s) to latest snapshot? (yes/no): ")
    if confirm.lower() != 'yes':
        print("Operation cancelled")
        return
        
    print(f"\nReverting {len(vms)} VM(s) to latest snapshot...")
    
    for vm in vms:
        try:
            if vm.snapshot is None:
                print(f"  {vm.name} has no snapshots")
                continue
                
            current_snap = vm.snapshot.currentSnapshot
            print(f"  Reverting {vm.name}...")
            task = current_snap.RevertToSnapshot_Task()
            self.wait_for_task(task)
            print(f"  {vm.name} reverted successfully")
        except Exception as e:
            print(f"  Error reverting {vm.name}: {e}")
```

I added a confirmation prompt since reverting can cause data loss. The key learning here was using `vm.snapshot.currentSnapshot` to get the most recent snapshot reference.

<img src="placeholder-snapshot-operations-code.png" alt="Screenshot showing snapshot operation methods" />

### Part 04 - Implementing VM configuration changes

I moved on to implementing resource and network configuration changes. These operations required understanding the `ReconfigVM_Task()` pattern.

For resource changes (CPU and memory), I based my implementation on `change_vm_cd_backend.py`:

```python
def change_vm_resources(self, vms):
    """
    Action 4: Change CPU and/or Memory for VMs
    Based on: change_vm_cd_backend.py (lines 74-75, ReconfigVM_Task pattern)
    """
    if not vms:
        print("No VMs to reconfigure")
        return
        
    print("\nChange VM Resources")
    print("Leave blank to skip that resource")
    new_cpu = input("New CPU count: ").strip()
    new_memory = input("New Memory (GB): ").strip()
    
    if not new_cpu and not new_memory:
        print("No changes specified")
        return
        
    print(f"\nReconfiguring {len(vms)} VM(s)...")
    
    for vm in vms:
        try:
            if vm.runtime.powerState == "poweredOn":
                print(f"  {vm.name} must be powered off to change resources")
                continue
                
            spec = vim.vm.ConfigSpec()
            
            if new_cpu:
                spec.numCPUs = int(new_cpu)
            if new_memory:
                spec.memoryMB = int(float(new_memory) * 1024)
                
            print(f"  Reconfiguring {vm.name}...")
            task = vm.ReconfigVM_Task(spec=spec)
            self.wait_for_task(task)
            print(f"  {vm.name} reconfigured successfully")
        except Exception as e:
            print(f"  Error reconfiguring {vm.name}: {e}")
```

The important concepts here were:
- Creating a `vim.vm.ConfigSpec()` object
- Setting `spec.numCPUs` for CPU changes
- Converting GB to MB for `spec.memoryMB`
- VMs must be powered off for these changes

For network changes, I combined patterns from `add_nic_to_vm.py` and `change_vm_nic_state.py`:

```python
def change_vm_network(self, vms):
    """
    Action 5: Change the network for VMs
    Based on: add_nic_to_vm.py (lines 51-55) and change_vm_nic_state.py (lines 49-51, 65)
    """
    if not vms:
        print("No VMs to change network")
        return
        
    network_name = input("Enter new network/portgroup name: ").strip()
    if not network_name:
        print("Network name cannot be empty")
        return
        
    network = self.get_network(network_name)
    if not network:
        print(f"Network '{network_name}' not found")
        return
        
    print(f"\nChanging network to '{network_name}' for {len(vms)} VM(s)...")
    
    for vm in vms:
        try:
            nic_device = None
            for dev in vm.config.hardware.device:
                if isinstance(dev, vim.vm.device.VirtualEthernetCard):
                    nic_device = dev
                    break
                    
            if not nic_device:
                print(f"  {vm.name} has no network adapter")
                continue
                
            nic_spec = vim.vm.device.VirtualDeviceSpec()
            nic_spec.operation = vim.vm.device.VirtualDeviceSpec.Operation.edit
            nic_spec.device = nic_device
            nic_spec.device.backing = vim.vm.device.VirtualEthernetCard.NetworkBackingInfo()
            nic_spec.device.backing.deviceName = network_name
            
            spec = vim.vm.ConfigSpec()
            spec.deviceChange = [nic_spec]
            
            print(f"  Changing network for {vm.name}...")
            task = vm.ReconfigVM_Task(spec=spec)
            self.wait_for_task(task)
            print(f"  {vm.name} network changed successfully")
        except Exception as e:
            print(f"  Error changing network for {vm.name}: {e}")
```

This required finding the network adapter device and creating a new backing with the target network name.

I also needed to implement a `get_network()` helper method:

```python
def get_network(self, network_name):
    """
    Find a network by name
    Based on: getallvms.py CreateContainerView pattern (lines 45-51)
    """
    container = self.content.rootFolder
    view_type = [vim.Network]
    recursive = True
    
    container_view = self.content.viewManager.CreateContainerView(
        container, view_type, recursive
    )
    networks = container_view.view
    container_view.Destroy()
    
    for network in networks:
        if network.name == network_name:
            return network
    return None
```

<img src="placeholder-config-operations-code.png" alt="Screenshot showing configuration change methods" />

### Part 05 - Implementing VM deletion

The final action was VM deletion. This required careful implementation with safety checks, as deletion is permanent. I based this on `destroy_vm.py`:

```python
def delete_vms(self, vms):
    """
    Action 6: Delete VMs from disk
    Based on: destroy_vm.py (lines 52-59)
    """
    if not vms:
        print("No VMs to delete")
        return
        
    print("\n" + "="*70)
    print("WARNING: This will PERMANENTLY DELETE the following VMs:")
    for vm in vms:
        print(f"  - {vm.name}")
    print("="*70)
    
    confirm = input("Type 'DELETE' to confirm: ").strip()
    if confirm != 'DELETE':
        print("Operation cancelled")
        return
        
    print(f"\nDeleting {len(vms)} VM(s)...")
    
    for vm in vms:
        try:
            if vm.runtime.powerState == "poweredOn":
                print(f"  Powering off {vm.name}...")
                task = vm.PowerOffVM_Task()
                self.wait_for_task(task)
                
            print(f"  Deleting {vm.name}...")
            task = vm.Destroy_Task()
            self.wait_for_task(task)
            print(f"  {vm.name} deleted successfully")
        except Exception as e:
            print(f"  Error deleting {vm.name}: {e}")
```

Key safety features I included:
- Warning message listing all VMs to be deleted
- Requiring the user to type "DELETE" exactly
- Automatically powering off VMs before deletion
- Clear status messages throughout the process

With all six actions implemented, I needed to create the actions submenu system. I added two new menu methods:

```python
def show_actions_menu(self):
    """Display actions menu"""
    print("\n" + "="*70)
    print("VM ACTIONS MENU")
    print("="*70)
    print("1. Power On VMs")
    print("2. Power Off VMs")
    print("3. Create Snapshot")
    print("4. Revert to Latest Snapshot")
    print("5. Change CPU/Memory")
    print("6. Change Network")
    print("7. Delete VMs")
    print("8. Back to Main Menu")
    print("="*70)
    
def actions_submenu(self, vms):
    """Actions submenu for filtered VMs"""
    while True:
        self.show_actions_menu()
        choice = input("Enter choice (1-8): ").strip()
        
        if choice == '1':
            self.power_on_vms(vms)
        elif choice == '2':
            self.power_off_vms(vms)
        elif choice == '3':
            self.create_snapshot(vms)
        elif choice == '4':
            self.revert_to_snapshot(vms)
        elif choice == '5':
            self.change_vm_resources(vms)
        elif choice == '6':
            self.change_vm_network(vms)
        elif choice == '7':
            self.delete_vms(vms)
        elif choice == '8':
            break
        else:
            print("Invalid choice. Please enter 1-8.")
```

Finally, I modified the main menu and `run()` method to integrate the new actions submenu. I changed option 3 to "Search and Perform Actions" which would display filtered VMs and then enter the actions submenu.

<img src="placeholder-delete-and-menu-code.png" alt="Screenshot showing delete method and menu system" />

### Part 06 - Testing and validation

With all actions implemented, I needed to thoroughly test each one against different VM configurations and scenarios.

First, I tested the basic workflow - connecting and filtering VMs:

```bash
python3 vcenter_vm_manager.py
```

After entering my password and seeing the session information, I selected option 3 "Search and Perform Actions" and filtered for VMs containing "web":

<img src="placeholder-filter-and-actions-menu.png" alt="Screenshot showing filtered VMs and actions menu" />

**Testing Power Operations (Actions 1):**

I tested power on by selecting option 1 from the actions menu. The program correctly identified which VMs were already powered on and only attempted to power on those that were off:

<img src="placeholder-power-on-test.png" alt="Screenshot showing power on operation" />

I then tested power off with option 2, which successfully powered off the VMs I had just powered on:

<img src="placeholder-power-off-test.png" alt="Screenshot showing power off operation" />

**Testing Snapshot Operations (Actions 2-3):**

I created a snapshot using option 3, providing the name "test-milestone-52" when prompted:

<img src="placeholder-create-snapshot.png" alt="Screenshot showing snapshot creation" />

To test snapshot reversion, I first made a change to one of the VMs (changed its description), then used option 4 to revert. The VM was successfully restored to its snapshot state:

<img src="placeholder-revert-snapshot.png" alt="Screenshot showing snapshot revert" />

**Testing Resource Changes (Action 4):**

I tested changing CPU and memory by powering off a VM, then using option 5. I changed the CPU count from 1 to 2 and memory from 2GB to 4GB:

<img src="placeholder-change-resources.png" alt="Screenshot showing resource changes" />

I verified the changes by checking the VM properties in option 2 (List All VMs):

<img src="placeholder-verify-resources.png" alt="Screenshot showing updated VM r