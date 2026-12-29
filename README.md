# Cybersecurity Home Lab & Portfolio

Hands-on cybersecurity projects built in my own isolated Proxmox home lab and in course-provided environments. Each project follows the same approach: **build it, test it, secure it, verify it, and document it.**

---

## About Me

I'm working toward an entry-level cybersecurity role, with a long-term goal of becoming a cybersecurity engineer. I learn best by building. My home lab has grown from a single hypervisor into a small network with a hardened managed switch, monitoring and alerting, and secure remote access, and every step is documented here.

- **Training:** TryHackMe (Sec0 complete, Sec1 planned) · ISU / QuickStart cybersecurity bootcamp
- **Background:** WyoTech: Automotive and Diesel Technologies. Years of systematic, hands-on troubleshooting that carries straight into IT and security work.
- **Connect:** [LinkedIn](https://www.linkedin.com/in/cody-brubaker-447a94434/)

---

## Project Index

### Home Lab Projects

| # | Project | Focus |
|---|---|---|
| 00 | [Proxmox Home Lab Setup](./Proxmox%20Cybersecurity%20Home%20Lab%20Setup.md) | Bare-metal hypervisor install, virtual networking, isolated attack lab (Kali + Metasploitable 2) |
| 01 | [Metasploitable 2: vsftpd 2.3.4 Exploit & Remediation](./Lab-01-Metasploitable2-vsftpd-exploit.md) | Recon, exploitation, post-exploitation, password auditing, remediation, verification |
| 02 | [Managed Switch Deployment & Hardening](./Managed_Switch_Setup_Writeup%20%282%29.md) | Firmware management, IP planning, management-plane access control, DHCP snooping, troubleshooting |
| 03 | [Uptime Monitoring, Alerting & Security Control Validation](./Uptime_Kuma_Monitoring_Writeup%20%281%29.md) | LXC containers, Docker, Uptime Kuma, push alerts, failure testing, Tailscale remote access |

### Coursework

| # | Project | Focus | Environment |
|---|---|---|---|
| CS-1 | [Career Simulation 1: Building & Securing a Virtual Network](./Career-Simulation-1-Virtual-Network-Security.md) | Network troubleshooting, documentation, port scanning, packet capture, security recommendations | Bootcamp-provided VirtualBox environment |

### Reference

- [Home Lab Overview](./Homelab_Profile_Public.md): the full hardware, network and project inventory for the lab

---

## Current Lab Architecture

```text
Internet
   |
Home router
   |
MikroTik CSS610 managed switch (hardened, management restricted to 2 ports)
   |
Proxmox VE host (Dell OptiPlex)
   |-- vmbr0: management network
   |      +-- Uptime Kuma container (monitoring + phone alerts, remote access via Tailscale)
   +-- vmbr1: isolated attack lab, no physical uplink
          |-- Kali Linux
          +-- Metasploitable 2
```

---

## Skills Demonstrated

**Infrastructure:** Proxmox VE · virtualization · LXC containers · Docker · Linux administration · managed switching

**Networking:** network segmentation · IP address planning · DHCP · DNS · Tailscale / WireGuard · structured troubleshooting

**Security:** reconnaissance & enumeration (Nmap, SearchSploit) · exploitation (Metasploit) · password auditing (John the Ripper) · remediation & verification · device hardening · least privilege · DHCP snooping · security control validation

**Monitoring:** Uptime Kuma · alerting (ntfy) · failure testing · fault isolation

**Documentation:** technical write-ups · design decisions and trade-offs · lessons learned

---

## Roadmap

Planned projects, in order. Each will get its own write-up when it's complete.

- [ ] Second Proxmox host for defensive tooling *(hardware ordered)*
- [ ] **Wazuh SIEM**: centralized logging, alert triage, detection rules
- [ ] **VLAN segmentation** across both hosts
- [ ] **OPNsense firewall** with Suricata IDS
- [ ] **Windows Active Directory** lab: build it, attack it, detect it with Wazuh

---

## About This Repo

Each project lives in its own file, so this README stays a stable index. New projects get a new row; existing files aren't overwritten.

Addresses and hostnames in my home lab write-ups are generic (for example, `192.168.X.y`), and no credentials, serial numbers or account details are published.

**Disclaimer:** All security testing documented here was performed only against systems I own, or within environments explicitly provided for authorized training. No techniques described were used against systems without authorization.
