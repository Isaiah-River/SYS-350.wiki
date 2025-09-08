# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Creating a bootable drive & flashing ESXi](#part-01---creating-a-bootable-drive--flashing-esxi)
    * [Part 02 - Configuring network](#part-02---configuring-network)
    * [Part 03 - Creating a datastore](#part-03---creating-a-datastore)
    * [Part 04 - Configuring vSwitches](#part-04---configuring-vswitches)
    * [Part 05 - Creating the pfSense VM](#part-05---creating-the-pfsense-vm)
    * [Part 06 - Creating the MGMT VM](#part-06---creating-the-mgmt-vm)
    * [Part 07 - Finish configuring pfSense](#part-07---finish-configuring-pfsense)
* [Deliverables](#deliverables)
    * [Deliverable 01: ESXi Host Access](#deliverable-01-esxi-host-access)
    * [Deliverable 02: Datastore Configuration](#deliverable-02-datastore-configuration)
    * [Deliverable 03: Virtual Network Infrastructure](#deliverable-03-virtual-network-infrastructure)
    * [Deliverable 04: Network Connectivity Verification](#deliverable-04-network-connectivity-verification)

## Overview
In this [lab](https://github.com/user-attachments/files/22217834/_SYS350.-.Milestone.1.-.Hypervisor.Setup.-.FA25.pdf), I successfully deployed a complete virtual infrastructure on a physical SuperMicro server. The exercise involved installing ESXi 8.x on bare metal hardware, configuring network infrastructure, and establishing a virtualized environment with internal networking capabilities. I created a pfSense firewall VM to handle routing between internal and external networks, along with a management workstation running Xubuntu. This lab demonstrated the fundamentals of enterprise virtualization including hypervisor installation, datastore configuration, virtual switch creation, and multi-tier network architecture implementation.


## Objectives
* Install ESXi 8.x on SuperMicro physical server hardware via iKVM
* Configure static IP networking and DNS settings for ESXi management
* Create and configure datastores for VM storage and ISO repositories
* Establish internal virtual networking using vSwitches and port groups
* Deploy pfSense firewall VM with dual network interfaces (WAN/LAN)
* Create management workstation VM running Xubuntu Linux
* Configure network routing between internal 10.0.17.0/24 network and external networks
* Verify end-to-end connectivity from internal management VM to internet hosts

## Completing the lab
### Part 01 - Creating a bootable drive & flashing ESXI

I started by installing Rufus, and flashing a drive with the ESXI ISO which we were provided. After a brief minute, I had a bootable drive.

<img width="469" height="582" alt="{6C4F6EBC-4CE8-45AE-9B2C-26309E519C54}" src="https://github.com/user-attachments/assets/09d44d90-2834-4009-a2d7-a8e04e5cbb93" />

After this, I plugged my USB into host `super27`, after this I navigated to my IPMI address `192.168.3.177`, and I navigated to the web console. Here I reimaged my device.

<img width="798" height="592" alt="{D0C3A31E-7FF6-4BA8-A9ED-9082B2C2262C}" src="https://github.com/user-attachments/assets/1cda2a21-d227-4c12-8a7b-a3f929e128b9" />

After the install, I removed my USB and gave it a reboot, and my server has been reimaged.

<img width="799" height="592" alt="{2319B86F-B056-412A-8C94-3473BCE5AA97}" src="https://github.com/user-attachments/assets/7d373219-e6f2-4569-a81a-d916fb6dc525" />

### Part 02 - Configuring network

After reimaging my server, I pressed `f2` to customize my system, and I then navigated to `Configure Management Network > IPv4 Configuration`. Here I set it to use a static IP of `192.168.3.227`, a subnet mask of `255.255.255.0` and a default gateway of `192.168.3.250`.

<img width="624" height="301" alt="{BFFA63DE-0841-40A8-91DA-2F06A16E2C93}" src="https://github.com/user-attachments/assets/9a4f42a7-9c61-4c67-8dda-5ad55d2421a7" />

After this I set the DNS configuration, giving it a primary DNS server of `192.168.4.4`, and hostname of `super27`

<img width="619" height="273" alt="{203066D7-79FE-46A8-9381-845A69841993}" src="https://github.com/user-attachments/assets/edcc46bb-c002-4021-a670-41437f4eca0f" />

Finally, I set my DNS prefix to `cyber.local`.

<img width="555" height="206" alt="{BF64496C-09DF-4D72-A6D9-C075343A8EE3}" src="https://github.com/user-attachments/assets/9730372d-2c03-4126-bfd9-09c56cd664c5" />

Finally I made sure to enable my correct network adapter. I then saved and exited out of the configuration menu.

<img width="334" height="149" alt="{665932DF-366A-46AC-B1CF-EEA27FC1A915}" src="https://github.com/user-attachments/assets/bf3b5676-144a-43fc-bd81-0c6d9e4af532" />

I was then able to reach my host at `192.168.3.227`, I took a screenshot for my first deliverable.

<img width="1226" height="786" alt="{EA2A180E-52C1-4233-A386-067D7A6EA038}" src="https://github.com/user-attachments/assets/06fed095-719e-460b-9f06-edf5ceb94246" />

### Part 03 -  Creating a datastore 

When into my web terminal for my host, I navigated to `Storage > Datastores > New datastore`, I then ran through the wizard, naming it `datastore2-super27`.

<img width="933" height="589" alt="{7016C40F-2552-41AF-93C5-51310ABF62FE}" src="https://github.com/user-attachments/assets/d386386f-b366-428d-bc6f-685527474c02" />

After this I navigated to `datastore2-super27 > Datastore browser`, and I created a new directory for ISOs.

<img width="379" height="130" alt="{38914349-8C0B-49AF-8806-58547460CA54}" src="https://github.com/user-attachments/assets/12d8ab96-0189-4e09-b6b8-7cebb627cbc8" />

I then uploaded a `pfsense` and a `xubuntu` ISO into this created directory. I then took a screenshot for my second deliverable. 

<img width="532" height="132" alt="{30A2098B-940B-4B33-8DE8-122ACB15F6E6}" src="https://github.com/user-attachments/assets/d7d99872-81cc-4df8-9823-6d52a36293ca" />

<img width="1007" height="238" alt="{090A07D7-1F99-458C-94EE-6D604AB20AD3}" src="https://github.com/user-attachments/assets/667023e2-d85f-4490-8858-0b2194943c70" />

### Part 03 - Configuring vSwitches

Next I went on to configure a new internal switch. To do so, I navigated to `Networking > Virtual switches > Add standard virtual switch`. Here I removed the `Uplink 1` entry, and set a name of `350-internal`

<img width="791" height="346" alt="{19D375B9-E635-4FF4-B9FF-0EC6C64C2C1E}" src="https://github.com/user-attachments/assets/c5c3b7f0-394c-477b-9b73-ed171b954d68" />

After this, I navigated to `Port groups > Add port group`, giving it a name of `350-internal` and ensuring it was on the `350-internal` vSwitch. 

<img width="476" height="301" alt="{6F82CB0A-4ACE-40C9-803C-616B0B9C15DA}" src="https://github.com/user-attachments/assets/2437bc03-2c0c-464f-8388-787ef8ba5ae4" />

I then took a screenshot of my port group with its connected vSwitch for my third deliverable.

<img width="1031" height="273" alt="{F9612848-7026-4488-AAA8-A004036C7E4D}" src="https://github.com/user-attachments/assets/d4f27617-552b-41f7-9e26-3b26c7cd4b8b" />

### Part 04 - Creating the pfSense VM

I went on to create the first VM on my host. To do so I navigated to `Host > Create/Register VM`. Here I chose to create a new virtual machine, and then gave it a name of `pf-super27`, and an `ESXI 7.0 virtual machine` compatibility, a guest OS family of `Other` and a Guest OS version of `FreeBSD 11 (64-bit)`.

<img width="664" height="260" alt="{8D663EB0-C0B4-4A10-AF11-87BD6303FAE3}" src="https://github.com/user-attachments/assets/39e6d060-02dc-40f1-a408-8b2aaf3162a7" />

Ensuring I put the VM on `datastore2`, I continued, giving my VM the following specifications:

| Component          | Value                                                        | Notes                                                 |
|--------------------|--------------------------------------------------------------|-------------------------------------------------------|
| CPU                | 1                                                            |                                                       |
| Memory             | 2048                                                         |                                                       |
| Hard Disk          | 8                                                            | Ensure that thin provisioning is enabled.             |
| CD/DVD             | [datastore2-super27] ISOs/pfSense-CE-2.7.0-RELEASE-amd64.iso | Ensure to select the pfSense ISO we uploaded earlier. |
| Network Adapter 1  | 350-internal                                                 |                                                       |
| Network Adapter 2  | VM Network                                                   | Ensure to add a new network adapter.                  |

I then created the VM & powered it on, running through the pfSense installation process, keeping the default options throughout the wizard.

After finishing my installation, I removed my ISO disk, and booted my VM. When in, I set my WAN interface to the `vmx0` and my LAN to `vmx1`.

<img width="453" height="108" alt="{D781E9AE-C7AE-4EDB-9943-BEC29D53971F}" src="https://github.com/user-attachments/assets/22890859-22a0-4afd-88dc-3d79490cb290" />

After configuring, I went `Set interface(s) IP address`. Here I selected not to use DHCP, and set the IP to `192.168.3.37`, a subnet of `24`, and a gateway of `192.168.3.250`, ensuring to set it as the default gateway. I skipped past IPv6 addresses, and ensured not to enable a DHCP server on the WAN, and selected to "no" to reverting to HTTP as the webConfiguration protocol.

<img width="657" height="405" alt="{FF17417E-7309-4326-A736-6458EFB5F3C1}" src="https://github.com/user-attachments/assets/3b08d4e1-4639-44f1-aa2b-4b8de51d713b" />

After this I configured the LAN interface, selecting not to configure it through DHCP, giving it an IP of `10.0.17.2`, a subnet mask of `24` and a skipping past the upstream gateway, and skipping past the rest of the selections.

<img width="560" height="80" alt="{B8E8E7D4-FADE-40FA-9327-9CB7A43AB390}" src="https://github.com/user-attachments/assets/64d340d2-0403-42d3-9f49-4d719678fb4f" />

At this point, I took a pause from configuring my pfSense box, to configure my MGMT box so I'd be able to access the web portal.

### Part 05 - Creating the MGMT VM

I went on to create my MGMT box. To do so I once again went to `Host > Create/Register VM`. Here I chose to create a new virtual machine, and then gave it a name of `mgmt-01`, and an `ESXI 7.0 virtual machine compatibility`, a guest OS family of `Linux` and a Guest OS version of `Ubuntu Linux (64-bit)`. Once again, I selected to put it on `datastore2-super27`, and I gave the VM the following specs:

| Component          | Value                                                       | Notes                                                 |
|--------------------|-------------------------------------------------------------|-------------------------------------------------------|
| CPU                | 2                                                           |                                                       |
| Memory             | 5120                                                        |                                                       |
| Hard Disk          | 30                                                          | Ensure that thin provisioning is enabled.             |
| CD/DVD             | [datastore2-super27] ISOs/xubuntu-22.04.1-desktop-amd64.iso | Ensure to select the xubuntu ISO we uploaded earlier. |
| Network Adapter 1  | VM Network                                                  |                                                       |

After this I booted on my `mgmt-01` VM, and ran through the installation process. I chose the default options for most of the entries, and set my username and password. After the install finished, I removed my ISO and powered on my VM. Once connected to my VM, I went to my IPv4 settings and gave it an IP address of `10.0.17.100`, a subnet mask of `24`, and default gateway of `10.0.17.2`, and a DNS of `1.1.1.1`.

With my MGMT box networked, I was able to finish my configuration on pfSense.

### Part 06 - Finish configuring pfSense

I started on configuring pfSense by disabling HTTPS only mode on Firefox by navigating to `Settings > Privacy & Security > Disable HTTPS only`.

<img alt="image" src="https://github.com/user-attachments/assets/2969762d-dfdf-4af7-8408-1c661b6d586a" />

I then navigated to `http://10.0.17.2` to pull up the pfSense web portal. I logged in with the default pfSense credentials, and ran through the wizard giving the following information:


**Hostname**: `pf27`

**Domain**: `isaiah.local`

**Primary DNS Server**: `1.1.1.1`

I also ensured to uncheck Unblock RFC1918 Private Networks, and secured the admin password, and finished the wizard.

<img src="https://github.com/user-attachments/assets/c448eb52-aaa3-409c-8bb9-44f3dfb2af78" />

I then adjusted my MGMT box to user the internal network, and ran the following commands:

```
# Show IP configuration
ip a
# Ensure the VM has connectivity 
ping google.com -c 1
```

I took a screenshot for my fourth deliverable:

<img src="https://github.com/user-attachments/assets/bb967795-dd0a-4303-9b55-2afa2b567a66" />



## Deliverables

My submission for this lab can be viewed [here]().

#### Deliverable 01: ESXi Host Access
**Screenshot showing successful login to your ESXi host**

> The screenshot below shows a successful login to my ESXI host.
> 
> <img width="1226" height="786" alt="{EA2A180E-52C1-4233-A386-067D7A6EA038}" src="https://github.com/user-attachments/assets/06fed095-719e-460b-9f06-edf5ceb94246" />

#### Deliverable 02: Datastore Configuration
**Screenshot showing your two datastores, where the second one has a directory of two iso files**

> This screenshot shows my two datastores, one of which has the two ISO files I uploaded.
> 
> <img width="1007" height="238" alt="{090A07D7-1F99-458C-94EE-6D604AB20AD3}" src="https://github.com/user-attachments/assets/667023e2-d85f-4490-8858-0b2194943c70" />

#### Deliverable 03: Virtual Network Infrastructure
**Screenshot showing your virtual switch and associated port group**

> This screenshot shows my 350-internal port group and vSwitch.
> 
> <img width="1031" height="273" alt="{F9612848-7026-4488-AAA8-A004036C7E4D}" src="https://github.com/user-attachments/assets/d4f27617-552b-41f7-9e26-3b26c7cd4b8b" />

#### Deliverable 04: Network Connectivity Verification
**Screenshot from your mgmt1 box showing your 10.0.17.0/24 address as well as your successful ping to an internet host**

> Below is a screenshot showing my 10.0.17.100 IP address, as well as a successful ping to google.com from my mgmt01 VM.
> 
> <img src="https://github.com/user-attachments/assets/bb967795-dd0a-4303-9b55-2afa2b567a66" />


<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>