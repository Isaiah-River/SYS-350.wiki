# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - DNS Entries on `DC-01`
To start this lab, I went to `DC-01`, and I navigated to `DNS Manager`. Here I navigated to `DC-01 > Forward Lookup Zone > isaiah.local > Action > New host (A or AAAA)`, and I created the following records, ensuring to create PTR records as well:

| Name    | IP address |
|---------|------------|
| nested1 | 10.0.17.20 |
| nested2 | 10.0.17.30 |
| nested3 | 10.0.17.40 |

<img src="https://github.com/user-attachments/assets/1871eaf8-5937-4dde-bac2-3636e7c40a10" />

Next, I opened up a PowerShell terminal and I ran the command `Get-DNSServerResourceRecord -ZoneName isaiah.local -RRType A`, and took a screenshot for my first deliverable:

<img width="723" height="258" alt="{B38C5C21-6A99-4B1B-BF2B-73F017A586F0}" src="https://github.com/user-attachments/assets/bfd69b61-1555-468d-850e-bb3b57f84c88" />

### Part 02 - ESXi Auto-Start

Next I went to enable auto-start on `pf-super27`, `dc-01`, `mgmt-01`, and `vCenter`. To do so I went to `Virtual machines > Select a host > Actions > Autostart > Enable`. Next I went to adjust my auto-start order by navigating to `Host > Manage > Autostart`, and then setting it so that the boot order would be as follows:

| Name       | Boot order |
|------------|------------|
| pf-super27 | 1          |
| mgmt01     | 2          |
| dc-01      | 3          |
| vcenter    | 4          |

<img src="https://github.com/user-attachments/assets/904fee30-b215-40fe-9728-4343e129dde6" />

### Part 03 - Three ESXi Virtual Appliances

Next, I started by uploading the `nested_ESXi8…_ova-dl` to my datastore files. I then went to my `dc-01` VM and navigated to my ESXI host, here I downloaded the `nested_ESXi8…_ova-dl` file I just uploaded (essentially just transferring it over to the VM). Next I navigated to `vcenter.isaiah.local`, and then navigated to `VMs > vcenter.isaiah.local > right-click SYS350 > Deploy OVF template`.

<img src="https://github.com/user-attachments/assets/74dd06cd-574f-4462-9468-bb1bed488c0e" />

Here I provided the following information:

| Key                         | Value                                   |
|-----------------------------|-----------------------------------------|
| Name                        | nested1                                 |
| Template Name               | Nested_ESXI8.0_IA_Appliance_Template_v2 |
| Folder                      | SYS350                                  |
| Resource                    | super27.isaiah.local                    |
| Disk Format                 | Thin provision                          |
| VM Network                  | 350-internal                            |
| Hostname                    | nested1                                 |
| IP Address                  | 10.0.17.20                              |
| Netmask                     | 255.255.255.0                           |
| Gateway                     | 10.0.17.2                               |
| DNS                         | 10.0.17.4                               |
| DNS Domain                  | isaiah.local                            |
| SSH                         | True                                    |
| VMFS                        | True                                    |
| Follow Hardware MAC Address | True                                    |

<img src="https://github.com/user-attachments/assets/0ac9192f-710a-4b51-8df1-cbe270048768" />

I then repeated this for `nested2` and `nested3`, replacing the IP address and hostname as necessary. After this I went to my ESXI web GUI, and I navigated to `Networking > 350-internal > Edit settings > Security` and I enabled `Promiscuous mode` and `Forged transmits`.

<img src="https://github.com/user-attachments/assets/2bf6a955-63e6-40ea-9687-d07c45c14bfa" />

### Part 04 - Adding `nested1-3` to the sys350 datacenter

Next I went to add my `nested1-3` VMs to the datacenter. To do so, I started the VMs, ensuring to wait for them to fully come on. After this I navigated to `Datacenter > SYS-350 > Add-Host`, and I provided the proper information for each host. I then took a screenshot of each of my hosts for my second deliverable:

<img src="https://github.com/user-attachments/assets/654ad3e7-3eb0-4c48-80b2-52f64e5c2efb" />

### Part 05 - Configuring DHCP on the 350-Internal Network

For the next part, I went to configure DHCP services. To do so, I went to `dc-01`, and opened `Server Manager`. Here I went to `Add Roles and Features > Server Roles > Add DHCP Server`. Next I opened up the `DHCP` application, and navigated to `IPv4 > New Scope`, here I created a scope with the following configuration:

| Key              | Value        |
|------------------|--------------|
| Name             | MGMT         |
| Start IP Address | 10.0.20.150  |
| Default Gateway  | 10.0.20.2    |
| Parent Domain    | isaiah.local |

Next I navigated to my pfSense firewall, and I created the following rules:

**Rule 1: MGMT to DHCP Server**
|          Field         |                  Value                 |
|:----------------------:|:--------------------------------------:|
| Action                 | Pass                                   |
| Interface              | MGMT                                   |
| Address Family         | IPv4                                   |
| Protocol               | UDP                                    |
| Source                 | MGMT net (10.0.20.0/24)                |
| Source Port Range      | bootpc (68)                            |
| Destination            | Single host (10.0.17.4)                |
| Destination Port Range | bootps (67)                            |
| Description            | Allow MGMT DHCP requests to LAN server |

**Rule 2: DHCP Server to MGMT**

|          Field         |                  Value                  |
|:----------------------:|:---------------------------------------:|
| Action                 | Pass                                    |
| Interface              | LAN                                     |
| Address Family         | IPv4                                    |
| Protocol               | UDP                                     |
| Source                 | Single host (10.0.17.4)                 |
| Source Port Range      | bootps (67)                             |
| Destination            | MGMT net (10.0.20.0/24)                 |
| Destination Port Range | bootpc (68)                             |
| Description            | Allow LAN DHCP server responses to MGMT |

Next I went to my pfSense web portal, and navigated to `Services > DHCP Forwarder`. Here I added a pointer towards `DC01` (`10.0.17.4`). With this configured, I was ready to move forward with creating some new VMs.

### Part 06 - Creating new VMs for templating

For this next part, I needed to create some new Linux VMs to template. Fortunately, I already had an Ubuntu Server and a Rocky VM from our last lab, so I just went to clone this VMs. To do so, I navigated to the Datastore browser where these VMs were stored, and I created a new temporary folder. 

<img width="1055" height="434" alt="image" src="https://github.com/user-attachments/assets/b3972992-030e-454c-ac45-119c520fcda0" />

Next, I selected `web01-isaiah`, and then `Copy`, browsing to my newly created folder. I repeated this for `backup-isaiah` as well.

<img width="941" height="448" alt="image" src="https://github.com/user-attachments/assets/6cb8a417-6ef2-4cee-b435-a01d0b5ac480" />

Next I went into vCenter, renaming the folders appropriately, and then moving them to my datastore top folder. Next, I navigated to the `.vmx` files, and selected `Register VM`. Here I set the appropriate names for the VMs, and put them on the `super27` datastore. I then went to sys-prep each of the VMs.

### Part 07 - Sys-prepping `rocky` & `ubuntu-server`

```
# Create deployer account, and set password
sudo adduser deployer
sudo passwd deployer

# Update and install perl
sudo apt-get update
sudo apt-get install perl

# Set hostname + change to use DHCP
nmtui

# Ensure VM is getting DHCP IP & test connectivity
ip a
ping google.com
```

### Part 09 - Creating VM Custom Specifications
<img width="1265" height="710" alt="image" src="https://github.com/user-attachments/assets/6ecea1ab-ece1-4d0d-8dc3-11c8654c8aca" />

### Part 10 - Creating VMs
<img width="1274" height="677" alt="image" src="https://github.com/user-attachments/assets/5ead229c-fe8f-46d4-ad45-7ed070a56e69" />


<img width="1848" height="545" alt="image" src="https://github.com/user-attachments/assets/63bfcdc1-e029-4b75-a2a3-14a406aaf2af" />



<img width="900" height="620" alt="image" src="https://github.com/user-attachments/assets/3a4e84d8-8101-4ae7-8048-948501ac8d70" />
