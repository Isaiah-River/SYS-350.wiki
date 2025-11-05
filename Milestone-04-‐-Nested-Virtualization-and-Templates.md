# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the lab](#completing-the-lab)
  - [Part 01 - DNS Entries on DC-01](#part-01---dns-entries-on-dc-01)
  - [Part 02 - ESXi Auto-Start](#part-02---esxi-auto-start)
  - [Part 03 - Three ESXi Virtual Appliances](#part-03---three-esxi-virtual-appliances)
  - [Part 04 - Adding nested1-3 to the sys350 datacenter](#part-04---adding-nested1-3-to-the-sys350-datacenter)
  - [Part 05 - Configuring DHCP on the 350-Internal Network](#part-05---configuring-dhcp-on-the-350-internal-network)
  - [Part 06 - Creating new VMs for templating](#part-06---creating-new-vms-for-templating)
  - [Part 07 - Sys-prepping rocky & ubuntu-server](#part-07---sys-prepping-rocky--ubuntu-server)
  - [Part 08 - Converting VMs to Templates](#part-08---converting-vms-to-templates)
  - [Part 09 - Creating VM Custom Specifications](#part-09---creating-vm-custom-specifications)
  - [Part 10 - Creating VMs from Templates](#part-10---creating-vms-from-templates)
- [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/23367179/SYS-350.Milestone.4.-.Nested.Virtualization.and.Templates.FA24.1.pdf), I implemented nested virtualization and template-based virtual machine deployment within a vCenter environment. The lab consisted of two major components: first, deploying ESXi hypervisors as virtual machines (nested virtualization) to simulate a multi-host datacenter environment; and second, creating reusable VM templates for Ubuntu and Rocky Linux systems to enable rapid, standardized virtual machine provisioning. I configured DHCP services to support automated IP addressing, created customization specifications for personalized VM deployment, and used vCenter's cloning capabilities to deploy multiple virtual machines from templates with custom configurations.

## Objectives
- Create DNS A and PTR records for nested ESXi hosts in Active Directory
- Configure ESXi auto-start settings for critical infrastructure VMs
- Deploy three nested ESXi virtual appliances using OVA template files
- Configure virtual switch security settings to support nested virtualization
- Add nested ESXi hosts to the vCenter datacenter for centralized management
- Configure DHCP services on the 350-Internal network via Active Directory or pfSense
- Prepare base Linux VMs (Ubuntu and Rocky) for template conversion
- Install VMware Tools and necessary packages on template VMs
- Convert configured VMs to reusable templates in vCenter
- Create VM customization specifications for automated OS configuration
- Deploy new virtual machines from templates using customization specifications
- Validate automated VM deployment with custom hostnames and IP addresses
- Document the complete nested virtualization and templating workflow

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

With my base VMs ready to be templated, I needed to prepare them by creating a deployer account and ensuring they were configured to use DHCP. I started with my Rocky VM by running the following commands:

```bash
# Create deployer account and set password
sudo adduser deployer
sudo passwd deployer

# Add deployer to sudoers group
sudo usermod -aG wheel deployer

# Update system and install perl (required for VMware customization)
sudo dnf update -y
sudo dnf install perl -y

# Use nmtui to set hostname and configure DHCP
sudo nmtui
```

Within `nmtui`, I:
1. Selected `Set system hostname` and changed it to `rocky`
2. Selected `Edit a connection` and configured my network interface:
   - Changed IPv4 configuration from Manual to Automatic (DHCP)
   - Ensured DNS was set to Automatic
   - Saved and exited

After configuring the network, I verified connectivity:

```bash
# Ensure VM is getting DHCP IP
ip a

# Test connectivity
ping google.com
```

For my Ubuntu VM, I followed a similar process:

```bash
# Create deployer account
sudo adduser deployer
# Follow prompts to set password and user information

# Add deployer to sudo group
sudo usermod -aG sudo deployer

# Update and install perl
sudo apt-get update
sudo apt-get install perl -y

# Edit netplan configuration for DHCP
sudo nano /etc/netplan/00-installer-config.yaml
```

I modified the netplan configuration to use DHCP:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: true
```

Then I applied the changes:

```bash
# Apply netplan changes
sudo netplan apply

# Verify IP address
ip a

# Test connectivity
ping google.com
```

With both VMs properly configured with deployer accounts and DHCP networking, I powered them off in preparation for template conversion.

### Part 08 - Converting VMs to Templates

With my base VMs prepared, I converted them to templates in vCenter. Templates are read-only master copies that cannot be powered on but can be used to rapidly deploy new VMs.

For the Rocky VM:
1. I navigated to my `rocky` VM in vCenter
2. Ensured the VM was powered off
3. Right-clicked the VM and selected `Template > Convert to Template`
4. Confirmed the conversion

For the Ubuntu VM:
1. I navigated to my `ubuntu-server` VM in vCenter
2. Ensured the VM was powered off
3. Right-clicked the VM and selected `Template > Convert to Template`
4. Confirmed the conversion

After conversion, I verified in the datastore browser that new `.vmtx` files had been created for each template. The VMs now appeared with a template icon in vCenter and could no longer be powered on directly, confirming successful conversion.

### Part 09 - Creating VM Custom Specifications

Next, I created customization specifications to automate the configuration of VMs deployed from my templates. These specifications allow me to set unique hostnames, IP addresses, and other settings during deployment.

**Creating Rocky Customization Specification:**

I navigated to `Menu > Policies and Profiles > VM Customization Specifications`, and clicked `New` to create a new specification:

| Setting | Value |
|---------|-------|
| Name | rocky |
| Description | Rocky Linux customization spec |
| Target guest OS | Linux |
| Computer name | Ask User |
| Domain name | isaiah.local |
| Time zone | US/Alaska |
| Network type | Custom |
| NIC1 IPv4 | Prompt user |
| DNS servers | 10.0.17.4 (Primary) |

The key configuration here was setting the computer name and IP address to "Ask User" or "Prompt user", which would allow me to specify these values during VM deployment.

<img width="1265" height="710" alt="Rocky customization specification" src="https://github.com/user-attachments/assets/6ecea1ab-ece1-4d0d-8dc3-11c8654c8aca" />

**Creating Ubuntu Customization Specification:**

I repeated this process for Ubuntu, creating a specification with similar settings tailored for Ubuntu systems. The configuration was identical except for the specification name being set to `ubuntu`.

### Part 10 - Creating VMs from Templates

With my templates and customization specifications ready, I deployed new VMs to test the complete workflow.

**Deploying Rocky VM:**

I navigated to my `rocky` template, right-clicked and selected `New VM from This Template`. I went through the deployment wizard with the following configuration:

| Setting | Value |
|---------|-------|
| Virtual machine name | rocky-clone-isaiah |
| Folder | SYS350 |
| Compute resource | super27.isaiah.local |
| Storage | datastore2-super27 |
| Clone options | Customize the operating system |
| Customization spec | rocky |

During the "Customize guest OS" step, I was prompted for:
- Hostname: `rocky-clone-isaiah`
- IP address: Custom IP on the MGMT network

<img width="1274" height="677" alt="Rocky deployment configuration" src="https://github.com/user-attachments/assets/5ead229c-fe8f-46d4-ad45-7ed070a56e69" />

After clicking Finish, vCenter began the cloning process. I monitored the task in the Recent Tasks panel at the bottom of vCenter, and then navigated to `Menu > Events` to view the detailed task information:

<img width="1848" height="545" alt="Cloning task in progress" src="https://github.com/user-attachments/assets/63bfcdc1-e029-4b75-a2a3-14a406aaf2af" />

The cloning task completed successfully, showing all the steps including:
- Assigning new instance UUID
- Assigning new BIOS UUID  
- Deploying the template to the target host
- Reconfiguring the VM with customization settings

Once the VM powered on, I verified the configuration by logging in and checking the hostname and IP address matched what I specified during deployment:

<img width="900" height="620" alt="Successfully deployed Rocky clone" src="https://github.com/user-attachments/assets/3a4e84d8-8101-4ae7-8048-948501ac8d70" />

**Deploying Ubuntu VM:**

I repeated this process with my Ubuntu template, creating `ubuntu-clone-isaiah` with similar custom settings. The deployment process was identical, and the Ubuntu customization specification automatically configured the system during first boot.

## Deliverables

My submission for this lab can be viewed [here](https://github.com/user-attachments/files/23364148/Milestone.04.-.Nested.Virtualization.Templates.pdf).

#### Deliverable 01: DNS Records for Nested ESXi Hosts
**Provide a screenshot showing the A records for nested 1-3.**

> This screenshot shows my created DNS records for my nested1-3 VMs.
> 
> <img width="723" height="258" alt="image" src="https://github.com/user-attachments/assets/aa97eb04-be9e-4d39-a2ba-87b35b0a0ae0" />

#### Deliverable 02: Four Hypervisors in Datacenter
**Provide a screenshot that shows your 4 hypervisors (the nested ones are virtual)**

> This screenshot shows my 4 hypervisors within vCenter.
> 
> <img width="1275" height="385" alt="image" src="https://github.com/user-attachments/assets/b1609363-2a1d-4e90-9688-aab07ae8edec" />

#### Deliverable 03: Ubuntu Template Clone Task
**Find the Cloning Task in the vCenter Task Console and provide a screenshot of the successful deployment.**

> Below is a screenshot of my completed task of cloning of my ubuntu-server template.
> 
> <img width="900" height="620" alt="image" src="https://github.com/user-attachments/assets/dddfb3b0-80c1-437b-868d-20d62acbf11d" />

#### Deliverable 04: Rocky Template Clone with Custom IP
**Create another VM and Custom specification for Rocky 8. Deploy the template with a custom IP address. Provide a screenshot of both the cloning task as seen in Deliverable 3. As well as a screenshot of the VMs powered on IP address that should match the one entered during New VM Creation.**

> This screenshot shows my completed task for cloning my rocky template
> 
> <img width="900" height="620" alt="image" src="https://github.com/user-attachments/assets/fa1a435b-44b3-4a01-9edc-e57c0115737f" />
>
> This screenshot shows my ubuntu server on with the IP I set in my parameters (10.0.17.99)
> 
> <img width="1010" height="371" alt="image" src="https://github.com/user-attachments/assets/210dac9a-24b0-46ad-b36c-8d68dddbfa5c" />

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
