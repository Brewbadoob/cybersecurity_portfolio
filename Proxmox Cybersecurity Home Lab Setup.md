# Proxmox Cybersecurity Home Lab Setup

## Overview

This project documents the setup of an isolated cybersecurity home lab using Proxmox VE.

The lab was built to provide a safe environment for practicing cybersecurity concepts such as:

- Network reconnaissance
- Vulnerability scanning
- Service enumeration
- Linux administration
- Network segmentation
- Vulnerability testing
- System hardening
- Security documentation

The environment currently consists of:

- A Proxmox VE hypervisor
- A Kali Linux virtual machine
- A Metasploitable 2 virtual machine
- An isolated virtual network used only by the lab systems

The lab network was intentionally separated from the normal home network to reduce the risk of exposing vulnerable services to trusted devices.

---

# Hardware

The Proxmox server is installed on a Dell OptiPlex 3040.

## Server Specifications

| Component | Specification |
|---|---|
| System | Dell OptiPlex 3040 |
| Processor | Intel Core i5-6500T |
| Memory | 8 GB RAM |
| Hypervisor | Proxmox VE |
| Attacker VM | Kali Linux |
| Target VM | Metasploitable 2 |

Because the system has limited memory, virtual machines are only powered on when they are needed.

---

# Lab Network Architecture

The lab uses a separate Proxmox Linux bridge for isolation.

```text
                    Home Network
                         |
                     Proxmox Host
                         |
              +----------+----------+
              |                     |
            vmbr0                 vmbr1
       Management/LAN        Isolated Lab
                                    |
                         +----------+----------+
                         |                     |
                       Kali              Metasploitable 2
```

`vmbr0` is used for normal Proxmox management connectivity.

`vmbr1` is used exclusively for the cybersecurity lab.

The isolated bridge does not have a physical network interface attached to it. This prevents the lab virtual machines from directly communicating with devices on the normal home network.

---

# 1. Downloading Proxmox VE

The Proxmox VE ISO was downloaded from the official Proxmox website.

The ISO was then prepared for installation on the physical server using a USB flash drive.

---

# 2. Creating the Bootable USB with Rufus

I used **Rufus** on a Windows computer to create the bootable USB drive used to install Proxmox VE on the Dell OptiPlex server.

## Rufus Process

1. Insert a USB flash drive into the Windows computer.
2. Open Rufus.
3. Select the correct USB flash drive under **Device**.
4. Select the downloaded Proxmox VE ISO under **Boot Selection**.
5. Leave the appropriate partition scheme and formatting options selected.
6. Start the write process.
7. Confirm that the USB drive can be erased.
8. Wait for Rufus to finish writing the Proxmox ISO to the USB drive.

> Creating a bootable USB drive erases the existing contents of the selected USB device.

Once Rufus completed the process, the USB drive was ready to boot the Proxmox server.

---

# 3. Installing Proxmox VE

The Rufus-created USB drive was inserted into the Dell OptiPlex.

The computer was then configured to boot from the USB device.

After booting into the Proxmox installer, I selected:

```text
Install Proxmox VE
```

The installation process included:

1. Selecting the installation drive
2. Accepting the Proxmox license agreement
3. Configuring location and keyboard settings
4. Creating the administrator password
5. Configuring the management network
6. Completing the installation
7. Removing the USB drive
8. Rebooting the server

After the system restarted, Proxmox could be managed from another device through a web browser.

The Proxmox management interface uses:

```text
https://PROXMOX-IP:8006
```

---

# 4. Accessing the Proxmox Web Interface

After installation, I connected to the Proxmox management interface from another computer on the home network.

The web interface provides centralized management for:

- Virtual machines
- Storage
- Networking
- ISO images
- Virtual disks
- System resources
- Snapshots
- Backups

This interface is used for most of the lab configuration.

---

# 5. Creating the Isolated Lab Network

One of the primary goals of this lab was preventing intentionally vulnerable systems from communicating directly with the normal home network.

Metasploitable 2 contains outdated and intentionally vulnerable software, so it should not be placed directly on a trusted network.

To provide isolation, I created a separate Proxmox Linux bridge.

In Proxmox:

```text
Datacenter
   └── Node
        └── System
             └── Network
```

I selected:

```text
Create
   └── Linux Bridge
```

The bridge was named:

```text
vmbr1
```

The bridge was configured with no physical network interface attached.

Example configuration:

```text
Name: vmbr1

IPv4/CIDR:
Gateway:
Bridge Ports:
IPv6/CIDR:
IPv6 Gateway:
```

These fields were intentionally left blank.

The most important configuration is:

```text
Bridge Ports: EMPTY
```

This means that `vmbr1` exists only as a virtual network inside the Proxmox host.

---

# 6. How the Isolated Network Works

A Proxmox Linux bridge behaves similarly to a virtual network switch.

Because Kali and Metasploitable 2 are both connected to `vmbr1`, they can communicate with each other.

However, because `vmbr1` has no physical network interface connected to it, the traffic does not leave the Proxmox server.

The lab network therefore looks like:

```text
Kali
  |
  |
vmbr1
  |
  |
Metasploitable 2
```

The isolated bridge helps prevent the vulnerable lab systems from directly accessing:

- The home router
- Personal computers
- Phones
- Smart devices
- Other trusted devices on the LAN

This provides a safer environment for cybersecurity training.

---

# 7. Downloading Kali Linux

The Kali Linux ISO was downloaded from the official Kali Linux website.

Because Kali was being installed as a virtual machine inside Proxmox, a physical USB drive was not required for the Kali installation.

Instead, the Kali ISO was uploaded directly into Proxmox.

In the Proxmox interface:

```text
Node
   └── local
        └── ISO Images
             └── Upload
```

The Kali Linux ISO was selected and uploaded to the Proxmox server.

---

# 8. Creating the Kali Linux Virtual Machine

A new virtual machine was created from the Proxmox interface.

I selected:

```text
Create VM
```

The Kali ISO was selected as the installation media.

Example VM configuration:

```text
CPU Cores: 2
RAM: 2048-3072 MB
Disk: 20-30 GB
Operating System: Kali Linux
```

The amount of RAM assigned to Kali can be adjusted depending on what other virtual machines are running.

Because the physical server has 8 GB of RAM, resource usage must be managed carefully.

---

# 9. Installing Kali Linux

The Kali VM was started and the normal Kali installation process was completed.

The installation included:

- Language configuration
- Keyboard configuration
- Disk configuration
- User account creation
- Desktop environment installation
- Bootloader installation

After the installation completed, the VM was rebooted and the installation ISO was no longer required.

---

# 10. Connecting Kali to the Isolated Lab Network

After Kali was installed, its virtual network adapter was connected to the isolated Proxmox bridge.

In Proxmox:

```text
Kali VM
   └── Hardware
        └── Network Device
```

The bridge was set to:

```text
vmbr1
```

This placed Kali inside the isolated cybersecurity lab environment.

Kali no longer had direct access to the normal home network through this adapter.

---

# 11. Downloading Metasploitable 2

Metasploitable 2 is an intentionally vulnerable Linux virtual machine designed for security training.

Unlike Kali, Metasploitable 2 is distributed as an already-installed virtual machine rather than a normal installation ISO.

The downloaded package included several files, such as:

```text
Metasploitable.vmdk
Metasploitable.vmsd
Metasploitable.vmx
Metasploitable.vmxf
metasploitable.nvram
```

The important file for the Proxmox installation was:

```text
Metasploitable.vmdk
```

This file contains the Metasploitable virtual hard disk.

---

# 12. Creating the Metasploitable 2 Virtual Machine

A new virtual machine was created in Proxmox to host Metasploitable 2.

Because Metasploitable already contains an installed operating system, an installation ISO was not required.

Example configuration:

```text
CPU: 1 Core
RAM: 512-1024 MB
Network Bridge: vmbr1
```

Metasploitable 2 has very low system requirements compared to modern operating systems, which makes it suitable for a small home lab.

---

# 13. Importing the Metasploitable Virtual Disk

The downloaded `.vmdk` file was transferred to the Proxmox server.

The Proxmox shell was then used to import the existing virtual disk.

The general command format is:

```bash
qm importdisk <VM-ID> Metasploitable.vmdk <storage-name>
```

Example:

```bash
qm importdisk 102 Metasploitable.vmdk local-lvm
```

The following values must be replaced with the correct values for the environment:

```text
102
```

This represents the ID assigned to the Metasploitable virtual machine.

```text
local-lvm
```

This represents the Proxmox storage location where the virtual disk will be imported.

---

# 14. Attaching the Imported Disk

After the import completed, the Metasploitable VM hardware configuration was opened.

In Proxmox:

```text
Metasploitable VM
   └── Hardware
```

The imported drive appeared as an unused disk.

The disk was then attached to the virtual machine.

Because Metasploitable 2 is based on an older Linux distribution, older virtual hardware options may provide better compatibility.

Depending on the environment, the imported disk may be attached using:

```text
IDE
SATA
SCSI
```

The VM boot order was then configured so the imported disk could be used as the primary boot device.

---

# 15. Connecting Metasploitable 2 to the Isolated Network

The Metasploitable virtual network adapter was connected to the same isolated bridge used by Kali.

In Proxmox:

```text
Metasploitable VM
   └── Hardware
        └── Network Device
```

The bridge was set to:

```text
vmbr1
```

The lab environment now contained:

```text
Kali ---------- vmbr1 ---------- Metasploitable 2
```

Both virtual machines could communicate with each other while remaining isolated from the normal home LAN.

---

# 16. Configuring the Lab IP Addresses

Because the isolated lab network does not use the normal home router, DHCP may not automatically assign IP addresses.

Static addresses can be assigned manually.

An example configuration would be:

## Kali

```text
IP Address: 192.168.50.10
Subnet Mask: 255.255.255.0
```

## Metasploitable 2

```text
IP Address: 192.168.50.20
Subnet Mask: 255.255.255.0
```

Both addresses belong to:

```text
192.168.50.0/24
```

A default gateway is not required if the machines only need to communicate with each other inside the isolated network.

---

# 17. Testing Lab Connectivity

After both systems were placed on the isolated network, connectivity could be tested from Kali.

Example:

```bash
ping 192.168.50.20
```

A successful response confirms that Kali can communicate with Metasploitable.

The important goal is that the lab systems can communicate with each other while remaining separated from the normal home network.

---

# Final Lab Architecture

The completed environment looks like this:

```text
                         Internet
                            |
                       Home Router
                            |
                       Home Network
                            |
                       Proxmox Host
                            |
                 +----------+----------+
                 |                     |
               vmbr0                 vmbr1
          Proxmox Management      Isolated Lab
                                       |
                            +----------+----------+
                            |                     |
                          Kali              Metasploitable 2
```

The Proxmox host remains accessible for management through `vmbr0`.

The cybersecurity virtual machines use `vmbr1`.

Because `vmbr1` does not have a physical bridge port, Kali and Metasploitable remain inside the Proxmox environment.

---

# Security Considerations

Metasploitable 2 is intentionally insecure.

It contains outdated software, weak configurations, and known vulnerabilities that are designed for cybersecurity training.

For this reason, several precautions were taken.

## Lab Security Practices

- Metasploitable 2 is connected only to the isolated lab network.
- Kali is connected to the same isolated lab network.
- The lab bridge does not connect directly to the home LAN.
- Vulnerable services are not intentionally exposed to the public Internet.
- Lab virtual machines are powered down when they are not being used.
- Security testing is performed only against systems owned and controlled within the lab.

Network isolation is one of the most important parts of safely operating an intentionally vulnerable environment.

---

# Resource Management

The Dell OptiPlex used for this lab has 8 GB of RAM.

Because multiple virtual machines share the same physical resources, resource allocation must be managed carefully.

The approximate configuration is:

| System | Approximate RAM |
|---|---:|
| Proxmox Host | Remaining system memory |
| Kali Linux | 2-3 GB |
| Metasploitable 2 | 512 MB-1 GB |

Virtual machines that are powered off do not actively consume their configured CPU or RAM.

They continue to use storage space on the server.

This allows the system to host multiple lab machines while only running the ones required for a particular exercise.

---

# Skills Practiced

Building this lab provided hands-on experience with:

- Proxmox VE
- Virtualization
- Rufus
- Bootable USB creation
- Linux virtual machines
- Kali Linux
- Metasploitable 2
- Virtual network bridges
- Network segmentation
- Network isolation
- Static IP addressing
- TCP/IP networking
- Linux administration
- Virtual disk importing
- Resource allocation
- Cybersecurity lab design
- Security documentation

---

# Lessons Learned

## Virtualization

Virtualization allows several different systems to operate on one physical computer.

This makes it possible to build realistic security environments without needing separate physical computers for every system.

---

## Network Segmentation

A vulnerable system should not be placed directly onto a trusted network simply because it is being used for training.

Segmenting vulnerable systems reduces the chance that intentionally insecure services can interact with trusted devices.

---

## Virtual Networking

A Proxmox Linux bridge can function similarly to a virtual network switch.

Virtual machines connected to the same bridge can communicate with each other.

Leaving the bridge disconnected from a physical interface creates a useful isolated environment.

---

## Resource Management

Virtual machines require CPU, RAM, and storage while they are operating.

On systems with limited resources, virtual machines can be powered off when they are not needed.

This allows the available hardware to be used more efficiently.

---

## Documentation

Documenting the setup process is an important part of cybersecurity work.

Good documentation helps:

- Reproduce configurations
- Troubleshoot problems
- Track changes
- Explain technical decisions
- Demonstrate technical knowledge

---

# Future Improvements

Future additions to the home lab may include:

- Ubuntu Server
- Docker
- OWASP Juice Shop
- DVWA
- OWASP WebGoat
- Tailscale
- Secure remote lab access
- Firewall rules between lab networks
- Additional Linux targets
- Windows virtual machines
- Centralized logging
- Intrusion detection
- SIEM testing
- Additional network segmentation

One possible future design is to add an Ubuntu Server VM that provides controlled access to the isolated lab while also hosting vulnerable web applications through Docker.

This would allow the lab to expand into web application security while maintaining separation from the normal home network.

---

# Disclaimer

This environment was created for educational purposes and authorized cybersecurity training.

All vulnerability testing, scanning, enumeration, and security exercises performed in this lab are conducted against systems that are owned and controlled within the lab environment.

Security testing should only be performed against systems for which explicit authorization has been provided.