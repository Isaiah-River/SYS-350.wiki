# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the lab](#completing-the-lab)
  - [Part 01 - Add 2 new virtual networks on your host - DMZ and MGMT](#part-01---add-2-new-virtual-networks-on-your-host---dmz-and-mgmt)
  - [Part 02 - Create a new VM: web01-isaiah](#part-02---create-a-new-vm-web01-isaiah)
  - [Part 03 - Create new Ubuntu server: backup01-isaiah](#part-03---create-new-ubuntu-server-backup01-isaiah)
  - [Part 04 - Additional configuration and capturing deliverables](#part-04---additional-configuration-and-capturing-deliverables)
- [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/23362827/Milestone.3.-.Additional.Networks.Services.pdf), I implemented network segmentation by creating and configuring multiple virtual networks within a vSphere environment. The lab focused on establishing proper network isolation between different functional zones while maintaining appropriate access controls through pfSense firewall rules. I created three distinct network segments: LAN for general user access, DMZ for publicly accessible services, and MGMT for administrative functions. Each network was configured with specific firewall rules to enforce security policies and control inter-network communication.

## Objectives
- Create and configure DMZ and MGMT virtual networks in vCenter
- Configure pfSense firewall with multiple network interfaces and appropriate routing
- Implement comprehensive firewall rules for network segmentation and security
- Deploy a Rocky Linux web server (web01-isaiah) in the DMZ network
- Deploy an Ubuntu backup server (backup01-isaiah) in the MGMT network  
- Configure network connectivity and test inter-network access controls
- Validate security policies through connectivity testing and firewall rule verification
- Document network topology and demonstrate proper network segmentation functionality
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

Next I selected `2` to `Assign interface(s) IP address`, Here I gave `MGMT` an address of `10.0.20.2`, and I gave `DMZ` an address of `10.0.30.2`.

> **NOTE:**
> 
> Upon a reboot, I found some of my interfaces had changed, so I had to reassign the various interfaces as needed.

Next I navigated to `Services > DNS Resolver > General Settings`. Here I went under `Outgoing Network Interfaces`, and selected `WAN` to allow all outgoing DNS queries to be forwarded outside of the local network.

<img src="https://github.com/user-attachments/assets/084cb764-5f55-475b-ae35-3f65d0edbcf5" />

I then ensured to save and apply my changes. After this I went to adjust my firewall rules by navigating to `Firewall > Rules`, Here I created the following rules for each of my devices:

#### LAN Interface Rules
**Rule 1: Allow LAN Web Access to DMZ Server**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | LAN |
| Address Family | IPv4 |
| Protocol | TCP |
| Source | LAN net (10.0.17.0/24) |
| Destination | Single host (10.0.30.100) |
| Destination Port Range | HTTP (80), HTTPS (443) |
| Description | Allow LAN access to DMZ web server |

#### DMZ Interface Rules

**Rule 1: Allow DMZ to ping pfSense (DMZ Gateway)**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | DMZ |
| Address Family | IPv4 |
| Protocol | ICMP |
| ICMP Type | Any |
| Source | DMZ net (10.0.30.0/24) |
| Destination | This firewall (self) |
| Description | Allow DMZ hosts to ping gateway |

**Rule 2: Allow DMZ Outbound Internet Access**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | DMZ |
| Address Family | IPv4 |
| Protocol | Any |
| Source | DMZ net (10.0.30.0/24) |
| Destination | Any |
| Description | Allow DMZ outbound internet access |

**Rule 3: Block DMZ from accessing LAN (Security)**

| Field | Value |
|-------|-------|
| Action | Block |
| Interface | DMZ |
| Address Family | IPv4 |
| Protocol | Any |
| Source | DMZ net (10.0.30.0/24) |
| Destination | LAN net (10.0.17.0/24) |
| Log | Yes |
| Description | Block DMZ from accessing LAN |

**Rule: Block DMZ from accessing MGMT Network**

| Field | Value |
|-------|-------|
| Action | Block |
| Interface | DMZ |
| Address Family | IPv4 |
| Protocol | Any |
| Source | DMZ net (10.0.30.0/24) |
| Destination | MGMT net (10.0.20.0/24) |
| Log | Yes |
| Description | Block DMZ from accessing MGMT network |


**Rule 4: Allow Inbound Web Traffic to DMZ (WAN Interface)**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | WAN |
| Address Family | IPv4 |
| Protocol | TCP |
| Source | Any |
| Destination | Single host (10.0.30.100) |
| Destination Port Range | HTTP (80), HTTPS (443) |
| Description | Allow web traffic to DMZ web server |

#### MGMT Interface Rules

**Rule 1: Allow MGMT to ping pfSense**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | MGMT |
| Address Family | IPv4 |
| Protocol | ICMP |
| ICMP Type | Any |
| Source | MGMT net (10.0.20.0/24) |
| Destination | This firewall (self) |
| Description | Allow MGMT hosts to ping gateway |

**Rule 2: Allow MGMT to access pfSense Web Interface**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | MGMT |
| Address Family | IPv4 |
| Protocol | TCP |
| Source | MGMT net (10.0.20.0/24) |
| Destination | This firewall (self) |
| Destination Port Range | HTTP (80), HTTPS (443) |
| Description | Allow MGMT access to pfSense web interface |

**Rule 3: Allow MGMT Limited Internet Access**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | MGMT |
| Address Family | IPv4 |
| Protocol | Any |
| Source | MGMT net (10.0.20.0/24) |
| Destination | Any |
| Description | Allow MGMT outbound access |

**Rule 4: Allow MGMT to Access LAN Network**

| Field | Value |
|-------|-------|
| Action | Pass |
| Interface | MGMT |
| Address Family | IPv4 |
| Protocol | Any |
| Source | MGMT net (10.0.20.0/24) |
| Destination | LAN net (10.0.17.0/24) |
| Description | Allow MGMT to access LAN for administration |

With my firewall in a good state, I moved on to set up my additional VMs.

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

I then selected `Begin installation`, and waited for the process to finish, and gave it a restart. Once into my VM, I ran `nmtui`, and gave my system a hostname of `web01-isaiah`. I also configured my network adapter, giving it the following information:

| Setting | Value |
|---------|-------|
| Profile name | ens34 |
| IPv4 Configuration | Manual |
| Addresses | 10.0.30.100/24 |
| Gateway | 10.0.30.2 |
| DNS servers | 10.0.30.2 |

<img src="https://github.com/user-attachments/assets/3383e75a-1ec5-4f99-bb0b-b858aa01cdbe" />

After this I deactivated and then reactivated my network connection to ensure it updated. I then ran the following commands to ensure I had network connectivity:

```
# Check IP config
ip a 

# Ping google.com to ensure the DMZ network can reach out to the WAN
ping google.com
```

After ensuring I had network connectivity I ran the following commands to download, and get my web server up and running.

```
# Install Apache
sudo yum install httpd

# Install wGet
sudo yum install wget

# Navigate to the Apache folder
cd /var/www/html

# Pull webpage
wget https://raw.githubusercontent.com/Isaiah-River/SYS-350/refs/heads/main/vSphere/web01/apache/index.html

# Start Apache
sudo systemctl start httpd

# Open ports 80 & 443 
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent

# Reload the firewall
sudo firewall-cmd --reload
```

Next I navigated to my webpage from my MGMT VM, ensuring I had connectivity:

<img src="https://github.com/user-attachments/assets/3a0e42b8-78cb-4e88-b5f2-2dfe561df39f" />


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

After creating my VM, I started it and ran through the Ubuntu Server setup. After finishing my install, I removed my bootable disk, and waited until I got into the VM. Here I ran the command `sudo nano /etc/netplan/00-installer-config.yaml`, and I populated it with the following content:

```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens34:
      addresses:
        - 10.0.20.20/24
      routes:
        - to: default
          via: 10.0.20.2
      nameservers:
        addresses:
          - 10.0.20.2
          - 8.8.8.8
```

I then ran the following commands to turn my interface on, and change the permissions of my netplan and apply it :

```
# Turn the ens34 interface on
sudo ip link set ens34 up

# Change permissions on the netplan config
sudo chmod 600 /etc/netplan/00-installer-config.yaml

# Apply the netplan
sudo netplan apply

# Ensure the interface has an IP
ip a

# Check that there is connectivity
ping google.com
```

### Part 04 - Additional configuration and capturing deliverables

With `backup01-isaiah` configured, I set my `mgmt01-isaiah` VM to use the new MGMT network:

<img src="https://github.com/user-attachments/assets/b975df47-80ce-447c-8447-2c7c1dabedf8" />

After this I recorded a video showcasing the following for my deliverable:
1. Networks
* Web01 has an IP on DMZ and can ping the Internet
* Backup01 and MGMT01 have IPs on MGMT and can ping the Internet
2. Firewall settings
* Use pings to show DMZ can't connect to LAN/MGMT servers
* Use curl or browser to show MGMT can get to web01 webpage

## Deliverables

My submission for this lab can be viewed [here](https://drive.google.com/file/d/1FHSgitEcMZVv1Q0T6Vpfl1sR1pf4l7Nq/view?usp=sharing).


<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>