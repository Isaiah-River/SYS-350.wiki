# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - DNS Entries on `DC-01`
To start this lab, I went to `DC-01`, and I navigated to `DNS Manager`. Here I navigated to `DC-01 > Forward Lookup Zone > isaiah.local > Action > New host (A or AAAA)`, and I created the following records, ensuring to create PTR records as well:

| Name    | IP address |
|---------|------------|
| nested1 | 10.0.17.20 |
| nested2 | 10.0.17.30 |
| nested3 | 10.0.17.40 |

<img src="https://github.com/user-attachments/assets/1871eaf8-5937-4dde-bac2-3636e7c40a10" />

Next, I opened up a PowerShell terminal and I ran the command `Get-DNSServerResourceRecord -ZoneName isaiah.local -RRType A`

### Part 02 - ESXi Auto-Start
### Part 03 - Three ESXi Virtual Appliances
### Part 04 - Adding Nested 1, 2, 3 to the sys350 datacenter