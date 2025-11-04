# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Creating an Ubuntu VM

I started this lab by downloading an ubuntu .iso file, and creating a new VM, once again ensuring to disable secure boot. After launching the VM, I ran through the install process. After getting into my VM, I ran the [following script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) to prepare my VM for cloning. I then powered off my VM, and took a snapshot by navigating to `ubuntu-isaiah > Manage > New Checkpoint`

<img width="1157" height="642" alt="image" src="https://github.com/user-attachments/assets/54957655-d365-4409-a7a0-250da06a78dc" />

Next I tested reverting a snapshot by creating a file on `ubuntu-isaiah`, and reverting my snapshot to confirm the created file was gone. After this, I navigated to `C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks` to find the virtual hard disk for `ubuntu-isaiah`. I right clicked it, and selected properties and took a screenshot for my first deliverable:

<img width="895" height="707" alt="image" src="https://github.com/user-attachments/assets/2c8bf163-c206-4906-a88e-354eb0cf82c9" />
