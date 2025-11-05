# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the lab](#completing-the-lab)
  - [Part 01 - Creating an Ubuntu VM](#part-01---creating-an-ubuntu-vm)
  - [Part 02 - Creating a child disk](#part-02---creating-a-child-disk)
  - [Part 03 - Automation in Hyper-V](#part-03---automation-in-hyper-v)
- [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/23363267/SYS-350.Milestone.7.-.HyperV.-.Linked.Clones.and.Automation.pdf), I explored advanced Hyper-V disk management and automation techniques focused on virtual machine cloning and PowerShell scripting. The lab emphasized efficient virtual machine deployment through the use of differencing disks (also known as linked clones), which allow multiple virtual machines to share a common parent disk while maintaining individual changes. I created sealed base images of Ubuntu and Rocky Linux systems, generated child VMs using differencing disks, and developed PowerShell scripts to automate common Hyper-V management tasks including VM lifecycle operations and network configuration changes. This approach demonstrates enterprise-level virtualization practices for rapid deployment and resource optimization.

## Objectives
- Deploy and configure an Ubuntu virtual machine as a base image template
- Prepare VMs for cloning using system sealing scripts to remove unique identifiers
- Create and manage Hyper-V checkpoints (snapshots) for VM state preservation
- Understand virtual hard disk properties and disk space utilization
- Create differencing disks (linked clones) that reference parent virtual hard disks
- Deploy child VMs using differencing disk technology for efficient storage
- Automate VM management tasks using PowerShell cmdlets
- Perform VM lifecycle operations including start, stop, and checkpoint creation via PowerShell
- Modify VM network adapter configurations programmatically
- Develop PowerShell scripts for automated linked clone deployment
- Deploy Rocky Linux as an alternative base image for cloning
- Document the complete cloning workflow and automation processes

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

![deliverable7 (1)](https://github.com/user-attachments/assets/52de5ff6-3c2d-4651-bb15-4d4388e9635e)

## Deliverables

My submission for this lab can be viewed [here](https://docs.google.com/document/d/1qtjtTr0uNBxPniLC8zH7ms6JcxTGG2TCCEXVJlXOHo8/edit?usp=sharing).

#### Deliverable 01: Base Image Read-Only Configuration
**Hunt down the VHD file associated with your Ubuntu Base Image and give that file read only permissions.**

> Below is a screenshot of my Ubuntu base image virtual hard drive with read only attributes.
> 
> <img width="890" height="669" alt="image" src="https://github.com/user-attachments/assets/8846f11d-09bc-44d8-b520-1bf2fa3f4e73" />

#### Deliverable 02: Differencing Disk Verification
**Provide a screenshot that shows 'sonofubuntu' running as well as the very tiny difference disk attributes.**

> Below is a screenshot of my sonofubuntu VM running in the background with my difference disk properties.
> 
> <img width="979" height="775" alt="image" src="https://github.com/user-attachments/assets/0f071606-7b38-4309-ac2d-0699a555aa94" />

#### Deliverable 03: PowerShell VM Stop Command
**Screenshot of command to: stop sonofubuntu**

> Below is a .gif showing me running the command `Stop-VM -Name "sonofubuntu"` to stop my sonofubuntu VM.
> 
> <img width="1149" height="816" alt="image" src="https://github.com/user-attachments/assets/486eb2db-3630-463f-a57a-1d190e389499" />

#### Deliverable 04: PowerShell Checkpoint Creation
**Screenshot of command to: take a checkpoint of sonofubuntu called snapshot1**

> Below is a .gif of me running the `Checkpoint-VM -Name "sonofubuntu" -SnapshotName "snapshot1"` command to create a checkpoint.
> 
> <img width="1149" height="816" alt="image" src="https://github.com/user-attachments/assets/d85648f2-ce01-4357-bc15-0d58bdc45037" />

#### Deliverable 05: PowerShell VM Start Command
**Screenshot of command to: start sonofubuntu**

> Below is a .gif of me running the command `Start-VM -Name "sonofubuntu"` to start my sonofubuntu VM.
> 
> <img width="1149" height="816" alt="image" src="https://github.com/user-attachments/assets/5874c76e-484d-4d6e-9951-93a10bc79cd5" />

#### Deliverable 06: PowerShell Network Adapter Switch
**Screenshot of command to: switch sonofubuntu to another network**

> Below is a .gif of me running the command `Connect-VMNetworkAdapter -VMName "sonofubuntu" -SwitchName "INTERNAL-LAN"` to set my network adapter to my INTERNAL-LAN virtual switch.
> 
> <img width="1149" height="816" alt="image" src="https://github.com/user-attachments/assets/999a0abe-f906-4c94-b09d-588c1317b5a9" />

#### Deliverable 07: Automated Linked Clone Script
**Create a new Base VM using an OS that is not Ubuntu. Research & write a script to automate the creation of a Linked Clone of your new OS base image using Powershell. Provide a screenshot of your successful script/command(s) and a screenshot of your running OS and the virtual properties of your child disk.**

> Below is a .gif of me running a script I created to automate the process of creating a linked clone of my created rocky-isaiah VM.
> 
> ![deliverable7 (1)](https://github.com/user-attachments/assets/52de5ff6-3c2d-4651-bb15-4d4388e9635e)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
