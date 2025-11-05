# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Creating an Ubuntu VM

I started this lab by downloading an ubuntu .iso file, and creating a new VM, once again ensuring to disable secure boot. After launching the VM, I ran through the install process. After getting into my VM, I ran the [following script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) to prepare my VM for cloning. I then powered off my VM, and took a snapshot by navigating to `ubuntu-isaiah > Manage > New Checkpoint`

<img width="1157" height="642" alt="image" src="https://github.com/user-attachments/assets/54957655-d365-4409-a7a0-250da06a78dc" />

Next I tested reverting a snapshot by creating a file on `ubuntu-isaiah`, and reverting my snapshot to confirm the created file was gone. After this, I navigated to `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks` to find the virtual hard disk for `ubuntu-isaiah`. I right clicked it, and selected properties and took a screenshot for my first deliverable:

<img width="890" height="669" alt="image" src="https://github.com/user-attachments/assets/ddae219c-9fba-4315-a6dc-30433e6851da" />

### Part 02 - Creating a child disk

For this next part I went to create a child disk. In order to do so, I navigated to `Hyper-V Manager > New > Hard Disk`. Here I navigated through the wizard, ensuring to select a differencing disk, and setting the selected parent disk to my `ubuntu-isaiah` .vhdx file. I then created a new VM, navigating through the wizard ensuring to create a second generation VM, and using my newly created difference disk as the existing virtual hard disk. After creating the VM, I turned off secure boot, and started the VM. I then took a screenshot of my VM running, with my difference disk properties for my second deliverable:

<img width="979" height="775" alt="image" src="https://github.com/user-attachments/assets/39edba79-2564-4d61-a6df-d77a14864846" />

### Part 03 - Automation in Hyper-V

For this next part, I had four deliverables to complete through Powershell. One for stopping `sonofubuntu`, one for creating a checkpoint of it, another one for shutting it off, and a final one for swapping the attatched network. To do so I took videos of myself running the following commands:

```powershell
# Deliverable 3: Stop VM
Stop-VM -Name "sonofubuntu"

# Deliverable 4: Create checkpoint
Checkpoint-VM -Name "sonofubuntu" -SnapshotName "snapshot1"

# Deliverable 5: Start VM
Start-VM -Name "sonofubuntu"

# Deliverable 6: Switch network
Get-VMSwitch  # See available switches
Connect-VMNetworkAdapter -VMName "sonofubuntu" -SwitchName "INTERNAL-LAN"
```

Deliverable 03: 

![deliverable3](https://github.com/user-attachments/assets/15046ca1-d5da-473d-b9f1-3f0d26768cae)

Deliverable 04: 

![deliverable4](https://github.com/user-attachments/assets/4fc306d5-c5e1-4268-9ee8-33a792808d1b)

Deliverable 05: 

![deliverable5](https://github.com/user-attachments/assets/49243ac3-a918-4a87-bd0a-91d75936d37c)

Deliverable 06: 

![deliverable6](https://github.com/user-attachments/assets/6cc18b93-f531-4ac2-b8af-e9ba5dadccbb)

Moving on, I downloaded a Rocky Linux .iso file, and created a new VM from it. I ran through the installer, opting to create a standard account. After this I created another difference desk of that VM. Next I created a PowerShell script to automate the process of creating linked clones, ran the script, and took a video for my final deliverable: 



