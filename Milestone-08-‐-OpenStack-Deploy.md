# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Installing Xubuntu
To start this lab, I created a bootable Xubuntu drive, and used it to install xubuntu on to `super27`, opting for a minimal installation, choosing to `Erase disk and install Xubuntu`, selecting my disk I'd like to install to, and giving a username of `isaiah`, a password, and a hostname of `super27`.

Next I went and downloaded the Chrome Remote Desktop package for Debian Linux, and installed it, and then ran the provided command to finish the installation. I then logged out, and attempted to access my VM via Chrome Remote Desktop. I then opened a terminal and ran the command `cat /etc/lsb-release` taking a screenshot for my first deliverable:

<img alt="{C9ABBB04-2D66-40E7-A74B-CF212A5E1700}" src="https://github.com/user-attachments/assets/22ca0d20-23b7-4254-ac75-41037a0fe6e1" />

### Part 02 - Installing OpenStack

For this next part I went to install OpenStack. To do so, I began by running the following commands:

```bash
# Update packages
sudo snap refresh

# Use Snap to install MicroStack
sudo snap install microstack --devmode --beta

# Initialize MicroStack networks and databases
sudo microstack init --auto --control

# Add an alias for managing the MicroStack environment
echo 'alias openstack="microstack.openstack"' >> ~/.bashrc source ~/.bashrc
```

After this I was able to navigate to my MicroStack web portal via the address `10.20.20.1`.

<img width="696" height="744" alt="image" src="https://github.com/user-attachments/assets/fb81ccef-ce82-4c45-8450-91f6d5d17ff4" />

I then needed to grab the default `admin` account password. To do so I ran the following command:

```bash
# Get the default password
sudo snap get microstack config.credentials.keystone-password
```

<img width="994" height="50" alt="image" src="https://github.com/user-attachments/assets/7486cf98-e2dc-49b3-89b1-674a4510d607" />

I was then able to log into the MicroStack web portal.

<img width="1187" height="697" alt="image" src="https://github.com/user-attachments/assets/2c22a334-3de7-449e-8ff8-6923a74cdbe9" />

