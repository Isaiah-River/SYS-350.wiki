# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Installing Ubuntu
To start this lab, I created a bootable Ubuntu drive, and used it to install Ubuntu on to `super27`, opting for a minimal installation, choosing to `Erase disk and install Ubuntu`, selecting my disk I'd like to install to, and giving a username of `isaiah`, a password, and a hostname of `super27`.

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

I was then able to log into the MicroStack web portal's dashboard, which I took a screenshot for my second deliverable.

<img width="1187" height="697" alt="image" src="https://github.com/user-attachments/assets/2c22a334-3de7-449e-8ff8-6923a74cdbe9" />

### Part 03 - Launching an instance

For this next part, I went to create an instance. To do so, I ran the following command:

```bash
# Launch VM
microstack launch cirros -n test
```

<img width="1021" height="301" alt="image" src="https://github.com/user-attachments/assets/66bcf99d-2802-42c2-b53d-b9982c5d61d4" />

I then went and opened up port 22 on my firewall before SSHing into my new instance. To do so I ran the following commands:

```bash
# Open up SSH on the firewall
sudo ufw allow 22

# SSH into the VM with the default password `gocubsgo`
ssh -i /home/isaiah/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.73
```

I then took a screenshot of my VM access for my second deliverable:

<img width="1011" height="297" alt="image" src="https://github.com/user-attachments/assets/b968bf70-9038-44ba-a4b1-5d46ead07fe0" />

### Part 04 - Launching a VM from the Horizon client

For this next part I went to create a VM through the Horizon client. To do so, I began by creating a new image by navigating to my `OpenStack web portal > Compute > Images > Create image`. Here I uploaded an Ubuntu image.

<img width="897" height="372" alt="image" src="https://github.com/user-attachments/assets/ac6543ff-ca93-49ec-8ac9-d6e316855811" />

I then navigated to `OpenStack web portal > Computer > Instances > Launch Instance`. I then navigated through the deployment wizard, providing the following information:

|   Field  |                          Value                         |
|:--------:|:------------------------------------------------------:|
| Name     | my_instance_1                                          |
| Source   | ubuntu.iso                                             |
| Flavor   | m1.small                                               |
| Networks | external                                               |
| Key Pair | microstack                                             |

I then took a screenshot of my newly created instance for my fourth deliverable: 

<img width="906" height="466" alt="image" src="https://github.com/user-attachments/assets/dd03cc22-0cc2-4b8c-a84c-8ab2b5201138" />

Next I navigated to `Computer > Instances > my_instance_1 > Console > Click here to show only the console`. I then took a screenshot of me logged into my Ubuntu VM.