# Cybersecurity Homelab — Technical Profile and Project History

Last compiled: December 22, 2026 (updated with Uptime Kuma monitoring project)

## 1. Purpose and career context

This is a personally owned cybersecurity training environment used for authorized security testing, network administration, vulnerability assessment, remediation, and professional portfolio development. The owner is pursuing entry-level cybersecurity roles, with a longer-term goal of becoming a cybersecurity engineer. Training includes TryHackMe Sec0 (completed), Sec1 (planned), and the ISU/QuickStart Academy cybersecurity bootcamp (last reported enrollment). The owner also graduated from WyoTech with Automotive and Diesel Technologies certificates.

This document describes the last reported configuration, not a live inventory. Planned projects are explicitly separated from completed work.

## 2. Physical hardware and host

| Component | Last known configuration |
|---|---|
| Server | Dell OptiPlex 3040 SFF |
| CPU | Intel Core i5-6500T, 4 cores / 4 threads |
| RAM | 8 GB |
| Storage | As of December 22, 2026 (`pvesm status`): local (dir) about 68 GB total, about 38 GB free; local-lvm (thin) about 141 GB total, about 112 GB free |
| Memory headroom | `free -h` showed about 6.0 GiB on December 22, 2026; whether the lab VMs were running at the time is unconfirmed |
| Hypervisor | Proxmox VE, installed on bare metal |
| Hostname | pve-host |
| Storage pools | local and local-lvm |
| Remote management | Tailscale installed directly on Proxmox host; MagicDNS enabled |
| Home router/gateway | Arris gateway, 192.168.X.1, router mode (bridge mode disabled) |
| Managed switch | MikroTik CSS610-8G-2S+IN (8 × 1 GbE, 2 × SFP+), SwOS Lite 2.21, identity `lab-switch` |
| Patch panel | Rack patch panel; patch port numbers match switch port numbers |
| Additional device | Raspberry Pi Zero 2 (previously used for OctoPrint); not deployed as a lab network appliance |

Rufus was used to create bootable USB installation media. Current Proxmox version, firmware version, and physical network adapter specifications are not recorded.

## 3. Virtual machines

| VM | Status | Network | Last known IP | Resources / notes |
|---|---|---|---|---|
| Kali Linux | Deployed | vmbr1 | 10.X.X.10/24 | Initially 1 vCPU, 2048 MiB RAM, VirtIO NIC |
| Metasploitable 2 | Deployed | vmbr1 | 10.X.X.20/24 | Imported VMDK, IDE boot disk, static IP; RAM and CPU allocation unconfirmed |
| Ubuntu Server | Planned | Not configured | Not assigned | Intended for Docker and OWASP Juice Shop |
| Metasploitable 3 | Considered | Not configured | Not assigned | Not confirmed deployed |
| uptime-kuma (LXC, CT 102) | Deployed | vmbr0 + Tailscale | 192.168.X.200 (DHCP reservation); Tailscale 100.X.X.X | Unprivileged Debian 13 container with nesting; 1 core, 1024 MiB RAM, 512 MiB swap, 10 GB on local-lvm; Docker CE from Docker's signed repository; runs Uptime Kuma v2 on port 3001; start at boot enabled |

Historical VM setup details: default i440fx machine type, SeaBIOS, and local-lvm storage were used during setup. VM 101 had disk changes from an initial SCSI disk to an imported IDE boot disk. These are historical setup details, not verified current settings. Stable snapshots were created for Kali and Metasploitable 2.

## 4. Network architecture

### Home network and addressing

| Item | Value |
|---|---|
| Home subnet | 192.168.X.0/24 |
| Router/gateway | 192.168.X.1 (Arris) |
| Router DHCP range | 192.168.X.2 – 192.168.X.253 |
| Proxmox host (pve-host) | 192.168.X.6 (DHCP reservation on Arris) |
| MikroTik switch management | 192.168.X.254 (static on switch, outside DHCP range) |
| Uptime Kuma container | 192.168.X.200 (DHCP reservation on Arris) |

Note: .118 was used first, but the Arris kept a stale lease for the switch's old DHCP address and wouldn't allow the reservation, so .200 was used instead.

Possible future change: shrink the DHCP range (for example, end at .199) to reserve .200–.254 for static infrastructure such as a second host or OPNsense. Not yet done.

### Physical cabling

| Switch port | Patch panel port | Connected to | Role |
|---|---|---|---|
| 1 (PoE-in port) | 1 | Arris router LAN | Uplink to home network |
| 2 | 2 | Dell OptiPlex (Proxmox host) | Proxmox vmbr0 / management |
| 3–6 | — | Unused | Reserved (second host, Windows lab, etc.) |
| 7 | — | Unused | Reserved as future port-mirror target for a Suricata sensor |
| 8 | — | Laptop (when needed) | Dedicated management port |
| SFP+ 1–2 | — | Unused | Reserved (e.g., DAC to second host) |

The switch is currently a flat layer-2 switch on the home network with no VLANs configured.

Cable labels (3D printed, December 2026): patch cords (patch panel to switch) have the same short label on both ends, `1 · UPLINK` and `2 · PVE01`. Device cables are labeled at each end with where the other end goes: Arris cable `PP1 · UPLINK` (Arris end) and `ARRIS` (patch panel end); OptiPlex cable `PVE01` (patch panel end) and `PP2 · PVE01` (host end). Planned second host: `3 · PVE02` / `PP3 · PVE02`.

### Virtual networks

- vmbr0: Proxmox management and ordinary home-network/internet connectivity.
- vmbr1: isolated virtual lab bridge, subnet 10.X.X.0/24 (255.255.255.0).
- Kali and Metasploitable 2 communicate on vmbr1 using static IP addresses.
- Lab network was designed without an upstream default gateway or direct home-network/internet access. Kali was intentionally isolated after setup.
- Connectivity between lab VMs was verified using ping and route inspection.
- Tailscale is installed on the Proxmox host, not confirmed installed on Kali. Remote VM console access was verified through the Proxmox management interface.
- MagicDNS was enabled. Public HTTPS certificate setup was intentionally declined to avoid publishing the hostname in public certificate transparency records.
- No direct exposure of vulnerable VMs to the internet is intended. Current firewall rules, host forwarding state, and bridge configuration have not been independently audited.

```text
Internet
   |
Arris router (192.168.X.1)
   |
 switch port 1 / patch 1
MikroTik CSS610 "lab-switch" (192.168.X.254)
   |-- port 2 / patch 2: Proxmox host pve-host (192.168.X.6)
   |        |-- vmbr0: home network / management / internet
   |        |      +-- uptime-kuma container (192.168.X.200:3001)
   |        +-- vmbr1: isolated lab (10.X.X.0/24), virtual only, no physical uplink
   |               |-- Kali Linux       10.X.X.10
   |               +-- Metasploitable 2 10.X.X.20
   +-- port 8: management laptop

Remote laptop --Tailscale--> Proxmox host (MagicDNS)
Remote phone/laptop --Tailscale--> uptime-kuma container (http://uptime-kuma:3001)
```

## 5. Completed projects and exercises

### Project 1 — Bare-metal Proxmox and isolated security lab

- Installed Proxmox on the OptiPlex using Rufus-created bootable USB media.
- Created Kali Linux and Metasploitable 2 VMs; imported the Metasploitable VMDK and configured boot storage.
- Configured Linux bridges, isolated the vulnerable lab, assigned static IP addresses, verified connectivity, and created snapshots.
- Skills: virtualization, Linux administration, virtual networking, IP addressing, network segmentation, troubleshooting and recovery.
- A Markdown build write-up was prepared for the owner's GitHub portfolio, separate from individual security exercises.

### Project 2 — Network reconnaissance and service enumeration

- Used Nmap from Kali against the personally owned Metasploitable 2 VM.
- Identified listening TCP ports during the baseline scan: 21, 22, 23, 25, 53, 80, 111, 139, 445, 512, 513, 514, 1099, 1524, 2049, 2121, 3306, 5432, 5900, 6000, 6667, 8009, 8180.
- Reviewed exposed services and investigated potential vulnerabilities using Searchsploit.
- Skills: reconnaissance, service enumeration, attack-surface assessment, vulnerability research.
- The port list is historical, not a current scan result.

### Project 3 — vsftpd remediation and validation

- Identified vsftpd 2.3.4 on TCP port 21.
- Disabled the FTP service through xinetd configuration on Metasploitable 2.
- Used netstat to verify that port 21 was no longer listening.
- Prepared a separate Markdown remediation write-up for GitHub.
- Outcome: the vulnerable service was disabled, reducing the attack surface. This was service removal/mitigation, not a software patch or proof of full system security.
- Skills: Linux service administration, vulnerability remediation, validation and technical reporting.

### Project 4 — SMB enumeration and access assessment

- Used smbclient to enumerate SMB shares over the isolated network, including anonymous access testing.
- Identified anonymous write permissions on a share.
- Confirmed that ADMIN$, Print$, and /opt required authentication during testing.
- Reviewed share access controls and security implications.
- Skills: SMB enumeration, authentication and authorization, permissions assessment, misconfiguration identification.
- Status: enumeration and permission findings completed; subsequent remediation and validation are not confirmed.

### Project 5 — Secure remote lab management

- Installed Tailscale directly on the Proxmox host and resolved installation and account authentication issues.
- Enabled MagicDNS and verified remote access from another device.
- Verified the ability to launch/access the Kali VM through the Proxmox interface remotely, without adding direct internet access to the isolated guest.
- Skills: VPN/overlay networking, remote administration, DNS, troubleshooting and management-plane separation.

### Project 6 — Managed switch deployment and hardening (December 20, 2026)

- Installed a MikroTik CSS610-8G-2S+IN and performed initial configuration from a directly connected laptop on an isolated link (static 192.168.88.10 → default 192.168.88.1) before connecting it to the home network.
- Changed the default (blank) admin password.
- Upgraded SwOS Lite from 2.18 to 2.21 by manual firmware upload after verifying the model-specific file (`css610g`).
- Checked the router DHCP range (.2–.253) and assigned a static management IP (192.168.X.254) outside it, after confirming the address was unused.
- Troubleshooting: the switch kept a DHCP address (.118) after the static setting was applied. Found it through the router's connected-device list, then confirmed the static address only took effect after a reboot.
- Restricted management access: Allow From 192.168.X.0/24; Allow From Ports limited to port 1 (uplink) and port 8 (management).
- Limited MikroTik Neighbor Discovery to port 8 only, to reduce information disclosure on other ports.
- Enabled DHCP snooping trust on port 1 only, so rogue DHCP servers on other ports are blocked. Verified that DHCP still worked with `ipconfig /release` and `/renew`.
- Moved the Proxmox host onto switch port 2 and verified ping, web UI, and Tailscale/MagicDNS access.
- Configuration backup: recommended; confirm it is saved with lab notes.
- Skills: network device hardening, firmware management, IP address planning, management-plane access control, DHCP security, structured troubleshooting, physical cabling and documentation.
- Status: write-up not yet published.

Related (not yet done): Chrome certificate warning on the Proxmox web UI. Recommended fix is a private lab CA with a custom Proxmox certificate covering the MagicDNS name and Tailscale IP. Not confirmed implemented.

### Project 7 — Uptime monitoring and alerting with Uptime Kuma (December 22, 2026)

- Created an unprivileged Debian 13 LXC container (CT 102) on vmbr0 with nesting enabled for Docker, and gave it a DHCP reservation at 192.168.X.200.
- Installed Docker CE from Docker's signed apt repository, then deployed Uptime Kuma v2 (`louislam/uptime-kuma:2`) with a persistent volume and automatic restart, using the SQLite backend.
- Availability monitors: Internet (ping 1.1.1.1), Arris router (ping), DNS through the router (lookup), Proxmox web UI (HTTPS, with TLS verification ignored because of the self-signed certificate).
- Monitors added later on December 22, 2026: Proxmox via Tailscale (ping `pve-host` over MagicDNS), External DNS (google.com resolved through 1.1.1.1, to compare with router DNS), Proxmox Login Page (HTTP(s) keyword check for `Proxmox`, TLS errors ignored), Proxmox SSH (TCP 22 on 192.168.X.6). Retries set to 1. All four reported up (green) at setup. Certificate expiry notification on the Proxmox Web UI monitor attempted; whether it's enabled or greyed out (because TLS errors are ignored) is unconfirmed.
- Security control monitors (Upside Down Mode, December 22, 2026):
  - Lab Isolation Check: TCP 10.X.X.20:22, alerts if Metasploitable becomes reachable from the home network. The target was first confirmed listening from Kali (`nc -zv 10.X.X.20 22` → open). Port 21 was avoided because vsftpd was disabled in Project 3, so a port-21 check would stay green even if isolation failed. Limitation: only meaningful while Metasploitable is running.
  - Switch Mgmt Lock: ping 192.168.X.254, alerts if switch management becomes reachable from the Proxmox port.
  - Validation test: temporarily added port 2 to the switch's Allow From Ports. The monitor went pending (yellow) on the first result, then down (red) after the retry, and a phone alert arrived. Restoring ports 1 and 8 only returned it to green, and a recovery alert arrived.
- Design decision: removed the switch monitor rather than adding port 2 to the switch's Allow From Ports, keeping switch management unreachable from the Proxmox port. Switch health is inferred from the other monitors, which all pass through it.
- Alerts: ntfy push notifications through ntfy.sh using a random topic name. Chose this over Outlook SMTP because Microsoft has disabled basic SMTP authentication for Outlook.com, and storing a personal email credential on a lab server would have a larger blast radius.
- Failure test: stopped `pveproxy` from the physical console with a 240-second `systemd-run` timer to restart it. The monitor went down at 01:57:18 and the phone alert arrived at 01:58. Other monitors stayed up, isolating the fault. The service recovered and the monitor returned to up at 02:02:18.
- Remote access (December 22, 2026): installed Tailscale 1.106.6 inside the container, after passing `/dev/net/tun` through to the unprivileged container (Resources → Device Passthrough). Container Tailscale IP: 100.X.X.X, MagicDNS name `uptime-kuma`. Verified the dashboard loads at `http://uptime-kuma:3001` over cellular. Verified `tailscale serve status` and `tailscale funnel status` both report no serve config, so nothing is published to the internet. Key expiry left at the default (180 days) unless changed later.
- Recovery notifications: the "up" alert after the pveproxy test was not received on the phone. Recovery alerts did arrive during the later switch-lock test, so notifications work. The first miss was likely a one-time delivery or phone notification issue. Root cause not confirmed (whether the message appears in the ntfy app history hasn't been checked).
- Follow-ups: rotate the ntfy topic (its name appeared in screenshots), consider ntfy access tokens or self-hosting, and restrict port 3001 with the Proxmox firewall.
- Skills: Linux containers, Docker, service monitoring, alerting, failure testing, root-cause isolation, security trade-off analysis.

### Portfolio and documentation

- Created a GitHub repository for homelab write-ups.
- Uses Visual Studio Code to author Markdown documentation.
- Prepared Proxmox build and FTP remediation write-ups; exact repository URL and publication status of each write-up are not recorded.
- Discussed linking GitHub to LinkedIn and identifying relevant project skills.

## 6. Tools used

Proxmox VE, Kali Linux, Metasploitable 2, Rufus, Tailscale, MagicDNS, Nmap, smbclient, netstat, Searchsploit, xinetd, Linux networking utilities, MikroTik SwOS Lite, Windows networking tools (ipconfig, ping), Proxmox LXC containers, Docker, Uptime Kuma, ntfy, systemd (systemctl, systemd-run), GitHub, Markdown, and Visual Studio Code.

## 7. Planned expansion (not completed)

The owner is considering a second OptiPlex or Raspberry Pi 5 to improve job readiness. The most recent recommendation was to prioritize a second x86 OptiPlex (e.g., 7060/7070 SFF, i5-8500 or newer, 32 GB RAM preferred, 16 GB minimum, 512 GB–1 TB SSD) over a Pi for virtualization capacity. No purchase or deployment has been confirmed.

Suggested projects, in approximate priority order:

1. Wazuh SIEM: centralized endpoint logging, alert triage, detection rules and incident response.
2. Windows Server Active Directory and Windows client: domain administration, Group Policy, identity and least privilege.
3. Suricata IDS: network traffic monitoring and alert integration with Wazuh; requires appropriate traffic visibility (e.g., mirroring).
4. Greenbone/OpenVAS: vulnerability scanning, prioritization, remediation and validation.
5. OPNsense: firewall administration, network segmentation and logging.
6. Ubuntu Server with Docker and OWASP Juice Shop: web application security training.
7. Dedicated Raspberry Pi DNS (Pi-hole/Unbound) and separate IDS sensor; owner prefers wired Ethernet. Existing Pi Zero 2 has not been repurposed.
8. End-to-end incident investigation and reporting for GitHub.

Switch-related next steps: design VLANs (management, home, lab) before any lab traffic crosses the switch. On the CSS610, VLAN modes are limited to disabled/optional/strict ("enabled" is unsupported), and strict mode needs VLAN 1 in the VLAN table to keep untagged management access. Making vmbr0 VLAN-aware on the single-NIC OptiPlex should be done at the physical console, not remotely over Tailscale. Port 7 is reserved for port mirroring to a future Suricata sensor.

Proposed division of labor: existing OptiPlex hosts the isolated offensive training environment; a new higher-RAM OptiPlex hosts defensive monitoring and enterprise identity services. Cross-host lab networking must be designed and verified before connecting vulnerable workloads. Keep management, home, and vulnerable networks appropriately separated. A second host is not yet part of the actual lab.

## 8. Guidance for an AI assisting with this lab

- Tailor instructions to a cybersecurity student developing practical, job-relevant skills.
- Assume security exercises are restricted to the owner's authorized lab machines unless stated otherwise.
- Preserve isolation of deliberately vulnerable systems; do not casually add an upstream gateway or expose services publicly.
- Prefer clear, incremental commands, explanations of what they do, validation steps, and safe rollback/snapshot guidance.
- Help convert exercises into professional GitHub Markdown write-ups with objectives, methodology, findings, remediation, verification, and lessons learned.
- Distinguish verified completed work from recommendations and plans. Do not invent hardware upgrades, certifications, employment history, or project results.
- Ask for current configuration or command output when needed; this profile may be outdated.

## 9. Sharing note

Public version. Home network addresses are written as 192.168.X.y, lab addresses as 10.X.X.y, Tailscale addresses as 100.X.X.X, and real hostnames and device names have been replaced with generic names (pve-host, lab-switch). The 192.168.88.x addresses are MikroTik's published factory defaults. This file contains no passwords, credentials, public IP addresses, Tailscale account details, serial numbers, MAC addresses, ntfy topic names or access tokens.
