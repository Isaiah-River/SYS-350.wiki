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
| Network Adapter 1 | VM Network                                                   |                                                       |

After creating my VM, I powered it on, and went to boot off the the CD. Here I opted to install the GUI version.

<img src="https://github.com/user-attachments/assets/a7833aa4-903e-4063-8e0b-746c60e6b1b8" />

Once reaching the password screen, I pressed `control+shift+f3` to skip past setting a password. Once on my desktop, I ignored the sys-prep window for the time being, and booted into Powershell, and ran the command `sconfig` to adjust some system settings. Here I selected `6` for `Download and Install Updates`


### Part 03 - Installing vCenter


### Part 04 - SSO Integration

