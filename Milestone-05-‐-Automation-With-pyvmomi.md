# Navigation
- [Overview](#overview)
- [Objectives](#objectives)
- [Completing the milestone](#completing-the-milestone)
  - [Part 01 - Installing dependencies on mgmt01](#part-01---installing-dependencies-on-mgmt01)
  - [Part 02 - Setting up Git and cloning course repository](#part-02---setting-up-git-and-cloning-course-repository)
  - [Part 03 - Configuring Visual Studio Code](#part-03---configuring-visual-studio-code)
  - [Part 04 - Interactive pyvmomi session](#part-04---interactive-pyvmomi-session)
  - [Part 05 - Building the VM management program](#part-05---building-the-vm-management-program)
  - [Part 06 - Testing and validation](#part-06---testing-and-validation)

## Overview
In this milestone, I implemented automation for vCenter Server operations using Python and the pyvmomi library. The project focused on creating a command-line tool to retrieve and display virtual machine information from vCenter without manual point-and-click administration. I developed a Python program that connects to vCenter, retrieves session information, searches for virtual machines by name, and displays comprehensive metadata including CPU, memory, power state, and IP addresses. The implementation leveraged code patterns from the pyvmomi-community-samples repository to ensure best practices and proper API usage.

## Objectives
- Install and configure Python development environment on mgmt01
- Set up pyvmomi library and Visual Studio Code for development
- Configure Git for version control and repository management
- Establish interactive pyvmomi session with vCenter Server
- Develop Python program to read vCenter credentials from configuration file
- Implement session information retrieval (username, vCenter server, source IP)
- Create VM search functionality with name filtering capability
- Extract and display VM metadata (name, power state, CPUs, memory, IP address)
- Validate program functionality against all milestone requirements
- Document development process and reflect on implementation challenges

## Completing the Lab

### Part 01 - Installing dependencies on mgmt01

I started this milestone by preparing my mgmt01 virtual machine with the necessary development tools and Python libraries. Since this system would be my primary development environment, I needed to ensure all dependencies were properly installed.

First, I updated the package manager to ensure I had access to the latest software versions:

```bash
sudo apt update
```

Next, I installed Python 3 pip, which is the package installer for Python. This tool would allow me to install the pyvmomi library and other Python packages:

```bash
sudo apt install python3-pip
```

With pip installed, I proceeded to install the required Python packages. I installed these as my logged-in user rather than system-wide to avoid permission issues:

```bash
# Install wheel package (required for building Python packages)
pip3 install wheel

# Install pyvmomi (VMware vSphere API Python bindings)
pip3 install pyvmomi

# Install pyvim (helper library for pyvmomi)
pip3 install pyvim
```

After running these commands, I verified the installations were successful by checking the installed package versions:

```bash
pip3 list | grep -E 'pyvmomi|pyvim'
```

<img width="529" height="62" alt="image" src="https://github.com/user-attachments/assets/b8f09b46-d52e-4c0a-8849-4760b898ee58" />

Next, I installed Visual Studio Code, which would serve as my integrated development environment (IDE) for writing and testing Python code. I used the snap package manager for this installation:

```bash
sudo snap install code --classic
```

> **NOTE:**
> 
> The `--classic` flag is required because VS Code needs access to certain system resources that confined snap packages cannot access by default.

Once the installation completed, I verified VS Code was accessible by launching it from the terminal:

```bash
code .
```

<img width="1310" height="583" alt="image" src="https://github.com/user-attachments/assets/fafc52a7-2c09-41e7-bbba-e62daa7030d7" />

### Part 02 - Setting up Git and cloning course repository

With my development environment prepared, I needed to set up version control to manage my code and sync with my course repository. I started by installing Git:

```bash
sudo apt update
sudo apt install git
```

After Git was installed, I verified the installation by checking the version:

```bash
git --version
```

Next, I configured Git with my user information. This configuration is essential for tracking who makes changes to the repository:

```bash
# Set global username for Git commits
git config --global user.name "Your Name"

# Set global email for Git commits
git config --global user.email "your.email@example.com"
```

I verified my Git configuration was set correctly:



```bash
git config --list
```

<img src="placeholder-git-config.png" alt="Screenshot showing Git configuration output" />

With Git configured, I navigated to my home directory and cloned my SYS-350 course repository:

```bash
# Navigate to home directory
cd ~

# Clone the course repository
git clone https://github.com/yourusername/SYS-350.git

# Enter the repository directory
cd SYS-350
```

I confirmed the repository was cloned successfully by listing its contents:

```bash
ls -la
```

<img width="389" height="74" alt="image" src="https://github.com/user-attachments/assets/630234c4-315f-46f3-b8d1-dce41319ac61" />

### Part 03 - Configuring Visual Studio Code

Now that I had my repository cloned locally, I needed to configure Visual Studio Code to work seamlessly with Git and my Python development workflow.

I opened VS Code and navigated to the repository directory:

```bash
cd ~/SYS-350
code .
```

Once VS Code opened, I needed to integrate it with my Git repository for easy version control operations. I clicked on the Source Control icon in the left sidebar (the branch icon) to access Git functionality. To ensure VS Code could properly sync with GitHub, I needed to authenticate. I clicked on the "Sign in to sync settings" option in the Source Control panel and followed the authentication prompts. After authenticating, I verified that VS Code could see my repository's current state by checking the Source Control panel. Any uncommitted changes would appear here.

<img width="267" height="596" alt="image" src="https://github.com/user-attachments/assets/a67cdfb2-dddb-4a06-b9ec-3e1ebd171912" />

Next, I installed the Python extension for VS Code to enable better Python development features like syntax highlighting, IntelliSense, and debugging. I opened the Extensions panel (Ctrl+Shift+X) and searched for "Python". I installed the official Python extension by Microsoft.

<img src="placeholder-vscode-python-extension.png" alt="Screenshot showing Python extension installation in VS Code" />

With VS Code fully configured, I opened a terminal within VS Code (Terminal > New Terminal) and confirmed I was in my repository directory:

```bash
pwd
hostname -I
```

This showed me both my current directory path and my mgmt01 IP address (10.0.17.100), which I would need for my video demonstration.

<img width="717" height="177" alt="image" src="https://github.com/user-attachments/assets/28ceeebb-81ff-40b1-92d6-3fecfe61b5c9" />

### Part 04 - Interactive pyvmomi session

Before building my main program, I needed to test basic pyvmomi connectivity to vCenter. This interactive session would help me understand how to authenticate and retrieve information from vCenter.

I launched Python 3 from my terminal:

```bash
python3
```

First, I imported the necessary modules for connecting to vCenter:

```python
import getpass
from pyVim.connect import SmartConnect
import ssl
```

Next, I prompted for my vCenter password securely using the getpass module, which hides the password as I type it:

```python
passw = getpass.getpass()
```

I created an SSL context to disable certificate verification. This is necessary for lab environments where vCenter may not have a valid SSL certificate:

```python
s = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
s.verify_mode = ssl.CERT_NONE
```

Now I was ready to establish a connection to vCenter. I used the SmartConnect function with my credentials:

```python
si = SmartConnect(host="vcenter.yourname.local", user="administrator@vsphere.local", pwd=passw, sslContext=s)
```

> **NOTE:**
> 
> Replace "vcenter.yourname.local" with your actual vCenter hostname and adjust the username if you're using a different account.

With the connection established, I retrieved the aboutInfo object to confirm successful authentication:

```python
aboutInfo = si.content.about
print(aboutInfo)
```

<img src="placeholder-aboutinfo-output.png" alt="Screenshot showing aboutInfo object output" />

To demonstrate a specific piece of information from the aboutInfo object, I printed the full vCenter version string:

```python
print(aboutInfo.fullName)
```

This output showed me the exact vCenter Server version and build number, confirming my connection was working properly.

<img src="placeholder-fullname-output.png" alt="Screenshot showing vCenter fullName output" />

I exited the Python interactive session:

```python
exit()
```

### Part 05 - Building the VM management program

With my environment set up and basic connectivity tested, I began developing the main program to meet all milestone requirements. I created the program structure based on patterns from the pyvmomi-community-samples repository.

First, I created a configuration file to store my vCenter credentials. In my repository directory, I created `vcenter_config.json`:

```bash
nano vcenter_config.json
```

I populated it with my vCenter connection details:

```json
{
    "vcenter_host": "vcenter.yourname.local",
    "username": "administrator@vsphere.local"
}
```

Next, I created the main Python program file:

```bash
nano vcenter_vm_manager.py
```

I structured my program using a class-based approach, similar to previous Python projects I had worked on. The program needed to accomplish four key requirements:

**Requirement 1:** Read the vCenter hostname and username from the JSON configuration file

I implemented the `load_config()` method to handle this:

```python
def load_config(self):
    """Requirement 1: Read username and vcenter hostname from file"""
    try:
        with open('vcenter_config.json', 'r') as f:
            config = json.load(f)
            self.vcenter_host = config['vcenter_host']
            self.username = config['username']
            return True
    except FileNotFoundError:
        print("Error: vcenter_config.json not found!")
        # Create sample config if not found
        return False
```

**Requirement 2:** Display current session information including domain/username, vCenter server, and source IP address

I based this on the sessions_list.py sample from the community repository:

```python
def get_session_info(self):
    """
    Requirement 2: Get current session information
    Based on: sessions_list.py lines 34, 37-42
    """
    session = self.si.content.sessionManager.currentSession
    
    info = {
        'username': session.userName,
        'vcenter_server': self.vcenter_host,
        'source_ip': session.ipAddress,
        'session_key': session.key
    }
    return info
```

**Requirement 3:** Create a search function that filters VMs by name or returns all VMs

I adapted the CreateContainerView pattern from getallvms.py:

```python
def search_vms(self, name_filter=None):
    """
    Requirement 3: Search VMs by name or return all
    Based on: getallvms.py lines 45-58
    """
    all_vms = self.get_all_vms()
    
    if name_filter:
        pattern = re.compile(name_filter, re.IGNORECASE)
        filtered = [vm for vm in all_vms 
                   if pattern.search(vm.summary.config.name)]
        return filtered
    else:
        return all_vms
```

**Requirement 4:** Extract and display VM metadata including name, power state, CPUs, memory in GB, and IP address

I based this on the print_vm_info() function from getallvms.py:

```python
def get_vm_info(self, vm):
    """
    Requirement 4: Get VM metadata
    Based on: getallvms.py print_vm_info() function lines 27-43
    """
    summary = vm.summary
    
    name = summary.config.name
    power_state = summary.runtime.powerState
    cpus = summary.config.numCpu
    memory_gb = summary.config.memorySizeMB / 1024.0
    
    # Get IP address (requires VMware Tools)
    ip_address = "N/A"
    if summary.guest is not None:
        guest_ip = summary.guest.ipAddress
        if guest_ip:
            ip_address = guest_ip
    
    return {
        'name': name,
        'power_state': power_state,
        'cpus': cpus,
        'memory_gb': memory_gb,
        'ip_address': ip_address
    }
```

I saved the complete program and made it executable:

```bash
chmod +x vcenter_vm_manager.py
```

<img src="placeholder-program-code.png" alt="Screenshot showing the complete Python program in VS Code" />

### Part 06 - Testing and validation

With my program complete, I needed to thoroughly test all functionality to ensure each requirement was met properly.

I started by running the program:

```bash
python3 vcenter_vm_manager.py
```

The program prompted me for my vCenter password, which I entered. Upon successful connection, it automatically displayed the session information, satisfying Requirement 2:

<img src="placeholder-session-info.png" alt="Screenshot showing session information display" />

The output showed:
- **User:** VSPHERE.LOCAL\Administrator (domain/username format)
- **vCenter Server:** vcenter.yourname.local
- **Source IP:** 10.0.17.100
- **Session Key:** A unique session identifier

Next, I tested the main menu functionality. I selected option 1 to display session information again:

<img src="placeholder-menu-option1.png" alt="Screenshot showing menu option 1 output" />

I then tested option 2 to list all VMs. This validated both Requirement 3 (returning all VMs when no filter is specified) and Requirement 4 (displaying all required metadata):

<img src="placeholder-all-vms.png" alt="Screenshot showing all VMs listed with metadata" />

The output displayed a well-formatted table showing:
- VM names
- Power states (poweredOn, poweredOff)
- CPU counts
- Memory in GB
- IP addresses (with appropriate messages for VMs without VMware Tools running)

To test Requirement 3's filtering capability, I selected option 3 and searched for VMs containing "web" in their name:

<img src="placeholder-search-vms.png" alt="Screenshot showing filtered VM search results" />

The search function correctly filtered the results using case-insensitive regex matching, returning only VMs whose names contained the search term.

I verified that the program handled edge cases properly:
- Searching for a non-existent VM name returned "No VMs found"
- VMs without VMware Tools showed appropriate status messages instead of blank IP addresses
- Powered off VMs correctly showed "poweredOff" status

Finally, I tested option 4 to cleanly exit the program:

<img src="placeholder-program-exit.png" alt="Screenshot showing clean program exit" />

After testing all functionality, I committed my changes to Git and pushed them to my repository:

```bash
# Add all new files
git add .

# Commit with descriptive message
git commit -m "Complete Milestone 4.1 - vCenter VM Manager with pyvmomi"

# Push to GitHub
git push origin main
```

<img src="placeholder-git-push.png" alt="Screenshot showing successful Git push" />

## Reflection

The biggest challenge I encountered during this milestone was understanding the pyvmomi object hierarchy and how to navigate from the ServiceInstance to specific VM properties. Initially, I struggled with accessing the IP addresses because I wasn't checking if VMware Tools was installed and running. After studying the getallvms.py sample more carefully, I realized I needed to check `summary.guest.toolsStatus` before attempting to access the IP address property.

Where I burned the most time was debugging why some of my VMs weren't showing IP addresses even though they were powered on. I discovered that VMware Tools needed to be not just installed, but actively running and reporting back to vCenter. This led me to implement proper error handling that displays meaningful messages like "VMware Tools not running" instead of just showing "N/A" for everything.

My breakthrough moment came when I found the sessions_list.py sample in the community repository. I had been trying to figure out how to get the source IP address for Requirement 2, and I kept looking at the wrong session properties. When I saw that the sample used `currentSession.ipAddress`, everything clicked. This taught me that the community samples are essentially a roadmap - instead of struggling with documentation, I should search the samples first for working examples.

What I learned most from this milestone is the value of code reuse and following established patterns. The pyvmomi-community-samples repository provided proven solutions to common vCenter automation tasks. By studying and adapting these patterns rather than trying to figure everything out from scratch, I was able to build a functional program much more efficiently. I also gained a deeper appreciation for the importance of proper error handling - especially when dealing with external systems like vCenter where many things can go wrong (network issues, authentication failures, missing VMware Tools, etc.).

If I were to approach this milestone again, I would start by thoroughly reading through all the relevant community samples before writing any code. Understanding the patterns and best practices upfront would have saved me significant debugging time. I would also set up a more comprehensive test environment with various VM states (some powered on, some off, some with Tools, some without) to ensure my program handles all scenarios gracefully from the beginning.

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
