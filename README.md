# Automated PXE Network Boot & OS Deployment Server

A network-based operating system deployment project built using **Kali Linux, iPXE, dnsmasq, TFTP, HTTP and Oracle VirtualBox**. The project demonstrates how a central server can provide network boot services and deliver operating system installation files to client machines without requiring a bootable USB drive or physical installation media.

---

## 1. Project Overview

In traditional operating system deployment, an IT administrator needs to prepare a bootable USB drive for every computer and manually perform the installation.

In an enterprise environment with multiple computers, this process becomes repetitive and time-consuming.

This project addresses that problem by implementing a centralized PXE (Preboot Execution Environment) boot server.

A Kali Linux virtual machine acts as the PXE server, while a second virtual machine acts as the client. When the client starts, it obtains an IP address from the DHCP server, downloads the network bootloader through TFTP, executes an iPXE boot script and retrieves the operating system boot files through HTTP.

The intended final deployment is an Ubuntu Server installation on the client VM.

### Project Objectives

- Build a centralized PXE boot server.
- Configure DHCP services for automatic client IP allocation.
- Implement TFTP-based bootloader delivery.
- Configure iPXE for automated network boot instructions.
- Use HTTP to deliver large operating system boot files.
- Demonstrate network-based operating system deployment without mounting an installation ISO on the client VM.
- Understand practical network administration, Linux server configuration and OS deployment.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Kali Linux | PXE server operating system |
| Oracle VirtualBox | Virtualized server and client environment |
| PXE | Network-based boot mechanism |
| iPXE | Network bootloader |
| dnsmasq | DHCP and TFTP services |
| DHCP | Automatic IP address allocation |
| TFTP | Initial bootloader and script delivery |
| Nginx | HTTP file delivery |
| Ubuntu Server | Target operating system |

## 3. System Architecture

The project uses two virtual machines connected through an isolated VirtualBox Internal Network.

### Architecture Diagram

```text
                   PHYSICAL HOST
                        |
                   VirtualBox
                        |
              Internal Network: PXE-LAN
                  192.168.56.0/24
                        |
             +----------+----------+
             |                     |
             |                     |
     +---------------+      +---------------+
     |  PXE SERVER   |      |  PXE CLIENT   |
     |               |      |               |
     | Kali Linux    |      | Empty VM      |
     |               |      |               |
     | 192.168.56.10 |      | DHCP Client   |
     |               |      |               |
     +-------+-------+      +-------+-------+
             |                      |
       +-----+------+               |
       |            |               |
    dnsmasq       Nginx             |
       |            |               |
     DHCP/TFTP     HTTP             |
       |            |               |
       +------------+---------------+
                    |
             Network Boot
                    |
              iPXE Bootloader
                    |
             boot.ipxe Script
                    |
             Ubuntu Boot Files
                    |
             Ubuntu Installer
                    |
            Ubuntu Installation
```

### Network Configuration

| Component | Configuration |
|---|---|
| PXE Server OS | Kali Linux |
| PXE Server PXE interface | eth1 |
| PXE Server IP | 192.168.56.10 |
| PXE Client | VirtualBox VM |
| Client IP (example) | 192.168.56.121 |
| Subnet | 255.255.255.0 |
| Network | PXE-LAN |
| DHCP range | 192.168.56.100–192.168.56.150 |
| TFTP port | UDP 69 |
| HTTP port | TCP 80 |

The Kali server uses two network adapters:

- Adapter 1: NAT, for internet access and downloading installation files.
- Adapter 2: Internal Network named `PXE-LAN`, for communication with PXE clients.

The client uses one network adapter connected to the same `PXE-LAN` network.

**Important:** Both machines must use exactly the same Internal Network name. VirtualBox's built-in DHCP server should not also be enabled for this network, because dnsmasq is responsible for DHCP.

## 4. Project Workflow

The complete boot process follows this sequence:

1. The client VM starts and initializes its network adapter.
2. The client broadcasts a DHCP Discover request.
3. The dnsmasq server assigns an IP address and provides PXE boot information.
4. The client downloads `undionly.kpxe` from the TFTP server.
5. iPXE initializes and requests the `boot.ipxe` configuration script.
6. The iPXE script instructs the client to retrieve Ubuntu kernel and initrd files using HTTP.
7. The Ubuntu boot environment starts and accesses the installation image.
8. The Ubuntu installer starts, allowing installation onto the client's virtual disk.

### Why Three Different Components?

**DHCP:** Assigns an IP address and tells the client which bootloader to download.

**TFTP:** Transfers the initial bootloader and iPXE configuration script.

**HTTP:** Transfers larger operating system files more efficiently than TFTP.

---

# 5. Implementation Guide

The following instructions recreate the lab from scratch.

## Requirements

- Computer with sufficient RAM and storage.
- Oracle VirtualBox.
- Kali Linux ISO.
- Ubuntu Server ISO.
- Internet connectivity on the Kali server for downloading required files.

Recommended VM resources:

| Resource | Kali Server | PXE Client |
|---|---:|---:|
| RAM | 4 GB | 4 GB |
| CPU | 2 cores | 2 cores |
| Storage | 25 GB | 25 GB |
| Architecture | 64-bit | 64-bit |

## 6. Create Two Virtual Machines

### VM 1: PXE Server

Create a virtual machine with the following configuration:

- Name: PXE-Server
- OS: Kali Linux
- RAM: 4 GB
- CPU: 2 cores
- Disk: 25 GB
- Install Kali Linux normally.

Configure its network adapters:

**Adapter 1**
- Enable Network Adapter.
- Attached to: NAT.

**Adapter 2**
- Enable Network Adapter.
- Attached to: Internal Network.
- Name: PXE-LAN.
- Adapter Type: Intel PRO/1000 MT Desktop (82540EM).
- Cable Connected: Enabled.

### VM 2: PXE Client

Create another virtual machine:

- Name: PXE-Client.
- RAM: 4 GB.
- CPU: 2 cores.
- Disk: 25 GB.
- Do not install an operating system.
- Leave the virtual hard disk empty.

Network configuration:

- Adapter 1: Internal Network.
- Name: PXE-LAN.
- Adapter Type: Intel PRO/1000 MT Desktop (82540EM).
- Cable Connected: Enabled.

For the `undionly.kpxe` BIOS bootloader used in this project, use legacy BIOS firmware rather than EFI.

The client will obtain its boot files from the PXE server.

---

## 7. Configure the PXE Server Network

Start Kali Linux.

Identify its network interfaces:

```bash
ip -br addr
```

The expected network arrangement is:

```text
eth0    UP    10.0.2.x/24
eth1    UP    192.168.56.10/24
```

The actual NAT address may differ.

Configure the PXE interface with a static IP:

```text
Interface: eth1
IP Address: 192.168.56.10
Subnet Mask: 255.255.255.0
Gateway: Not required on PXE-LAN
DNS: Not required on PXE-LAN
```

The NAT interface provides internet access, while the second interface handles PXE client communication.

Verify:

```bash
ip -br addr
```

## 8. Install Required Packages

Install dnsmasq, Nginx and download utilities:

```bash
sudo apt update

sudo apt install -y dnsmasq nginx wget curl
```

The services have the following responsibilities:

- dnsmasq: DHCP and TFTP.
- Nginx: HTTP file hosting.
- wget: Downloading Ubuntu and bootloader files.
- curl: Testing HTTP connectivity.

## 9. Configure dnsmasq

Create the PXE configuration directory and file:

```bash
sudo mkdir -p /etc/dnsmasq.d

sudo nano /etc/dnsmasq.d/pxe.conf
```

Add the following complete configuration:

```ini
# ==========================================
# AUTOMATED PXE DEPLOYMENT SERVER
# ==========================================

# PXE Network Interface
interface=eth1
bind-interfaces

# Disable DNS functionality
port=0

# ==========================================
# DHCP CONFIGURATION
# ==========================================

dhcp-authoritative

dhcp-range=192.168.56.100,192.168.56.150,255.255.255.0,12h

# DHCP Logging
log-dhcp
log-facility=/var/log/dnsmasq.log

# ==========================================
# TFTP CONFIGURATION
# ==========================================

enable-tftp
tftp-root=/srv/tftp

# ==========================================
# iPXE CLIENT DETECTION
# ==========================================

dhcp-userclass=set:ipxe,iPXE

# Identify HTTP-capable iPXE clients
dhcp-match=set:ipxe-http,175,19

# Initial bootloader for PXE firmware
dhcp-boot=tag:!ipxe-http,undionly.kpxe,,192.168.56.10

# Send boot script to iPXE clients
dhcp-boot=tag:ipxe-http,boot.ipxe,,192.168.56.10
```

Save the file.

### Explanation

- `interface=eth1`: Runs the service on the PXE network interface.
- `bind-interfaces`: Binds dnsmasq to the selected interface.
- `port=0`: Disables DNS functionality.
- `dhcp-authoritative`: Marks dnsmasq as authoritative for the configured DHCP network.
- `dhcp-range`: Defines the range of IP addresses assigned to clients.
- `enable-tftp`: Enables the built-in TFTP server.
- `tftp-root`: Defines the TFTP file directory.
- `dhcp-boot`: Provides the correct boot file based on client capabilities.

The configuration supports the two-stage boot process: initial PXE firmware receives `undionly.kpxe`, and the iPXE client subsequently receives `boot.ipxe`.

## 10. Prepare the TFTP Directory and Bootloader

Create the TFTP directory:

```bash
sudo mkdir -p /srv/tftp
```

Download the iPXE BIOS bootloader:

```bash
sudo wget https://boot.ipxe.org/undionly.kpxe \
-O /srv/tftp/undionly.kpxe
```

Create a test file:

```bash
echo "PXE TFTP SERVER WORKING" | sudo tee /srv/tftp/test.txt
```

Set permissions:

```bash
sudo chmod -R 755 /srv/tftp
```

The directory structure should look like:

```text
/srv/tftp/
    |
    |-- undionly.kpxe
    |-- boot.ipxe
    |-- test.txt
```

## 11. Create the iPXE Boot Script

Create the boot configuration file:

```bash
sudo nano /srv/tftp/boot.ipxe
```

For the initial infrastructure test, use:

```ipxe
#!ipxe

echo ==========================================
echo       AUTOMATED PXE DEPLOYMENT
echo ==========================================

echo PXE Server: 192.168.56.10
echo TFTP Boot Successful!

echo ==========================================
```

This confirms that iPXE can download and execute the script.

For Ubuntu deployment, replace the test script with the following:

```ipxe
#!ipxe

echo ==========================================
echo       UBUNTU NETWORK INSTALLATION
echo ==========================================

echo PXE Server: 192.168.56.10
echo Loading Ubuntu Server Installer...

dhcp || goto failed

kernel http://192.168.56.10/ubuntu/vmlinuz ip=dhcp url=http://192.168.56.10/ubuntu/ubuntu.iso ---
initrd http://192.168.56.10/ubuntu/initrd

boot

:failed
echo Ubuntu network boot failed.
shell
```

This script instructs iPXE to download the Ubuntu kernel and initrd using HTTP and then start the boot process.

---

## 12. Download and Prepare Ubuntu Server

Download the Ubuntu Server installation ISO from the official release repository:

https://releases.ubuntu.com/26.04/

For this project, the target image is Ubuntu Server 26.04.1 LTS, AMD64.

Create an HTTP directory:

```bash
sudo mkdir -p /var/www/html/ubuntu
```

Download the ISO:

```bash
sudo wget -c \
https://releases.ubuntu.com/26.04/ubuntu-26.04.1-live-server-amd64.iso \
-O /var/www/html/ubuntu/ubuntu.iso
```

Mount the ISO:

```bash
sudo mkdir -p /mnt/ubuntu-iso

sudo mount -o loop,ro \
/var/www/html/ubuntu/ubuntu.iso \
/mnt/ubuntu-iso
```

Copy the required boot files:

```bash
sudo cp /mnt/ubuntu-iso/casper/vmlinuz \
/var/www/html/ubuntu/

sudo cp /mnt/ubuntu-iso/casper/initrd \
/var/www/html/ubuntu/
```

The HTTP directory should contain:

```text
/var/www/html/ubuntu/
    |
    |-- ubuntu.iso
    |-- vmlinuz
    |-- initrd
```

Enable and start Nginx:

```bash
sudo systemctl enable --now nginx
```

The client can now retrieve the Ubuntu files using HTTP.

Example URLs:

```text
http://192.168.56.10/ubuntu/vmlinuz

http://192.168.56.10/ubuntu/initrd

http://192.168.56.10/ubuntu/ubuntu.iso
```

---

# 13. Start and Test the PXE Deployment Server

Start both services:

```bash
sudo systemctl enable dnsmasq nginx

sudo systemctl restart dnsmasq
sudo systemctl restart nginx
```

Verify service status:

```bash
sudo systemctl status dnsmasq

sudo systemctl status nginx
```

Check TFTP:

```bash
sudo ss -lunp | grep ':69'
```

Check HTTP:

```bash
curl -I http://192.168.56.10/ubuntu/vmlinuz

curl -I http://192.168.56.10/ubuntu/initrd

curl -I http://192.168.56.10/ubuntu/ubuntu.iso
```

All three HTTP requests should return a successful response.

Monitor DHCP logs:

```bash
sudo tail -f /var/log/dnsmasq.log
```

## 14. Boot the PXE Client

Start the PXE-Client virtual machine.

Ensure that:

- Kali Linux PXE Server is running.
- dnsmasq is active.
- Nginx is active.
- Both VMs are connected to PXE-LAN.
- The client is configured to boot from the network.

The client should automatically perform the following operations:

```text
PXE CLIENT STARTS
        |
        v
DHCP REQUEST
        |
        v
IP ADDRESS ASSIGNED
        |
        v
DOWNLOAD undionly.kpxe
        |
        v
iPXE INITIALIZES
        |
        v
DOWNLOAD boot.ipxe
        |
        v
DOWNLOAD UBUNTU KERNEL
        |
        v
DOWNLOAD INITRD
        |
        v
START UBUNTU INSTALLER
        |
        v
INSTALL UBUNTU
```

Complete the Ubuntu Server installation on the client VM's virtual disk.

**Warning:** Select only the PXE client's virtual disk for installation. Formatting the selected disk will erase its existing contents.

---

# 15. Verification and Testing

The following tests were performed during the project implementation.

### DHCP Verification

The PXE client successfully received an IP address from the configured DHCP range.

Example:

```text
iPXE> dhcp net0

Configuring (net0 ...)...... ok

net0: 192.168.56.121/255.255.255.0
```

### Boot Server Identification

The client received boot-server information:

```text
Next server: 192.168.56.10

Filename: boot.ipxe
```

### TFTP Boot Script Transfer

The client successfully downloaded the boot script:

```text
tftp://192.168.56.10/boot.ipxe... ok
```

### TFTP File Transfer Test

A test file was downloaded:

```text
iPXE> imgfetch tftp://192.168.56.10/test.txt

tftp://192.168.56.10/test.txt... ok
```

Verify the downloaded file:

```text
iPXE> imgstat

test.txt: 24 bytes
```

These results confirm that DHCP allocation, iPXE script delivery and TFTP file transfer were working in the test environment.

The Ubuntu installation stage requires a separate successful boot and installation verification.

---

# 16. Troubleshooting

| Problem | Possible cause | Solution |
|---|---|---|
| Client does not receive IP | DHCP service or network issue | Check dnsmasq and VirtualBox network adapters |
| PXE client cannot find server | Incorrect network configuration | Ensure both VMs use PXE-LAN |
| TFTP file not found | Incorrect file path | Check `/srv/tftp/` |
| TFTP connection fails | TFTP service not listening | Check UDP port 69 |
| iPXE cannot download boot.ipxe | Incorrect DHCP boot configuration | Verify `dhcp-boot` rules |
| HTTP file unavailable | Nginx not running | Check Nginx status |
| Ubuntu boot fails | Incorrect boot file or HTTP path | Verify kernel, initrd and ISO URLs |
| DHCP assigns an unexpected address | Multiple DHCP servers | Disable VirtualBox DHCP on the PXE network |

Useful troubleshooting commands:

```bash
ip -br addr

ip route

sudo systemctl status dnsmasq

sudo systemctl status nginx

sudo ss -lunp

sudo ss -ltnp

sudo cat /etc/dnsmasq.d/pxe.conf

sudo tail -f /var/log/dnsmasq.log

ls -lh /srv/tftp/

ls -lh /var/www/html/ubuntu/
```

---

# 17. Screenshots

Add the project screenshots to a folder named `screenshots` in the GitHub repository.

Suggested structure:

```text
Automated-PXE-Deployment/
|
|-- README.md
|
|-- screenshots/
|     |
|     |-- 01-virtualbox-vms.png
|     |-- 02-server-network.png
|     |-- 03-dnsmasq-configuration.png
|     |-- 04-pxe-client-boot.png
|     |-- 05-tftp-file-transfer.png
|     |-- 06-ubuntu-installer.png
|     |-- 07-ubuntu-installation.png
|
|-- configuration/
      |
      |-- pxe.conf
      |
      |-- boot.ipxe
```

Display the verified PXE client screenshot in this README by saving it as `screenshots/05-tftp-file-transfer.png`:

![Successful PXE boot and TFTP file transfer](screenshots/05-tftp-file-transfer.png)

Add the remaining screenshots as you capture them. Only include the Ubuntu installer and installation screenshots after those stages have actually succeeded.

---

# 18. Skills Demonstrated

- Linux server administration
- Network configuration and troubleshooting
- DHCP configuration and IP address management
- TFTP server configuration
- PXE and iPXE network booting
- HTTP server configuration using Nginx
- Virtualization using Oracle VirtualBox
- Automated operating system deployment concepts
- Linux command-line administration
- Network-based infrastructure provisioning

## 19. Future Improvements

The project can be extended with:

- Automated unattended Ubuntu installation using cloud-init and autoinstall.
- Support for multiple operating system images.
- A centralized PXE boot menu.
- Automated client provisioning.
- Deployment logging and monitoring.
- UEFI PXE boot support.
- Windows PE-based operating system deployment.

## 20. References

- [iPXE Official Documentation](https://ipxe.org/)
- [dnsmasq Documentation](https://thekelleys.org.uk/dnsmasq/doc.html)
- [Ubuntu Server Downloads](https://ubuntu.com/download/server)
- [Ubuntu Release Repository](https://releases.ubuntu.com/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Oracle VirtualBox Documentation](https://www.virtualbox.org/manual/)

---

**Project:** Automated PXE Network Boot & OS Deployment Server

**Environment:** Kali Linux + Oracle VirtualBox

**Objective:** Centralized network-based operating system deployment without physical installation media.

**Author:** Yuvraj Singh
