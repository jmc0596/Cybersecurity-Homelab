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

![nmap -sn finding the gateway, target and Kali on lab-isolated](screenshots/01-nmap-host-discovery.png)

The service scan found two open ports:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.66 ((Ubuntu))
```

![nmap -sV showing OpenSSH on 22 and Apache 2.4.66 on 80](screenshots/02-nmap-service-scan.png)

Port 80 is the Apache service installed in section 2 — the loop closed: the service built on the target was discovered and fingerprinted from the attacker machine.

**Note on Layer 2:** nmap printed a MAC address for the gateway and the target but not for Kali itself. MAC addresses are learned via ARP, which only works within the same LAN segment, so nmap can only report the MACs of hosts on the local network — a practical illustration of the Layer-2 concepts in the Cisco Ethernet-frame coursework.

---

## 5. Observing the Attack from the Target (Defender View)

The same activity was then watched from the Ubuntu target, to prove what the attacker's actions look like from the defender's side.

### Listening sockets

The host's own view of its listening services (compare with nmap's external view):

```bash
sudo ss -tlpn    # listening TCP sockets, numeric ports, owning process
```

`sudo` is needed for the Process column: only root can see which program owns another user's socket. The output shows `:22` owned by `sshd` (opened by `systemd` through socket activation) and `:80` owned by three `apache2` worker processes — the same two ports nmap found, seen from inside.

![sudo ss -tlpn showing sshd on port 22 and apache2 on port 80](screenshots/03-ubuntu-ss-listening.png)

### Packet capture

A first live capture (`sudo tcpdump -ni any host 10.10.10.101`) during `nmap -sV` recorded **2,627 packets** — too many to read on one screen, because version detection sends many probes. The capture was therefore repeated with a small, deliberate set of actions and saved to a file:

```bash
# on Ubuntu: capture only the isolated interface, write to a file
sudo tcpdump -ni enp7s0 -w ~/lab04.pcap host 10.10.10.101

# on Kali
sudo ip neigh flush dev eth0                 # clear the ARP cache to force a fresh ARP exchange
sudo nmap -p 22,80,443 10.10.10.140          # SYN scan of two open ports and one closed port
curl -s -o /dev/null http://10.10.10.140     # one real web request

# on Ubuntu, after Ctrl+C
tcpdump -nr ~/lab04.pcap                      # read the saved capture back
```

Capturing on `enp7s0` instead of `any` records real Ethernet frames (`link-type EN10MB`) rather than the Linux "cooked" pseudo-header, so the file keeps the MAC addresses for later analysis in Wireshark. The capture held **28 packets, 0 dropped**, and shows four phases.

![tcpdump reading lab04.pcap: ARP, SYN scan, HTTP exchange and connection close](screenshots/04-tcpdump-scan-and-http.png)

#### Phase 1 — ARP resolution

```text
ARP, Request who-has 10.10.10.140 tell 10.10.10.101
ARP, Reply 10.10.10.140 is-at 52:54:00:02:54:d5
...
ARP, Request who-has 10.10.10.101 tell 10.10.10.140
ARP, Reply 10.10.10.101 is-at 52:54:00:05:e0:12
```

Because Kali's ARP cache had been flushed, Kali had to ask for the target's MAC before sending anything. A few seconds later the target confirmed Kali's MAC in the other direction. Both MACs match those recorded earlier (`52:54:00:02:54:d5` for the target, `52:54:00:05:e0:12` for Kali's `eth0`).

Kali's `who-has 10.10.10.1` requests also appear, but with no reply: ARP requests are broadcast, so the target sees them, while the gateway's reply is unicast straight to Kali and never passes the target's interface.

#### Phase 2 — the SYN scan

```text
10.10.10.101.53938 > 10.10.10.140.80:  Flags [S],  seq 2272437517
10.10.10.101.53938 > 10.10.10.140.22:  Flags [S],  seq 2272437517
10.10.10.101.53938 > 10.10.10.140.443: Flags [S],  seq 2272437517
10.10.10.140.80  > 10.10.10.101.53938: Flags [S.]          (open: SYN-ACK)
10.10.10.140.22  > 10.10.10.101.53938: Flags [S.]          (open: SYN-ACK)
10.10.10.140.443 > 10.10.10.101.53938: Flags [R.]          (closed: RST)
10.10.10.101.53938 > 10.10.10.140.80:  Flags [R]           (Kali aborts)
10.10.10.101.53938 > 10.10.10.140.22:  Flags [R]           (Kali aborts)
```

- All three probes share **one source port and one sequence number** — the fingerprint of nmap's SYN scan, which crafts raw packets rather than using normal sockets (hence `sudo`).
- **Open ports (22, 80)** answer with SYN-ACK. Kali replies with RST instead of completing the handshake — a "half-open" scan. No connection is ever established, so neither sshd nor Apache logs anything.
- **Closed port (443)** answers with RST immediately — the same response behind nmap's "998 closed tcp ports (reset)" in section 4.

#### Phase 3 — the web request (full TCP + HTTP exchange)

```text
[S]  Kali -> :80                     TCP handshake
[S.] :80 -> Kali
[.]  Kali -> :80
[P.] GET / HTTP/1.1  (76 bytes)      HTTP request
[P.] HTTP/1.1 200 OK (7240 bytes)    Apache sends the page
[P.] HTTP        (3687 bytes)
```

Unlike the scan, this is a complete connection, so Apache handles and logs it.

#### Phase 4 — connection close

```text
[F.] Kali -> :80     Kali finishes
[F.] :80 -> Kali     target finishes
[.]  Kali -> :80     final ACK
```

A graceful FIN/FIN/ACK teardown, in contrast with the RSTs used by the scan.

### Apache access log

```bash
tail -n 5 /var/log/apache2/access.log
```

![Apache access.log showing nmap NSE probes and the curl GET request](screenshots/05-apache-access-log.png)

The last line is the request from the capture:

```text
10.10.10.101 - - [11/Dec/2026:16:45:36 +0000] "GET / HTTP/1.1" 200 10927 "-" "curl/8.22.0"
```

The same timestamp (16:45:36) appears in the tcpdump output, and the logged response size, **10927 bytes**, equals the two data packets in the capture (7240 + 3687). This is one event with two independent records: the raw packets (tcpdump) and the application log entry (Apache).

The lines above it come from the earlier `nmap -sV` scan (15:58:27) and show what version detection looks like to a defender: requests for `/nmaplowercheck…`, `/sdk`, `/HNAP1` and `/evox/about`, with the user agent `Nmap Scripting Engine`. The SYN scan in Phase 2 left **no** log entry at all, because it never completed a connection — only the packet capture saw it.

---

## Evidence

Screenshots are stored in the `screenshots/` folder. The raw packet capture from section 5 is saved as [`captures/lab04.pcap`](captures/lab04.pcap) (28 packets) and can be opened directly in Wireshark or read with `tcpdump -nr`.

| File | What it shows |
|---|---|
| `01-nmap-host-discovery.png` | `ip -br addr` on Kali, then `nmap -sn` finding the three isolated hosts |
| `02-nmap-service-scan.png` | `nmap -sV` showing ports 22 and 80 with versions |
| `03-ubuntu-ss-listening.png` | `sudo ss -tlpn` on Ubuntu showing sshd and apache2 |
| `04-tcpdump-scan-and-http.png` | `lab04.pcap` read back: ARP, SYN scan, HTTP exchange and close |
| `05-apache-access-log.png` | nmap NSE probes and the curl `GET /` entry in Apache's access.log |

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
- Telling a half-open SYN scan apart from a full connection, and knowing which one reaches the application log.
- Saving a capture to a file (`-w`) and reading it back (`-r`) to keep evidence small and reviewable.

---

## Limitations

- Only ICMP, TCP port scans, a single HTTP request and ARP were observed. Many protocols and services were not tested.
- The target had no firewall configured (`ufw` inactive), so all ports behaved as the service state dictated. Hardening and re-testing is a separate exercise.
- tcpdump was read on the CLI; the saved `lab04.pcap` frames were not yet dissected layer-by-layer in Wireshark (planned as a follow-up using the Cisco lab method).
- The target still has a NAT adapter attached for convenience; for exercises with vulnerable targets it should be disconnected, or IP forwarding confirmed disabled on both VMs, so the two networks cannot be bridged.

---

## Next Steps

- Dissect the capture visually in Wireshark on Kali, expanding Ethernet II / ARP / ICMP frames as in the Cisco labs, and save screenshots.
- Harden the target with `ufw` (default deny, allow 22 and 80), re-scan from Kali, and capture the difference (the cheat-sheet "firewall change" mini-lab).
- Later: host a deliberately vulnerable application on the target and practise enumeration safely within `lab-isolated`.
