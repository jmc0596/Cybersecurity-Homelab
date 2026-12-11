# Lab 04 — Network Recon and Defender Observation

## Overview

This lab adds a second virtual machine — an Ubuntu Server target — to the isolated `lab-isolated` network built in Lab 03, then runs a complete attacker/defender workflow between it and the Kali VM: discover, scan, connect, and verify the activity from the target's own point of view.

The objective was to turn the isolated network into a two-host practice range and to practise the core idea of defensive security: that an action performed by an attacker leaves evidence on the target that the defender can observe and explain.

Everything in this lab happens inside `lab-isolated` (`10.10.10.0/24`). No traffic leaves the isolated network.

---

## Environment

| Component | Details |
|---|---|
| Host operating system | Fedora KDE 44 |
| Attacker VM | `Kali-2026` (hostname `kali-soc`) |
| Attacker address | `10.10.10.101` on `lab-isolated` |
| Target VM | `ubuntu-target` (hostname `juan`) |
| Target operating system | Ubuntu Server 26.04.1 LTS (Resolute Raccoon) |
| Target address | `10.10.10.140` on `lab-isolated` |
| Isolated network | `lab-isolated` (bridge `virbr10`, `10.10.10.0/24`) |
| libvirt connection | `qemu:///system` |

The target also has a second NIC on the libvirt `default` NAT network (`192.168.122.0/24`), used only to download updates and install packages. The lab exercises themselves use only the isolated interface.

### Network design

```text
                 lab-isolated  (10.10.10.0/24, bridge virbr10, no forwarding)
                                        |
            +---------------------------+---------------------------+
            |                                                       |
   Kali-2026 (attacker)                                   ubuntu-target (defender)
   eth0  10.10.10.101                                     enp7s0  10.10.10.140
   MAC 52:54:00:05:e0:12                                  MAC 52:54:00:02:54:d5
                                                          services: 22/ssh, 80/http
```

---

## 1. Building the Ubuntu Target

A new VM was created in virt-manager from the Ubuntu Server installer ISO, with lightweight resources (2 GB RAM, 2 vCPU, ~25 GB disk) since a server needs no desktop. During installation it used the `default` NAT network so the installer and `apt` had internet access. OpenSSH server was installed so the box could be reached over SSH.

After install, its networking was confirmed from inside Ubuntu:

```bash
ip -br addr        # interfaces and IPv4 addresses
ip route           # default route (path to the internet)
ping -c 3 1.1.1.1  # raw internet reachability
getent ahosts ubuntu.com   # DNS resolution
```

All four succeeded, confirming the target was online on the NAT network.

---

## 2. Installing a Web Service (Apache)

A real listening service was installed so the target would have something to discover and observe:

```bash
sudo apt update
sudo apt install apache2
sudo systemctl enable --now apache2    # start now + enable at boot
systemctl status apache2               # confirm active (running)
curl http://127.0.0.1                  # fetch the default page over loopback
```

`curl http://127.0.0.1` returned the Apache2 Ubuntu default page, confirming the server answers on the machine itself before any network test.

---

## 3. Attaching the Target to `lab-isolated`

A second NIC was added on the isolated network, mirroring the dual-NIC pattern used for Kali in Lab 03. On the Fedora host:

```bash
virsh -c qemu:///system shutdown ubuntu-target
virsh -c qemu:///system attach-interface \
  --domain ubuntu-target \
  --type network \
  --source lab-isolated \
  --model virtio \
  --config
virsh -c qemu:///system start ubuntu-target
```

Ubuntu Server's **netplan** (via `systemd-networkd`) brought the new interface up with DHCP automatically, and it received `10.10.10.140` from the Lab 03 DHCP server on `virbr10`. No manual configuration was needed — a contrast with Kali, where a NetworkManager connection profile had to be created by hand.

Two-way reachability on the isolated subnet was then confirmed:

```bash
# from Kali
ping -c 4 10.10.10.140
# from Ubuntu
ping -c 4 10.10.10.101
```

Both directions returned 4/4 replies, 0% loss.

---

## 4. Reconnaissance from Kali

With both hosts on the isolated network, the target was discovered and scanned from Kali using nmap.

```bash
nmap -sn 10.10.10.0/24     # host discovery (no port scan)
nmap 10.10.10.140          # scan the 1000 most common TCP ports
nmap -sV 10.10.10.140      # add service/version detection
```

### Results

Host discovery found three hosts on the isolated network:

| Host | Address | MAC |
|---|---|---|
| Gateway (host bridge) | `10.10.10.1` | `52:54:00:28:b9:60` |
| Ubuntu target (`juan`) | `10.10.10.140` | `52:54:00:02:54:d5` |
| Kali (`kali-soc`) | `10.10.10.101` | (scanning host) |

The service scan found two open ports:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.66 ((Ubuntu))
```

Port 80 is the Apache service installed in section 2 — the loop closed: the service built on the target was discovered and fingerprinted from the attacker machine.

**Note on Layer 2:** nmap printed a MAC address for the gateway and the target but not for Kali itself. MAC addresses are learned via ARP, which only works within the same LAN segment, so nmap can only report the MACs of hosts on the local network — a practical illustration of the Layer-2 concepts in the Cisco Ethernet-frame coursework.

---

## 5. Observing the Attack from the Target (Defender View)

The same activity was then watched from the Ubuntu target, to prove what the attacker's actions look like from the defender's side.

The host's own view of its listening services (compare with nmap's external view):

```bash
ss -tulpn        # listening TCP/UDP sockets and owning programs
```

This showed `:22` (sshd) and `:80` (apache2) — the same two ports nmap found, seen from inside.

A live packet capture was then started on the target, filtered to Kali's address:

```bash
sudo tcpdump -ni any host 10.10.10.101
```

With the capture running, `nmap 10.10.10.140` and `curl http://10.10.10.140` were run again from Kali. The capture recorded three distinct phases.

### Phase 1 — the port scan (closed ports reset)

Each scan probe and its reply:

```text
In  IP 10.10.10.101.47127 > 10.10.10.140.<port>: Flags [S] ...     (SYN from Kali)
Out IP 10.10.10.140.<port> > 10.10.10.101.47127: Flags [R.] ...    (RST from target)
```

A SYN answered by a RST means a **closed port** — matching nmap's "998 closed tcp ports (reset)". Every probe shared one source port and sequence number, the signature of a fast SYN scan.

### Phase 2 — the web request (full TCP + HTTP exchange)

The `curl` produced a complete, clean conversation on port 80:

```text
[S]  Kali -> :80            TCP handshake
[S.] :80 -> Kali
[.]  Kali -> :80
GET / HTTP/1.1              HTTP request
HTTP/1.1 200 OK  (~10 KB)   Apache sends the page
[F.] / [F.]                 graceful close
```

The same request appeared in Apache's log:

```bash
sudo tail -f /var/log/apache2/access.log
# 10.10.10.101 - - [03/Nov/2026:...] "GET / HTTP/1.1" 200 ...
```

One event, two independent records: the raw packets (tcpdump) and the application log entry (Apache).

### Phase 3 — ARP resolution

At the end of the capture, the target resolved Kali's MAC address:

```text
Out ARP, Request who-has 10.10.10.101 tell 10.10.10.140
In  ARP, Reply  10.10.10.101 is-at 52:54:00:05:e0:12
```

This is the IPv4-to-MAC resolution from the Cisco ARP lab, captured on the isolated network. The reply confirms Kali's `eth0` MAC (`52:54:00:05:e0:12`), the same address recorded in Labs 02 and 03.

---

## Evidence

Screenshots are stored in the `screenshots/` folder.

| File | What it shows | Status |
|---|---|---|
| `01-nmap-host-discovery.png` | `nmap -sn` finding the three isolated hosts | Pending capture |
| `02-nmap-service-scan.png` | `nmap -sV` showing ports 22 and 80 with versions | Pending capture |
| `03-ubuntu-ss-listening.png` | `ss -tulpn` on Ubuntu showing sshd and apache2 | Pending capture |
| `04-tcpdump-scan-and-http.png` | tcpdump capture of the scan, HTTP exchange and ARP | Pending capture |
| `05-apache-access-log.png` | the `GET /` entry in Apache's access.log | Pending capture |

---

## Skills Practised

- Building a second VM and attaching it to an existing isolated network.
- The difference between NetworkManager (Kali) and netplan/networkd (Ubuntu Server) for interface configuration.
- Installing and verifying a service (Apache) and confirming it locally before testing across the network.
- Network reconnaissance with nmap: host discovery, port scanning and service/version detection.
- Reading nmap output and relating open ports to running services.
- Capturing and interpreting live traffic with tcpdump from the defender's side.
- Correlating one event across three views: packets, application log, and host sockets.
- Recognising TCP flags (SYN, SYN-ACK, RST, FIN) and an ARP request/reply in a capture.

---

## Limitations

- Only ICMP, a TCP port scan, a single HTTP request and ARP were observed. Many protocols and services were not tested.
- The target had no firewall configured (`ufw` inactive), so all ports behaved as the service state dictated. Hardening and re-testing is a separate exercise.
- tcpdump was read on the CLI; the frames were not yet dissected layer-by-layer in Wireshark (planned as a follow-up using the Cisco lab method).
- The target still has a NAT adapter attached for convenience; for exercises with vulnerable targets it should be disconnected, or IP forwarding confirmed disabled on both VMs, so the two networks cannot be bridged.

---

## Next Steps

- Dissect the capture visually in Wireshark on Kali, expanding Ethernet II / ARP / ICMP frames as in the Cisco labs, and save screenshots.
- Harden the target with `ufw` (default deny, allow 22 and 80), re-scan from Kali, and capture the difference (the cheat-sheet "firewall change" mini-lab).
- Later: host a deliberately vulnerable application on the target and practise enumeration safely within `lab-isolated`.
