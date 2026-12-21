# Career Simulation 1: Building and Securing a Virtual Network

**Role:** IT Subject Matter Expert (simulated)
**Scenario:** A client needs an IT infrastructure upgrade but has a limited budget and no room for new physical hardware. The solution: replace planned hardware purchases with virtual machines, then document the environment and establish a security baseline.

---

## Overview

This project simulates a real-world small-business network build using VirtualBox. It covers environment setup, network troubleshooting, documentation, and an initial security assessment using industry-standard tools (`nmap`, `Wireshark`, `nmcli`, FTP).

**Skills demonstrated:**
- Linux virtual machine installation and network configuration (Netplan / NetworkManager)
- Network troubleshooting and root cause analysis
- User account management
- File transfer protocols and their security implications
- Port scanning and service enumeration (`nmap`)
- Packet capture and analysis (`Wireshark`)
- Writing security recommendations for a non-technical stakeholder

---

## Network Architecture

The environment is split into three security zones behind a central firewall/router:

| Zone | Subnet | Devices |
|---|---|---|
| Trusted | `192.168.0.0/24` | CEO Workstation, Kali (Trusted) |
| DMZ | `10.200.0.8/29` | DNS Server, Web Server |
| Untrusted | `172.30.0.0/24` | Kali (Untrusted) |

All VM network adapters were configured as **Internal Network** in VirtualBox to keep the lab fully isolated from the internet and the host machine.

---

## Task 1 — Build the Virtual Network

Imported and configured six VMs: Router/Firewall, DNS Server, Web Server, CEO Workstation, and two Kali Linux machines (one per trust zone). Verified correct boot order (Router/Firewall → DNS/Web → endpoints) was required for DHCP-dependent machines to receive valid addressing.

---

## Task 2 — Troubleshoot Website Access

**Symptom:** `www.seclab.net` would not load in Firefox on the CEO Workstation.

**Diagnosis process:**
1. Checked current interface config: `ip a` showed a **statically assigned** address (`202.14.15.16/24`) completely outside the Trusted subnet.
2. Confirmed the connection method with `nmcli con show`, which revealed the profile `netplan-enp0s3` was set to `ipv4.method: manual`.
3. Inspected the generated Netplan YAML file to confirm the hardcoded IP, gateway, and DNS values.

**Root cause:** The workstation's NIC had been manually configured with an address, gateway, and DNS server that didn't exist on this network, so it couldn't reach the router, DNS server, or web server at all.

**Fix:**
```bash
sudo nmcli con mod "netplan-enp0s3" ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
sudo nmcli con up "netplan-enp0s3"
```
This switched the interface to DHCP so it could pull correct addressing from the router. A stale DNS entry persisted after the switch and was removed explicitly:
```bash
sudo nmcli con mod "netplan-enp0s3" -ipv4.dns 202.14.15.1
```

**Verification:** `ip a`, `ip route`, and `resolvectl status` confirmed correct addressing; `nslookup www.seclab.net` resolved successfully; the site loaded in Firefox.

| | Before | After |
|---|---|---|
| IP Address | `202.14.15.16/24` | `192.168.0.22/24` |
| Gateway | `202.14.15.1` | `192.168.0.1` |
| DNS Server | `202.14.15.1` | `10.200.0.11` |

**Why `nmcli` instead of editing the YAML directly:** the file is generated and managed by NetworkManager, so a direct edit could be silently overwritten. Using `nmcli` modifies the live configuration and persists correctly on reboot.

---

## Task 3 — Device Documentation

Documented OS, IP configuration, gateway, and DNS server for all three core machines using `ip a`, `ip route`, `cat /etc/resolv.conf` (or `resolvectl status`), and `cat /etc/os-release` (or `/etc/*release*` on older systems).

| | CEO Workstation | Web Server | DNS Server |
|---|---|---|---|
| OS | Ubuntu 24.04.3 LTS | Ubuntu 8.04 "Hardy" | Debian GNU/Linux 13 "Trixie" |
| IP / Prefix | `192.168.0.22` /24 | `10.200.0.12` /29 | `10.200.0.11` /29 |
| Gateway | `192.168.0.1` | `10.200.0.9` | `10.200.0.9` |
| DNS Server | `10.200.0.11` | `10.200.0.11` | `10.0.2.3` |

Notable finding: the Web Server runs **Ubuntu 8.04**, released in 2008 and long past end-of-life, with no further security patches available — a major contributor to the findings in Task 6.

---

## Task 4 — FTP File Transfer

Connected from the CEO Workstation to the Web Server via FTP using provided credentials and retrieved a security policy document:
```bash
ftp 10.200.0.12
ls
get Social-Media-Security-Policy
```
Transfer confirmed via the `226 Transfer complete` response.

---

## Task 5 — User Account Creation

Created a new local user account on the Web Server with `adduser`, and verified the account's presence and configuration in `/etc/passwd`.

---

## Task 6 — Port Scanning (nmap)

Ran `nmap -sV` (service/version detection) against both the DNS and Web servers from the Untrusted Kali machine to establish a security baseline from an outside attacker's perspective.

**DNS Server — minimal, well-configured attack surface:**

| Port | State | Service | Version |
|---|---|---|---|
| 53/tcp | open | domain | ISC BIND 9.20.11 |

**Web Server — significant attack surface (22 open ports):**

| Port | Service | Note |
|---|---|---|
| 21 | ftp | **filtered** by firewall |
| 22 | ssh | outdated OpenSSH 4.7 |
| 23 | telnet | unencrypted remote login |
| 512/513/514 | rexec/rlogin | unencrypted remote access |
| 1524 | bindshell | flagged by nmap as a **known backdoor root shell** |
| 2121 | ftp | second FTP service, **not** blocked by the firewall |
| 3306, 5432 | mysql, postgresql | databases reachable from the untrusted zone |
| 5900 | vnc | legacy remote desktop protocol |
| ... | | plus NFS, Samba, RPC, X11, IRC, and two additional web services |

**Key insight:** port 21 was filtered, but a second FTP service on port 2121 was wide open — demonstrating that block-list-style firewall rules leave gaps. An allow-list approach (permit only what's needed, deny everything else) is more robust.

---

## Task 7 — Packet Capture (Wireshark)

Captured an FTP session between the CEO Workstation and Web Server from the Trusted Kali machine, filtered on `ftp`.

**Finding:** FTP authentication is transmitted entirely in **clear text**. The capture showed both the `USER` and `PASS` commands with full credentials readable directly in the packet payload — concrete, visual proof that FTP provides no confidentiality for login credentials.

---

## Security Recommendations

1. **Replace FTP with SFTP/FTPS** — credentials and file contents are currently transmitted unencrypted.
2. **Upgrade or replace the Web Server** — the OS and nearly every installed service (vsFTPd, Apache, OpenSSH) are past end-of-life with known, unpatched vulnerabilities.
3. **Close unnecessary ports** — the Web Server should expose only 80/443, with SSH access restricted to administrator source IPs.
4. **Restrict database access** — MySQL and PostgreSQL should never be reachable from an untrusted network segment.
5. **Move to allow-list firewall rules** — the current block-list approach left a secondary FTP port completely exposed.
6. **Investigate and close port 1524 immediately** — nmap identified this as a known backdoor root shell signature; this warrants an incident-response-style review, not just a configuration fix.
7. **Encrypt internal (Trusted-zone) traffic** — packet capture demonstrated that an internal actor can trivially sniff cleartext credentials even on the "safe" side of the firewall.

---

## Tools Used

`VirtualBox` · `nmcli` / `Netplan` · `nmap` · `Wireshark` · `FTP` · `Linux CLI` (Ubuntu, Debian, Kali)

---

## Deliverables

- 22-slide presentation documenting all tasks with screenshot evidence
- Recorded walkthrough presentation
- Recorded live demonstration of the resolved website access issue

*Lab credentials and sensitive configuration values have been redacted from this writeup; they were provided as part of a closed training environment and are not reused anywhere else.*
