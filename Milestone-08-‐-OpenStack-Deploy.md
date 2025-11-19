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

# Install OpenStack
sudo snap install microstack --devmode --beta
```

