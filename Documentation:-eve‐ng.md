# Complete Guide to Setting Up EVE-NG on Windows 10 Pro with VMware Workstation 17 for Network Simulation
## 1. Introduction
This document outlines the procedure for setting up EVE-NG (Emulated Virtual Environment - Next Generation) on a DELL Inspiron 15 workstation running Windows 10 using VMWare Workstation 17 as the virtualization platform. The VM configuration includes adjustments for disk space, memory, and processors to optimize performance for networking emulation environments. Additionally, networking is configured for a static IP address using bridged mode to ensure the virtual machine is accessible over the local network.

## 2. Requirements and Setup Details
* Workstation Model: DELL Inspiron 15 (AMD Processor)
* Operating System: Windows 10 Pro 64-bit
* Virtualization Platform: VMWare Workstation 17
* EVE-NG Version: Community Edition (or Professional, depending on your needs)
> Downloaded EVE-NG version 6 from the official EVE-NG website at https://www.eve-ng.net/index.php/download/ 

### VM Configuration:
* Memory: 12 GB
* Processors: 4 Cores
* Virtualization Engine: Enabled (Intel VT-x/EPT or AMD-V/RVI)
* Network Adapter: Bridged, with Replicated physical network connection state
* Disk Space: 100 GB allocated (split into multiple files or consolidated)

## 3. Procedure
### 3.1. Creating and Configuring the Virtual Machine
Create a New Virtual Machine in VMware Workstation 17:

1. New VM Wizard → Typical (recommended) → Next.
2. Select "Installer disc image file (iso):". Click on "Browse..." to find the path for the iso file.
3. Change the Virtual machine Name. Use a descriptive name like EVE-NG-VM or something similar for easy identification
4. Change the disk size. I used 100 GB because I added numerous devices.
5. Selected "Split virtual disk into multiple files." Splitting into multiple files allows more flexibility when managing storage and making repairs.
6. In "Ready to Create Virtual Machine" I customized the hardware by clicking on "Customize Hardware..." and allocated the following resources:

#### Memory: 
* Set to 12 GB (required for running larger topology networks).
* Processors: Set to 4 Cores.
* Enable Virtualization Engine: Check "Virtualize Intel VT-x/EPT or AMD-V/RVI", depending on your system’s CPU. Enabling this allows the virtual machine to take full advantage of hardware-assisted virtualization, improving performance.

#### Disk Configuration:
* Allocate 100 GB of disk space. 
* Select SATA or NVMe as the disk type for better performance.  

#### Network Configuration:
* Set the network adapter to Bridged mode.
* Check "Replicate physical network connection state". This allows the VM to have its IP address, making it easier to assign static IPs and interact with your physical network infrastructure.
* Finalize the Virtual Machine and finish the VM creation.

### 3.2. Installing EVE-NG
**Download the EVE-NG OVA or ISO:**

Download the EVE-NG community edition from the official website (if you haven't already).
Mount the ISO to the virtual machine's CD/DVD drive.

Boot up the VM and start the installation process.
EVE-NG will run the installation process. 
Select the desired language and hit enter. Once done use the default access credentials (USERNAME=root/PASSWORD=eve).  

#### Static IP address configuration
This is the static IP configuration I found to be the most logical for my network configuration. If your network has no segmentation or has any requirements then you can just choose DHCP, however, with DHCP you might run into issues where the IP changes unexpectedly.  
* During the installation, configure networking with the following settings:
* IP Address: 192.168.0.100
* Netmask: 255.255.0.0 (/16)
* Gateway: 192.168.0.1
* DNS: 8.8.8.8
* Secondary DNS: 8.8.4.4  

> [!TIP]
> IF you were unable to configure the network settings, run these two lines:  
```
rm -f /opt/ovf/.configure  
su -  
```

### 3.3. Post Installation Configuration
First Boot After Installation:

Boot the system and login using the default credentials.
Check network connectivity by pinging an external site or router (e.g., ping 8.8.8.8).

**Run Initial Updates and Install Integration Tools:**  
Install EVE-NG integration tools:  
```
sudo apt-get update
sudo add-apt-repository ppa:smartfinn/eve-ng-integration
sudo apt-get install eve-ng-integration  
```

Update the package list and upgrade the system:  
`sudo apt-get upgrade -y`


### 3.4. Modifying Disk Space and VM Performance
**Increasing Disk Space:**

If more disk space is needed for importing device images (e.g., Cisco CSR1000v or NXOS images), the virtual disk can be expanded through the VMware settings. Ensure that Intel VT-x or AMD-V is enabled in the BIOS of the physical workstation.
Increasing RAM and processor cores in the VM settings will improve the performance of larger topologies.  

## 4. Conclusion and Reasoning
**Disk Space Modification:**  
Allocating sufficient disk space is critical for the storage of various device images and configurations required for networking emulation. For EVE-NG, a minimum of 100 GB is recommended to store multiple network device templates.

**Memory and Processor Increase:**  
Adjusting RAM and CPU cores is necessary for running complex topologies, especially with routers, firewalls, and switch images. The setup with 12 GB of RAM and 4 cores ensures stable operation.

**Bridged Network Configuration:**  
Using a bridged adapter allows the VM to communicate on the same network as the host machine with its own static IP address. This allows for easier management and remote access.

**Post-Installation Maintenance:**  
Regular updates and upgrades are necessary to keep the system secure and to ensure compatibility with the latest network device images.

## 5. References
EVE-NG Documentation: https://www.eve-ng.net/
VMWare Workstation Documentation: https://www.vmware.com/products/workstation-pro.html