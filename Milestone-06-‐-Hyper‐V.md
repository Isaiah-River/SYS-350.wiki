# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the lab](#completing-the-lab)
  - [Part 01 - Installing Windows Server](#part-01---installing-windows-server)
  - [Part 02 - Configuring Windows Server 2019 & Installing Hyper V](#part-02---configuring-windows-server-2019--installing-hyper-v)
  - [Part 03 - Installing Windows Admin Center](#part-03---installing-windows-admin-center)
  - [Part 04 - Setting up Hyper V VMs](#part-04---setting-up-hyper-v-vms)
- [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/23363164/SYS-350.Milestone.6.-.Hyper.V.pdf), I deployed and configured a bare-metal Windows Server 2019 host as a virtualization platform using Microsoft Hyper-V. The lab focused on building a complete hypervisor environment from the ground up, starting with physical server installation and progressing through network configuration, Hyper-V role deployment, and virtual machine creation. I established both external and internal virtual network switches to enable proper network segmentation, installed Windows Admin Center for web-based management, and deployed virtual machines including a pfSense firewall and Windows 11 client to demonstrate a functional virtualized network environment.

## Objectives
- Create a bootable Windows Server 2019 installation media using Rufus
- Perform a clean installation of Windows Server 2019 with Desktop Experience on physical hardware
- Configure static network settings and hostname for the physical server
- Partition and format additional storage volumes for virtual machine data
- Enable Remote Desktop for remote server administration
- Install and configure the Hyper-V role and management tools
- Create external and internal virtual switches for network connectivity
- Deploy and configure Windows Admin Center for web-based server management
- Create and configure virtual machines including pfSense firewall and Windows 11 client
- Establish network connectivity between virtual machines and validate internet access
- Document the complete Hyper-V infrastructure configuration and VM deployment

## Completing the lab
### Part 01 - Installing Windows Server
To start this lab, I used Rufus to create a bootable USB drive with Windows Server on it.
 
<img width="478" height="573" alt="{A8BE60AD-5805-483D-921B-81747C6281F4}" src="https://github.com/user-attachments/assets/27e8b29f-7ba0-4718-9713-96b05ed288b2" />

After this I plugged this into my server, and booted off of it, choosing to install the 2019 Desktop experience.

<img width="637" height="475" alt="{E5F970A7-ED4C-461A-AC2B-41A4E27776A2}" src="https://github.com/user-attachments/assets/1375119f-a025-4a16-95bb-cebd2a6f7108" />

I opted to install fresh, and deleted all my partitions on the drives, and selected the largest drive.

<img width="631" height="472" alt="{DAE1698F-96B3-49D1-8529-73CC6A0A66D8}" src="https://github.com/user-attachments/assets/696c4a46-618f-47a1-8dd9-bb8142d33ca8" />

After my install finished, I configured an Administrator password, and my Windows environment was ready.

### Part 02 - Configuring Windows Server 2019 & Installing Hyper V

With my OS installed, I went on to configure my Windows Server. I started by configuring my IP address with the following information:

| Key                  | Value         |
|----------------------|---------------|
| IP Address           | 192.168.3.227 |
| Subnet Mask          | 255.255.255.0 |
| Default Gateway      | 192.168.3.250 |
| Preferred DNS Server | 192.168.4.4   |
| Alternate DNS Server | 192.168.4.5   |


<img width="758" height="457" alt="{59DD88CD-6281-4269-BBC9-40D8AE7E862D}" src="https://github.com/user-attachments/assets/f9772622-30a3-4771-a35d-9176d04a5088" />

I then went and changed the name of my server to `super27`. After this I went to partition my unused disk space. To do so, I went to `Disk Manager`, and assigned a new simple volume to my unassigned disk space.

<img width="760" height="225" alt="{35CEB2BF-7C9F-46BF-B0C7-55EC18461EAF}" src="https://github.com/user-attachments/assets/e57de76d-a1ba-411d-a5cc-39af5f41f3fa" />

I enabled Remote Desktop by navigating to `This PC > Properties > Remote settings > Allow remote connections to this computer`. 

<img width="401" height="463" alt="{190F0234-3EBC-49B3-82D6-4B0CE9C3FCD3}" src="https://github.com/user-attachments/assets/63e9b4fd-ef47-424e-8cf3-09fb8a242961" />

I then went to install Hyper V. To do so I navigated to `Server Manager > Add roles and features > Server Roles > Hyper V > Add Features`, opting to restart the server after my installation.

<img width="788" height="556" alt="{A42955EC-4660-4C7E-BAE8-3B9047CCCC43}" src="https://github.com/user-attachments/assets/e836a389-bed2-4389-8606-354131f83946" />

After restarting the computer, I navigated to `Hyper-V Manager > Virtual Switch Manager > Create Virtual Switch`. Here I created a new virtual switch with the following information:

| Key              | Value                          |
|------------------|--------------------------------|
| Type of Switch   | External                       |
| Name             | HyperV-WAN                     |
| External Network | Currently Used Network Adapter |

I then repeated the process to create the `LAN-INTERNAL` vSwitch: 

| Key              | Value            |
|------------------|------------------|
| Type of Switch   | Internal         |
| Name             | LAN-INTERNAL     |
| External Network | Internal Network |

<img width="242" height="163" alt="{1D4C9605-F5E9-45E5-BAD3-D00CF4241288}" src="https://github.com/user-attachments/assets/b42a926b-7900-4421-9bb7-d286208d47a7" />

With my vSwitches I navigated to `Server Manager > Local Server` and took a screenshot showing my status for my first deliverable:

<img width="692" height="526" alt="image" src="https://github.com/user-attachments/assets/5cc5bafc-06a4-4b10-bedf-fb27cd61e607" />

### Part 03 - Installing Windows Admin Center

Next up I went to install Windows Admin Center. I started by grabbing the installer from [https://aka.ms/WACDownload](https://aka.ms/WACDownload), and running it, walking through the installation wizard, opting to create a self signed certificate. After finishing the installation, I ran `Windows Admin Center` to open WAC within the default browser. Here I logged in with my `Administrator` account.

<img width="984" height="697" alt="{94C8E680-6698-426B-843A-7422B16FD17F}" src="https://github.com/user-attachments/assets/d47ca4fd-15b3-4e00-9c2c-547213b3b9e1" />

After getting in, I navigated to `Super27`, and let it finish its updating. After this I navigated to `Tools > Virtual Machines`, and took a screenshot for my second deliverable:

<img width="1273" height="514" alt="image" src="https://github.com/user-attachments/assets/3e5194a8-b03d-4220-9c4b-72a5af6c2ed6" />

### Part 04 - Setting up Hyper V VMs

With WAC set up and ready, I moved on to set up some of my VMs. I began by setting up a pfSense box. To do so, I first grabbed a pfSense .iso, and navigated back to `Hyper V > Tools > Virtual Machines > Add > New`. Here I created a VM with the following information:

|          Field          |      Value     |
|:-----------------------:|:--------------:|
| Name                    | pfSense-isaiah |
| Virtual Processor Count | 2              |
| Disk Space              | 32             |
| Operating System        | pfSense.iso    |

I then repeated the process for a Windows 11 VM, this time adding the provided virtual hard drive file as an attached drive. After setting up my VMs, I used [the following steps](https://github.com/Isaiah-River/SYS-350/wiki/Milestone-01-%E2%80%90-ESXi--and-Basic-Networking#part-05---creating-the-pfsense-vm) to finish configuring my pfSense VM. Afterwards, I connected to my pfSense web portal via my `win11-isaiah` VM, and finished my configuration. After this, I ran the following commands for my final deliverable:

```
# Show LAN connection
ipconfig

# Check connectivity
ping google.com
```

<img width="706" height="641" alt="image" src="https://github.com/user-attachments/assets/52095ebc-c763-4ced-b60f-e7b4c2001000" />

## Deliverables

My submission for this lab can be viewed [here](https://github.com/user-attachments/files/23364302/Milestone.06.-.Hyper-V.1.pdf).

#### Deliverable 01: Server Manager Configuration
**Provide a screenshot of server manager with the following information: hostname, vSwitch settings for: LAN-INTERNAL, & Hyper-V-WAN, RDP Enabled**

> Below is a screenshot of my server manager information section running on Super27:
> 
> <img width="692" height="526" alt="image" src="https://github.com/user-attachments/assets/7aad4647-afa2-4190-8b3a-5d67dc423286" />

#### Deliverable 02: Windows Admin Center Installation
**Provide a screenshot that illustrates that you have installed WAC and the extensions.**

> Below is a screenshot of WAC installed on Super27 with the Virtual Machine extension:
> 
> <img width="1273" height="514" alt="image" src="https://github.com/user-attachments/assets/85e6b3a1-ca84-4f98-8a28-8cbe7857962f" />

#### Deliverable 03: Network Connectivity Verification
**Provide a screenshot similar to the one below that shows connectivity from INTERNAL->WAN->GOOGLE Similar to the one below.**

> Below is a screenshot of me running the ipconfig and the ping google.com commands from my win11 VM, showcasing an IP on my LAN network, with outward connectivity:
> 
> <img width="706" height="641" alt="image" src="https://github.com/user-attachments/assets/ab4ebaa5-3795-4a83-8037-fd535c26f484" />

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>