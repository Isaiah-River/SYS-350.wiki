# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
## Overview
## Objectives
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

<img width="1219" height="415" alt="image" src="https://github.com/user-attachments/assets/f0b98d4b-5ec1-4458-a2c7-c2fe4be66e31" />

I then navigated to the newly mounted drive from `dc-01` and ran the `setup.exe` file, and ran through the installer.

### Part 03 - Installing vCenter


### Part 04 - SSO Integration

