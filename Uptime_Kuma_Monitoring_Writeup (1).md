# Homelab Uptime Monitoring and Alerting with Uptime Kuma

**Date:** December 22, 2026
**Environment:** Personal homelab (Proxmox VE on a Dell OptiPlex, MikroTik CSS610 managed switch, consumer router)
**Skills shown:** Linux containers, Docker, service monitoring, alerting, failure testing, fault isolation, zero-trust remote access (Tailscale), security control validation, security trade-off analysis

> Addresses are written as `192.168.X.y` and hostnames are generic. No credentials or notification topic names appear in this write-up.

---

## 1. Objective

Add continuous availability monitoring to the homelab, with push alerts to my phone, using only the existing single Proxmox host. Then prove that it works with a controlled failure test and record the results.

Requirements:

- Low resource use (the host has 8 GB of RAM shared with the security lab VMs)
- No change to the isolation of the deliberately vulnerable lab network
- No change to the existing restrictions on switch management access
- Alerting that doesn't require storing a sensitive personal credential on a lab server

## 2. Architecture

```text
Router (192.168.X.1)
   |
 switch port 1 (uplink)
MikroTik CSS610 (192.168.X.254), management allowed only from ports 1 and 8
   |
 switch port 2
Proxmox host (192.168.X.6)
   |-- vmbr0: home / management network
   |      +-- LXC 102 "uptime-kuma" (192.168.X.200)
   |             +-- Docker: Uptime Kuma v2, port 3001
   |             |      +-- alerts -> ntfy.sh -> phone
   |             +-- Tailscale: remote dashboard access for tailnet devices only
   +-- vmbr1: isolated security lab (Kali, Metasploitable 2), not monitored by design
```

| Component | Configuration |
|---|---|
| Container | Unprivileged Debian 13 LXC, nesting enabled, 1 core, 1024 MiB RAM, 512 MiB swap, 10 GB disk |
| Address | DHCP reservation on the router |
| Runtime | Docker CE from Docker's signed apt repository |
| Application | `louislam/uptime-kuma:2`, persistent volume, `--restart=unless-stopped`, SQLite backend |
| Alerts | ntfy push notifications (public ntfy.sh server, random topic name) |

## 3. Implementation

### 3.1 Container

I used an LXC container instead of a full VM because it shares the host's kernel and needs far less memory. The container is **unprivileged**, so root inside it isn't root on the host. **Nesting** is enabled because Docker needs it.

### 3.2 Address assignment

The router hands out addresses across almost the whole subnet, so I gave the container a fixed address with a DHCP reservation.

**Issue found:** the router refused a reservation for the address the container first received. That address had previously been leased to the managed switch before the switch was moved to a static IP, and the router was still holding the stale lease.
**Resolution:** I reserved a different, unused address (`.200`), stopped and started the container to force a new DHCP request, and confirmed the new address with `ip a`.

### 3.3 Docker installation

```bash
apt update && apt upgrade -y
apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian trixie stable" \
  > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
docker run --rm hello-world
```

The `signed-by=` option means apt accepts packages from Docker's repository only if they're signed with Docker's key.

**Issues found while installing:** typos in the commands caused a `404` on the key download and a broken repository line, where the literal text `VERSION_CODENAME` ended up in place of the Debian release name. I found these by reading the exact error output and checking the file with `cat`, then fixed them by writing the release name (`trixie`) directly.

### 3.4 Uptime Kuma

```bash
docker run -d --restart=unless-stopped -p 3001:3001 \
  -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
```

- The `:2` tag follows the v2 release line. The project marks `:latest` as deprecated.
- A named volume keeps the configuration across container updates.
- `docker ps` reported the container as `healthy` within seconds.

### 3.5 Monitors

| Monitor | Type | Target | Purpose |
|---|---|---|---|
| Internet | Ping | `1.1.1.1` | Upstream connectivity |
| Router | Ping | `192.168.X.1` | Local gateway |
| DNS (via router) | DNS | `google.com` resolved through `192.168.X.1` | Name resolution |
| Proxmox Web UI | HTTP(S) | `https://192.168.X.6:8006` | Hypervisor management interface |

The Proxmox monitor ignores TLS errors because Proxmox uses a self-signed certificate. A planned follow-up is a private lab certificate authority, so the monitor can check the certificate properly.

I added these after the first set, to widen coverage and make faults easier to diagnose:

| Monitor | Type | Target | Purpose |
|---|---|---|---|
| Proxmox via Tailscale | Ping | Proxmox MagicDNS name | Checks the remote management route, separate from the local one |
| External DNS | DNS | `google.com` resolved through `1.1.1.1` | Compared with the router DNS monitor, shows whether a DNS fault is local or upstream |
| Proxmox Login Page | HTTP(s) – Keyword | `https://192.168.X.6:8006`, keyword `Proxmox` | Catches a server that answers with an error page instead of the login screen |
| Proxmox SSH | TCP Port | `192.168.X.6:22` | Watches the backup management path |

Each monitor uses **one retry** before alerting, which cuts false alarms from a single dropped packet. All four reported up at setup.

### 3.6 Security control monitors (Upside Down Mode)

Uptime Kuma's **Upside Down Mode** flips a monitor so it alerts when a target **becomes reachable**. I used it to keep checking that two security controls stay in place:

| Monitor | Type | Target | Alerts when |
|---|---|---|---|
| Lab Isolation Check | TCP Port | `10.X.X.20:22` (Metasploitable 2) | The isolated vulnerable lab becomes reachable from the home network |
| Switch Mgmt Lock | Ping | `192.168.X.254` | Switch management becomes reachable from the Proxmox port |

**Making sure the check is meaningful.** A check that can never fail proves nothing. Before building the lab isolation check, I confirmed from Kali, inside the lab, that the target service was really listening:

```bash
nc -zvn 10.X.X.20 22    # -> 22 (ssh) open
```

I deliberately did **not** use port 21. I had disabled vsftpd on that host in an earlier remediation project, so a port-21 check would stay green even if isolation failed.

**Known limitation:** the isolation check only proves anything while Metasploitable is running. If it's powered off, the check stays green regardless.

The Switch Mgmt Lock monitor replaces the plain switch monitor I removed earlier (section 4.1). Instead of an always-red availability check, it's now an always-green check that the switch's management restriction is still in place.

### 3.7 Secure remote access with Tailscale

To reach the dashboard away from home without opening any ports on the router, I joined the container to my Tailscale network (tailnet).

1. **Passed the TUN device through to the container.** Unprivileged containers can't create VPN interfaces by default. In Proxmox: *CT → Resources → Add → Device Passthrough → `/dev/net/tun`*, then a full stop and start. Checked with `ls -l /dev/net/tun` (character device `10, 200`).
2. **Installed Tailscale** with the official installer, which adds Tailscale's signed apt repository, and authenticated the device with `tailscale up`.
3. **Checked access** from a phone on cellular data (Wi-Fi off) at `http://uptime-kuma:3001`, using MagicDNS.
4. **Confirmed nothing is public:**

```bash
tailscale serve status    # -> no serve config
tailscale funnel status   # -> no serve config
```

Plain HTTP is acceptable here because Tailscale encrypts all traffic end to end with WireGuard. I deliberately avoided **Tailscale Funnel**, which would publish the dashboard to the internet, and **HTTPS Serve**, which needs a public certificate and so would put the hostname in public certificate transparency logs.

**Key expiry trade-off:** Tailscale makes devices sign in again every 180 days by default. Leaving it on means a stolen device key stops working on its own. Turning it off avoids losing remote access when the key expires. Monitoring and alerts don't depend on Tailscale, so expiry affects only remote viewing of the dashboard.

## 4. Security design decisions

### 4.1 Not monitoring the switch directly

A ping or HTTP monitor for the switch showed it as down. That was expected: switch management is limited to port 1 (uplink) and port 8 (management laptop), and the monitoring container sits behind port 2.

I chose **not** to add port 2 to the switch's management allow list. Keeping switch management unreachable from the Proxmox port means a misconfiguration in a lab VM can't give it a path to the switch. Switch health is still covered indirectly, because every other check passes through the switch. If the Internet, Router and DNS monitors all fail at once, the switch is the likely cause.

I removed the permanently red monitor instead of leaving it, to avoid **alert fatigue**, where people learn to ignore red.

### 4.2 Not monitoring the vulnerable lab

The Kali and Metasploitable VMs sit on an isolated bridge with no route to the home network. Monitoring them would mean connecting the monitoring container to that bridge, which would weaken the isolation. Proxmox already reports whether those VMs are running.

### 4.3 Alerting: ntfy instead of email

| Option | What gets stored on the server | Worst case if the server is compromised |
|---|---|---|
| SMTP with a personal Outlook account | An email account credential | Phishing sent as me, mailbox access, account resets |
| ntfy with a random topic | A hard-to-guess topic name | Lab alerts read or spoofed |

Outlook.com also no longer accepts basic SMTP authentication from third-party apps. I chose ntfy for its smaller **blast radius**. Planned hardening: an ntfy access token or a self-hosted ntfy server.

## 5. Validation: controlled failure test

### 5.1 Method

I stopped the Proxmox web service (`pveproxy`) from the physical console, with an automatic restart scheduled **before** the stop so the system would recover without anyone stepping in:

```bash
systemd-run --on-active=240 systemctl start pveproxy && systemctl stop pveproxy
```

Running it from the physical console avoided losing the session, since the Proxmox web shell itself runs through `pveproxy`. VMs, containers and remote access were not affected.

### 5.2 Timeline

| Time | Event |
|---|---|
| ~01:56 | `pveproxy` stopped, 240-second restart timer scheduled |
| 01:57:18 | Uptime Kuma marked Proxmox Web UI **down** (`timeout of 48000ms exceeded`) |
| 01:58 | High-priority ntfy alert received on the phone |
| 01:57–02:02 | Router, DNS and Internet monitors stayed **up**, isolating the fault to one service |
| ~02:00 | Service restarted by the timer |
| 02:02:18 | Monitor returned to **up** (`200 - OK`) |

### 5.3 Findings

- **Detection worked.** The failure was detected about a minute after the service stopped, and the alert reached the phone.
- **Fault isolation worked.** The pattern of monitors (one down, the rest up) pointed straight at the failed service, not at the network or host.
- **Measured vs. actual downtime.** The monitor recorded about 5 minutes of downtime against about 4 minutes of actual outage. The difference comes from the 60-second check interval and the 48-second timeout. Shorter intervals detect faster, at the cost of more traffic and more false alarms on brief glitches.
- **Recovery notification: missed once, then confirmed working.** The dashboard showed the recovery, but the "up" push alert for this test didn't appear on the phone. Recovery alerts were delivered during the later security control test (section 5.4), so the notification setup works. The first miss was most likely a one-time delivery or phone notification issue. *Root cause not confirmed.*

### 5.4 Security control test: switch management lock

**Method:** I temporarily weakened the control on purpose by adding port 2 to the switch's management allow list, watched the monitor, then restored the original setting.

| Step | Monitor state | Alert |
|---|---|---|
| Baseline (ports 1 and 8 only) | Green (unreachable, as intended) | — |
| Port 2 allowed | **Yellow (pending)** on the first successful ping | — |
| Retry confirmed reachable | **Red (down)** | Phone alert received |
| Port 2 removed again | Green | Recovery alert received |

**Findings:**

- The check caught a weakened security setting within about two check intervals.
- The yellow pending state shows the retry setting at work: one result alone isn't enough to alert, which cuts false alarms without missing a real change.
- Both the problem alert and the recovery alert reached the phone.

<!-- Evidence: add screenshots of the dashboard (down and recovered), the phone alert, and the event log. Blur the ntfy topic name in every screenshot. -->

## 6. Lessons learned

- Read the exact error output. A `404` and a broken repository line both came from small typos, and the error messages pointed straight at them.
- A router can hold a stale DHCP lease after a device moves to a static IP. Know how to work around it, not just how to configure it.
- Monitoring design is security design: what you choose *not* to monitor (the vulnerable lab, the restricted switch) can matter as much as what you do.
- Schedule automatic recovery before breaking something on purpose.
- Monitoring can check security controls, not just uptime. Make sure every check can actually fail. A probe aimed at a service you already disabled would always pass and prove nothing.

## 7. Next steps

- [x] Confirm recovery notifications work (confirmed in the section 5.4 test)
- [ ] Check the ntfy history to explain the one missed recovery alert
- [ ] Rotate the ntfy topic (it appeared in screenshots) and add an access token
- [ ] Restrict access to port 3001 with the Proxmox firewall
- [ ] Set up a private lab certificate authority and turn on TLS checking for the Proxmox monitor
- [ ] Add a Push monitor (cron script on the Proxmox host) to alert on low disk space and on the host going silent
- [ ] Add a public status page in Uptime Kuma
- [ ] Bring the planned Wazuh host under monitoring when it's deployed
