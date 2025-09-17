# Navigation
## Overview
In this lab,
## Objectives
## Completing the lab
### Part 01 - Add 2 new virtual networks on your host - DMZ and MGMT
I started this lab by creating two new virtual networks within vCenter. I did this by going to `Networking > Port groups > Add port group`. Here I added two new port groups, `MGMT` and `DMZ`, both of which are under the `350-internal` vSwitch.

<img src="https://github.com/user-attachments/assets/c580ef1a-a692-4eeb-b867-2ddebc1abd8d" />

Next, I went to configure `pf-super27`. I started by navigating to `Virtual Machines > pf-super27 > Edit settings`, and I added two network adapters on my `DMZ` & `MGMT` networks.

<img src="https://github.com/user-attachments/assets/63cd4b3d-1993-4501-9b26-42153ed58e1d" />

Next I rebooted my`pf-super27` VM, and upon rebooting I selected `1` to assign my interfaces. Here I skipped setting up vLANs, and set the interfaces as follows:

| Interfaces | IP address  |
|------------|-------------|
| vmx0       | WAN         |
| vmx1       | LAN         |
| vmx2       | opt1 (MGMT) |
| vmx3       | opt2 (DMZ)  |

Next I selected `2` to `Assign interface(s) IP address`, Here I gave `MGMT` an address of `10.0.17.10`, and I gave `DMZ` an address of `10.0.17.20`.

### Part 02 - Create a new VM: `web01-isaiah`

With my general network set up, I went to create my web server. I went to `Virtual Machines > Create/Register VM`. Here I set the following information:

| Name of setting   | Value              | Notes                              |
|-------------------|--------------------|------------------------------------|
| Name              | web01-isaiah       |                                    |
| Guest OS family   | Linux              |                                    |
| Guest OS version  | Rocky Linux        |                                    |
| Datastore         | datastore2-super27 |                                    |
| CPU               | 1                  |                                    |
| Memory            | 2048               |                                    |
| Hard Disk         | 20                 | Ensure to thin provision           |
| Network Adapter 1 | DMZ                |                                    |
| CD/DVD Drive 1    | Datastore ISO file | Downloaded and uploaded a minimal Rocky VM |

Next I booted on my `web01-isaiah` VM, and selected `Install Rocky linux`, I then selected `Installation destination`, and selected my only partition. I then hit `Done`.

<img width="996" height="486" alt="{0ECA830B-4D5E-4AA3-AC24-37DEB3C2E476}" src="https://github.com/user-attachments/assets/1bf55968-fd50-42ae-9c33-dbbbd1db2cb4" />

Next I set my Root password:

<img width="1009" height="224" alt="{517EAF05-E6E4-43B0-8816-FD93034D81CB}" src="https://github.com/user-attachments/assets/63483b4d-68aa-4e96-83aa-7d4d3a89acc1" />

I also created my `isaiah-adm` account. 

<img width="1000" height="340" alt="{D57A0E2F-F4DB-45B5-AC5D-59C2BCD01462}" src="https://github.com/user-attachments/assets/c4a52f30-57b8-4894-b625-d5ccb6054290" />

I then selected `Begin installation`, and waited for the process to finish, and gave it a restart. Once into my VM, I ran `nmtui`, and gave my system a hostname of `web01-isaiah`

### Part 03 - Create new Ubuntu server: `backup01-isaiah`

In this next part, I went to create my `backup01-isaiah` virtual machine. I went to `Virtual Machines > Create/Register VM`. Here I set the following information:

| Name of setting   | Value                 | Notes                                       |
|-------------------|-----------------------|---------------------------------------------|
| Name              | backup01-isaiah       |                                             |
| Guest OS family   | Linux                 |                                             |
| Guest OS version  | Ubuntu Linux (64-bit) |                                             |
| Datastore         | datastore2-super27    |                                             |
| CPU               | 1                     |                                             |
| Memory            | 2048                  |                                             |
| Hard Disk         | 30                    | Ensure to thin provision                    |
| Network Adapter 1 | MGMT                  |                                             |
| CD/DVD Drive 1    | Datastore ISO file    | Downloaded and uploaded an Ubuntu server VM |

### Part 04 - Configure Firewall settings


### Part 05 - Capturing deliverables