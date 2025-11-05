# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the lab](#completing-the-lab)
  - [Part 01 - Add Windows Server 19 and VCSA ISOs to DataStore 2](#part-01---add-windows-server-19-and-vcsa-isos-to-datastore-2)
  - [Part 02 - Setting up DC1-350](#part-02---setting-up-dc1-350)
  - [Part 03 - Installing vCenter](#part-03---installing-vcenter)
  - [Part 04 - SSO Integration](#part-04---sso-integration)
- [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/22515140/Milestone.2.-.AD.vCenter.and.SSO.Integration.FA25.pdf), I worked to expand my infrastructure by deploying and integrating Active Directory Domain Services with VMware vCenter Server. The lab focused on creating a Windows Server 2019 domain controller deployment, followed by vCenter Server Appliance installation and configuration. The final integration step involved configuring Single Sign-On (SSO) between vCenter and Active Directory.




## Objectives
- Deploy and configure a Windows Server 2019 domain controller (dc01-isaiah)
- Create and configure the isaiah.local Active Directory domain
- Install and configure DNS services with appropriate forward and reverse lookup zones
- Create administrative users and configure proper group memberships
- Deploy VMware vCenter Server Appliance with proper network configuration
- Configure vCenter with ESXi host integration and datacenter creation
- Implement Active Directory integration with vCenter Single Sign-On

## Completing the lab
### Part 01 - Add Windows Server 19 and VCSA ISOs to DataStore 2
To start this lab, I began by uploading the ISOs for Windows Server 2019 and vCenter to my datastore. To do so I navigated to `Storage > datastore2-super27 > Datastore Browser > ISOs > Upload`, I then uploaded my ISOs. 

<img src="https://github.com/user-attachments/assets/22b0197e-83f4-45f7-895d-4fa6cd7278c1" />


### Part 02 - Setting up DC1-350

With my ISOs uploaded, I moved on to create my first domain controller. To do so, I went to `Virtual Machines > Create/Register VM`, I then went through the install wizard, giving it the following properties: 

|     Component     |                             Value                            |                         Notes                         |
|:-----------------:|:------------------------------------------------------------:|:-----------------------------------------------------:|
| Name              | dc01-isaiah                                                  |                                                       |
| Guest OS Version  | Microsoft Windows Server 2019 (64-bit)                       |                                                       |
| CPU               | 2                                                            |                                                       |
| Memory            | 8192                                                         |                                                       |
| Hard Disk         | 60                                                           | Ensure that thin provisioning is enabled.             |
| CD/DVD            | [datastore2-super27] ISOs/WINDOWS_SERVER_EVAL_x64FRE_en-us_1 | Ensure to select the Windows Server 2019 ISO we uploaded earlier. |
| Network Adapter 1 | SYS-350-Internal                                                  |                                                       |

After creating my VM, I powered it on, and went to boot off the the CD. Here I opted to install the GUI version.

<img src="https://github.com/user-attachments/assets/a7833aa4-903e-4063-8e0b-746c60e6b1b8" />

Once reaching the password screen, I pressed `control+shift+f3` to skip past setting a password. Once on my desktop, I ignored the sys-prep window for the time being. I then adjusted my IPv4 settings temporarily, giving the following properties:

| IP address:         | 10.0.17.4     |
|---------------------|---------------|
| Subnet mask:        | 255.255.255.0 |
| Default gateway     | 10.0.17.2     |
| Prefered DNS server | 10.0.17.2     |

<img src="https://github.com/user-attachments/assets/1a094fff-fe7f-4d62-b1ec-247d58aa9a39" />

After connecting to the internet, booted into Powershell, and ran the command `sconfig` to adjust some system settings. Here I selected `6` for `Download and Install Updates`, opting to install all updates.

<img src="https://github.com/user-attachments/assets/7e111663-e252-45a9-a2f6-78675dca7e61" />

I ran through the installation process, and ensured that I had finished installing all system updates before moving forward.

<img src="https://github.com/user-attachments/assets/891bb07c-da9b-4acf-afbd-87a921f15371" />

With my updates squared away, I selected `5` for `Windows Update Settings`. I then selected `M` for to set the VM to use manual updates instead.

<img width="832" height="486" alt="image" src="https://github.com/user-attachments/assets/71b14e07-4eed-44fb-9ee4-ceb0b66ae882" />

Next I selected `9` for `Date and Time`, and then selected `Change time zone`, setting it to Eastern Time.

<img src="https://github.com/user-attachments/assets/5e2242f9-388e-4368-b516-184f4f4b73ce" />

With my time set correctly, I then installed VMware tools by navigating to `ESXI > Virtual Machines > DC-01 > Actions > Guest OS > Install VMware tools`.

<img src="https://github.com/user-attachments/assets/f0b98d4b-5ec1-4458-a2c7-c2fe4be66e31" />

I then navigated to the newly mounted drive from `dc-01` and ran the `setup.exe` file, and ran through the installer.

<img src="https://github.com/user-attachments/assets/89c5e46d-6c9c-47c3-808a-c24e7b2451df" />

After completing a restart, I booted Powershell as an administrator, and ran the following commands:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

I then ran the sys-prep tool, and ensured my VM was powered off. I then went to `dc-01 > Edit settings > Network Adapter 1` and set it to use the `350-internal` network, and I also adjusted `CD/DVD 1` to use `Host device`.

<img src="https://github.com/user-attachments/assets/905c64ed-9a1d-4982-89c0-d9fd484ed44a" />

I then took a snapshot of `dc-01`, naming it `Base`, and then booted up my VM. Upon trying to log in, I was asked to set my default administrator password, which I did. I then once again adjusted my network settings.

<img width="479" height="562" alt="image" src="https://github.com/user-attachments/assets/65a9f0f0-12be-48b4-8e64-4f2be701a028" />

Next I went to my system settings and gave my VM a name of `dc-01`, and restarted the computer. After rebooting I went to `Server Manager > Manage > Add roles and features > Server roles`, and enabled DNS and AD DS services.

<img src="https://github.com/user-attachments/assets/725a4630-eb21-45fb-9e4a-6d6ba0962707" />

After installing these, I went to `Server Manager > Flags > Promote this server to a domain controller`. Here I selected to create a new forest which I named `isaiah.local`, and ran through the rest of the installer. After finishing the wizard and restarting my VM, I went to `Active Directory Users and Computers` and created a new user named `isaiah-adm`. I then added them to the `Enterprise Admins` and `Domain Admins` groups.

<img src="https://github.com/user-attachments/assets/5dcaf0d6-6b50-43b7-93f2-8fa77afe5249" />

After finishing my user creation, I went on and added the following DNS records within DNS manager, ensuring to create reverse lookups for them as well:

| VM Name | IP            |
|---------|---------------|
| fw-01   | 10.0.17.2     |
| mgmt-01 | 10.0.17.100   |
| Super27 | 192.168.3.227 |
| vCenter | 10.0.17.3     |

<img src="https://github.com/user-attachments/assets/29553202-8749-4c43-ab0e-291b6e62ef0d" />

I then logged into my `isaiah-adm` account, booted up an elevated PowerShell window, and ran the following commands:

```
# Pull the current user
whoami

# Pull isaiah-adm's group memberships
Get-ADUser isaiah-adm | Get-ADPrincipalGroupMembership | select-object name

# Pull the A records within the isaiah.local zone
Get-DnsServerResourceRecord -ZoneName isaiah.local -RRType A
```

I took a screenshot for my first deliverable:

<img width="938" height="579" alt="image" src="https://github.com/user-attachments/assets/cc01ed5a-bc28-4669-8a48-ddc47bedba15" />


### Part 03 - Installing vCenter

With my AD infrastructure in place I could move on to install vCenter. I began by first taking care of some prerequisites. I started by going to `mgmt-01` and adjusting its IPv4 settings to use `dc-01` as its name server and `isaiah.local` in the search domain:

<img src="https://github.com/user-attachments/assets/0c385469-4102-470f-9200-3539601b3d25" />

I then restarted my networking, and ensured I was getting DNS responses by running the command `nslookup dc-01`. 

<img src="https://github.com/user-attachments/assets/783add56-ff4a-4592-8526-d8dd50e9db5f" />

After this I went to adjust my ESXI's date and time. To do so I went to `ESXI web portal > Manage > System > Date & Time`. Here I adjusted the NTP settings to use `pool.ntp.org` as its NTP server. 

<img  src="https://github.com/user-attachments/assets/20b8b144-11be-4e7c-b449-7f17e81a32b2" />

I then navigated to `Manage > Services` and found the NTP service and started it.

<img src="https://github.com/user-attachments/assets/4b76e739-05ed-43cf-9d6e-2c34a884ab7c" />

Next up, I went to mount the VSCA .iso file I uploaded earlier to `mgmt-01` by navigating to `Virtual Machines > mgmt-01 > Edit settings` and changing the mounted disk to use the ISO file from before. After this I went to `mgmt-01` and opened a terminal and ran `/media/isaiah/VMWare VCSA/vcsa-ui-installer/lin64/installer`. Here I found the installer was too big for my display, so I increased my display size. Going through the wizard, I set the ESXI host to `super27.isaiah.local`, providing the root user account and password. I continued, and set the VM name to `vcenter`. I continued, and set the deployment size to `Small`. I continued, and selected my database I created earlier, and ensured to enable thin provisioning. I continued and configured the network settings as follows:

| Network                      | 350-internal         |
|------------------------------|----------------------|
| IP version                   | IPv4                 |
| IP assignment                | static               |
| FQDN                         | vcenter.isaiah.local |
| IP address                   | 10.0.17.3            |
| Subnet mask or prefix length | 24                   |
| Default gateway              | 10.0.17.2            |
| DNS server                   | 10.0.17.4            |

I then hit "Finish", and waited for my installation to finish.

<img width="1122" height="374" alt="image" src="https://github.com/user-attachments/assets/8105e6cb-7e81-4351-8a47-7e162449f9ff" />

After this I was prompted with the final set up which I completed, and I attempted to sign into my vSphere environment at `vsphere.isaiah.local`. Upon doing so, I found I was unable to log into the administrator account. In order to diagnose this, I went to `vsphere.isaiah.local:5480`, and I signed into `root`, here I went to `Access` and enabled `SSH login`. After doing so I SSHed into my vSphere VM. I then ran the following commands to pull the administrator user information and reset the password.

```
# Enter a shell
shell

# List users
/usr/lib/vmware-vmafd/bin/dir-cli tenant list

# Reset the administrator password
/usr/lib/vmware-vmafd/bin/dir-cli password reset --account administrator@vsphere.isaiah.local
```

<img src="https://github.com/user-attachments/assets/a9e2835c-0489-40aa-9218-65b6ef43a608" />

I was then able to log into my vCenter frontend with my newly set credentials. 

<img src="https://github.com/user-attachments/assets/67450f38-e1b9-43a1-a63d-c146943b56f2" />

I then right clicked within the datacenter area, and created a new datacenter which I named `SYS350`.

<img src="https://github.com/user-attachments/assets/f260444b-aa4d-458a-9947-10616009b9c8" />

I then right-clicked my `SYS-350` datacenter, and added a new host. Here I added `Super27.isaiah.local` and then provided a log in.

<img src="https://github.com/user-attachments/assets/442414c9-839a-4041-bc18-06fbf71de3cc" />

After adding my host, I went to my vCenter summary, and took a screenshot for my second deliverable.

<img src="https://github.com/user-attachments/assets/826d5a73-b30f-4605-a4c0-45adb9b77222" />

### Part 04 - SSO Integration

Next up I went to connect vSphere to my active directory, I started by confirming that my time was synced to `ntp.pool.org`.

<img src="https://github.com/user-attachments/assets/84f0ff74-6a29-4264-b466-bbe66a79762e" />

Next I went to `Menu > Administration` and went underneath `Single Sign On > Configuration > Identity Sources`. Here I added a new `Active directory over LDAP` which I populated with the following information:

<img src="https://github.com/user-attachments/assets/1c8f254f-b86e-414d-97c7-f976d21ac673" />

After this I went to `vsphere.isaiah.local:5840` and gave my system a reboot. After coming back up, I navigated once again back to `Menu > Administration`, and then to `Users & Groups > Groups`, and I chose to edit the `Administrator` group. Here I selected `isaiah.local` from the dropdown, and added my `isaiah-adm` account. 

<img src="https://github.com/user-attachments/assets/4843dadb-5c81-4e0f-aaaa-b6c2fb2ee486" />

I then logged out of my current session, and chose to log into my `isaiah-adm@isaiah.local` account. I then took a screenshot for my third deliverable:

<img src="https://github.com/user-attachments/assets/f88817e2-b8cc-48d9-8874-343a763f4666" />

## Deliverables

My submission for this lab can be viewed [here](https://github.com/user-attachments/files/23364095/Milestone.2.-.AD.vCenter.and.SSO.Integration.1.pdf).

#### Deliverable 01: Active Directory Administrator Access
**SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4. With your session show the logged in user, their primary ad groups, and the A records for your primary zone.**

> This screenshot shows me running the whoami command, before pulling my AD user's groups, and the DNS created DNS records.
> 
> <img alt="image" src="https://github.com/user-attachments/assets/376d3bd4-3649-4503-9e8d-08a544aa4263" />

#### Deliverable 02: vCenter Version Verification
**Provide Screenshots that shows your current vCenter summary including version (your's should show an 8.X version)**

> This screenshot shows my updated vCenter.
> 
> <img alt="image" src="https://github.com/user-attachments/assets/8ff5eba4-d4bb-43e9-9261-d1fd12db458e" />

#### Deliverable 03: SSO Integration Success
**Provide a screenshot showing your named domain administrator login in the upper right of the vCenter UI.**

> This screenshot shows me logged into vSphere with my isaiah-adm@isaiah.local account.
> 
> <img src="https://github.com/user-attachments/assets/92965277-a240-449b-bf08-abc632cfd59a" />

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>