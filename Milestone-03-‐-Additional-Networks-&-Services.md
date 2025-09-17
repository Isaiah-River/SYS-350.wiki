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

Next I selected `2` to `Assign interface(s) IP address`, Here I gave `MGMT` an address of `10.0.17.10`, and I gave `DMZ` an address of `10.0.17.2`.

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
| CD/DVD Drive 1    | Datastore ISO file | Downloaded and uploaded a Rocky VM |



### Part 03 - Create new Ubuntu server: `Backup01-isaiah`

### Part 04 - Configure Firewall settings

### Part 05 - Capturing deliverables