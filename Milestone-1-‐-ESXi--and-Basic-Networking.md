# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
* [Deliverables](#deliverables)

## Overview

## Objectives
## Completing the lab
### Part 01 - Creating a bootable drive & flashing ESXI

I started by installing Rufus, and flashing a drive with the ESXI ISO which we were provided. After a brief minute, I had a bootable drive.

<img width="469" height="582" alt="{6C4F6EBC-4CE8-45AE-9B2C-26309E519C54}" src="https://github.com/user-attachments/assets/09d44d90-2834-4009-a2d7-a8e04e5cbb93" />

After this, I plugged my USB into host `super27`, after this I navigated to my IPMI address `192.168.3.177`, and I navigated to the web console. Here I reimaged my device.

<img width="798" height="592" alt="{D0C3A31E-7FF6-4BA8-A9ED-9082B2C2262C}" src="https://github.com/user-attachments/assets/1cda2a21-d227-4c12-8a7b-a3f929e128b9" />

After the install, I removed my USB and gave it a reboot, and my server has been reimaged.

<img width="799" height="592" alt="{2319B86F-B056-412A-8C94-3473BCE5AA97}" src="https://github.com/user-attachments/assets/7d373219-e6f2-4569-a81a-d916fb6dc525" />

### Part 02 - Configuring network

After reimaging my server, I pressed `f2` to customize my system, and I then navigated to `Configure Management Network > IPv4 Configuration`. Here I set it to use a static IP of `192.168.3.177`, a subnet mask of `255.255.255.0` and a default gateway of `192.168.3.250`.

<img width="624" height="300" alt="{DD622FA4-A60D-49B5-901D-A1D3A1F63A0A}" src="https://github.com/user-attachments/assets/b7cb14bf-0d5f-4c45-82f3-12df8fad1a35" />

After this I set the DNS configuration, giving it a primary DNS server of `192.168.4.4`, and hostname of `super27`

<img width="623" height="268" alt="{48DDD712-C78E-4BD3-8D81-0F08B1C1D699}" src="https://github.com/user-attachments/assets/eb5bdb64-c97a-4b67-82db-819ae238d65f" />



## Deliverables

My submission for this lab can be viewed [here]().
In this [lab](https://github.com/user-attachments/files/18445539/Lab.1.1.-.Routing.and.DMZ.pdf),

#### Deliverable 1:

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>