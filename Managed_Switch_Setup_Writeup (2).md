# Managed Switch Deployment and Hardening: MikroTik CSS610

**Date:** December 20, 2026
**Environment:** Personal homelab (Proxmox VE on a Dell OptiPlex, consumer router, rack patch panel)
**Skills shown:** Network device hardening, firmware management, IP address planning, management-plane access control, DHCP security, structured troubleshooting, physical cabling and documentation

> Addresses are written as `192.168.X.y` and device names are generic. No credentials, serial numbers or MAC addresses appear in this write-up.

---

## 1. Objective

Add a managed switch to the homelab as the base for future network segmentation (VLANs) and traffic monitoring (port mirroring), and harden it **before** connecting it to the home network.

Requirements:

- Change all factory defaults before the switch touches the production (home) network
- Give the switch a management address that the router's DHCP can never hand to another device
- Restrict who can reach the switch's management page
- Keep the isolated security lab unaffected

## 2. Hardware

| Item | Details |
|---|---|
| Switch | MikroTik CSS610-8G-2S+IN: 8 × 1 GbE, 2 × SFP+ |
| Operating system | SwOS Lite (web-managed only, no CLI) |
| Router | Consumer ISP gateway in router mode |
| Host | Proxmox VE server (single NIC) |

## 3. Final topology

```text
Router (192.168.X.1)
   |
 patch 1 -> switch port 1 (uplink)
MikroTik CSS610 "lab-switch" (192.168.X.254)
   |-- port 2 -> patch 2 -> Proxmox host (192.168.X.6)
   |                 +-- vmbr1: isolated security lab, virtual only, never leaves the host
   +-- port 8 -> management laptop (when needed)
```

| Switch port | Patch port | Device | Role |
|---|---|---|---|
| 1 | 1 | Router LAN | Uplink |
| 2 | 2 | Proxmox host | Hypervisor / management |
| 3–6 | — | — | Reserved (second host, Windows lab) |
| 7 | — | — | Reserved as future port-mirror target for an IDS sensor |
| 8 | — | Laptop | Dedicated management port |
| SFP+ 1–2 | — | — | Reserved |

Patch panel port numbers match switch port numbers, to make tracing and documentation easier.

### Cable labeling scheme

Each path is two cables: a **device cable** (device to patch panel) and a **patch cord** (patch panel to switch). Labels are 3D printed.

| Cable | Label (end 1) | Label (end 2) |
|---|---|---|
| Router to patch panel 1 (device cable) | At the router: `PP1 · UPLINK` | At the patch panel: `ARRIS` |
| Patch panel 1 to switch port 1 (patch cord) | `1 · UPLINK` | `1 · UPLINK` |
| Switch port 2 to patch panel 2 (patch cord) | `2 · PVE01` | `2 · PVE01` |
| Patch panel 2 to Proxmox host (device cable) | At the patch panel: `PVE01` | At the host: `PP2 · PVE01` |

The rules:

- **Patch cords** carry the same short label on both ends (port number and role). Patch panel and switch numbers match, so the number identifies both ends.
- **Device cables** are labeled at each end with where the other end goes, plus the device's role, so any cable can be traced from either side.
- **Hosts are numbered** (`PVE01`, `PVE02`, …). The planned second Proxmox host gets `3 · PVE02` on its patch cord and `PP3 · PVE02` on its device cable.

<!-- Evidence: add a photo of the labeled rack and patch panel. -->

**Planned:** use two cable or label colors, one for home and management and one for the lab, once VLANs are added.

## 4. Implementation

### 4.1 Initial setup on an isolated link

The switch was configured from a laptop connected **directly** to port 8, with no cable to the router. This kept the default (blank) admin password from ever being exposed on the home network.

- Laptop wired adapter set to a static `192.168.88.10/24`
- Confirmed reachability with `ping 192.168.88.1` (the MikroTik factory default)
- Logged in to the SwOS Lite web interface

### 4.2 Credentials and firmware

1. **Changed the default admin password** (it was blank) to a strong, unique password stored in a password manager.
2. **Upgraded SwOS Lite from 2.18 to 2.21** by manual upload, because the switch had no internet access:
   - Checked that the firmware file was model-specific (`swos-css610g-*`). The PoE variant uses a different `css610p` file, and firmware for another series won't install.
   - Confirmed the new version on the Upgrade tab afterward.

### 4.3 IP address planning

| Item | Value |
|---|---|
| Home subnet | `192.168.X.0/24` |
| Router DHCP range | `.2` – `.253` (almost the whole subnet) |
| Switch management | `192.168.X.254` (static) |

The router's DHCP range left almost no free addresses, so `.254`, the only usable address outside the range other than the router, was chosen for the switch. I confirmed it was unused (`ping` returned "unreachable") before assigning it.

**Future improvement:** shrink the DHCP range (for example, to end at `.199`) to reserve a block of addresses for infrastructure.

### 4.4 Management access restrictions

| Setting | Value | Reason |
|---|---|---|
| Allow From | `192.168.X.0/24` | Only the home network can manage the switch. Future lab networks can't. |
| Allow From Ports | Port 1 (uplink) and port 8 (management) only | Management traffic is refused on every other port, including the Proxmox port |
| MikroTik Neighbor Discovery | Port 8 only | Stops the switch announcing its model and identity on ports that will carry lab traffic |
| DHCP snooping trusted ports | Port 1 only | Only the router can hand out addresses. A rogue DHCP server on any other port is blocked. |

## 5. Troubleshooting

### 5.1 Static IP not taking effect

**Symptom:** after setting the switch to a static `192.168.X.254`, it couldn't be reached at that address (`Destination host unreachable`).

**Investigation:**

1. Link lights on the uplink were on, so the physical layer was fine.
2. The router's connected-device list showed the switch at a **different, DHCP-assigned address** (`.118`), so the static setting wasn't in effect.
3. Logged in at `.118`. The System tab showed **static / `.254`** correctly entered, and **Apply All** had been pressed, but the switch was still answering at `.118`.

**Resolution:** rebooted the switch. It came back at `192.168.X.254`.

**Root cause:** on this SwOS Lite build, the change to address assignment was saved but didn't take effect until the next reboot.

### 5.2 Stale DHCP lease (found later)

The router kept the switch's old `.118` lease after the switch moved to its static address. When a new device later received `.118`, the router refused a reservation for it because it still associated that address with the switch. The workaround was to reserve a different address. The stale lease expires by itself.

## 6. Validation

| Test | Method | Result |
|---|---|---|
| Management reachable from the allowed network | Browser to `http://192.168.X.254` from the laptop | ✅ Login page loaded |
| DHCP works through the switch with snooping enabled | `ipconfig /release` and `ipconfig /renew` on a laptop on port 8 | ✅ Got a `192.168.X.x` address from the router |
| Proxmox works after moving to the switch | `ping` to the host, Proxmox web UI login, Tailscale/MagicDNS access | ✅ All passed |
| Management blocked from the Proxmox port | Uptime Kuma (running on Proxmox) ping to the switch | ✅ Blocked as designed |

**Continuous check (added later):** an Uptime Kuma monitor in Upside Down Mode now alerts if the switch's management interface ever becomes reachable from the Proxmox port. I tested it by temporarily allowing port 2. The monitor went down and sent a phone alert, then recovered once the restriction was restored. *(See the Uptime Kuma monitoring write-up.)*

## 7. Final configuration summary

| Setting | Value |
|---|---|
| Firmware | SwOS Lite 2.21 |
| Admin password | Changed from the blank default |
| Management IP | `192.168.X.254` (static, outside the DHCP range) |
| Management allowed from | `192.168.X.0/24`, ports 1 and 8 only |
| Neighbor discovery | Port 8 only |
| DHCP snooping | Only port 1 trusted |
| VLANs | None yet. The switch is currently flat layer 2. |

<!-- Configuration backup: confirm a SwOS backup file is saved with lab notes, then update this line. -->

## 8. Lessons learned

- **Harden before connecting.** Doing the first setup on an isolated link meant default credentials never touched the home network.
- **Saved isn't the same as applied.** The static IP looked correct in the interface but only took effect after a reboot. Always check behavior, not just what the settings page shows.
- **Use the router as a source of evidence.** Its connected-device list pinpointed the problem (the switch had a DHCP address) faster than guessing.
- **Plan addresses against the DHCP range.** A static IP inside the DHCP range would eventually cause a conflict.
- **Least privilege applies to management planes too.** Restricting which ports and networks can reach management limits the damage if something else on the network is compromised.

## 9. Next steps

- [ ] Confirm and store a configuration backup
- [ ] Design VLANs (management, home, lab). On the CSS610, VLAN modes are limited to disabled, optional and strict, and strict mode needs VLAN 1 in the VLAN table to keep untagged management access.
- [ ] Make the Proxmox bridge VLAN-aware, working at the physical console rather than remotely, since the host has a single NIC
- [ ] Set up port mirroring on port 7 for a future Suricata IDS sensor
- [ ] Connect the planned second host (Wazuh SIEM) on port 3
