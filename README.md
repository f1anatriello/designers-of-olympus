# Designers of Olympus: Securing a Virtual Enterprise Network

We took the network of a fictitious company, ACME, running on Proxmox with two OPNsense firewalls, and worked on it in
three stages: we added and attacked IPv6, built the VPNs, then designed the security policy and tested it with real attacks.

Group project (four people) for the Master's course **Practical Network Defense**, Sapienza University of Rome,
A.Y. 2025/26.

![Network topology](docs/img/topology.jpg)

## 1. IPv6, and how to break it

**Addressing.** The network only had IPv4. We added IPv6 with DHCPv6 prefix delegation: the main firewall receives a
`/56`, passes a `/60` to the internal firewall, and each subnet gets its own `/64`. Subnet IDs mirror the IPv4 ones, so
addresses stay readable.

**Attacks.** From a Kali machine on the clients network, using Scapy:

| Attack | Result |
|---|---|
| Forged Neighbor Solicitation / Advertisement | The victim linked the router's address to our MAC. One packet lasted 15–30 seconds; repeating it every second kept most of the traffic flowing to us |
| Same attack with IP forwarding enabled | A working man-in-the-middle: the victim's pings still got replies |
| Rogue Router Advertisement | The victim configured an address from our fake prefix and installed a default route through us |

**What we took from it.** IPv6 neighbour discovery trusts everyone on the local link. RA Guard on the switches is the
practical defence, although fragmented packets can bypass weak implementations.

## 2. VPNs

**Remote access: one OpenVPN instance per role.** We started with a single server and a fixed IP for each user, but every
new user needed their own firewall rules. We moved to four instances, each with its own port, address pool and rules, so
a new user only needs a certificate for the right role.

| Role | Port | External services | DMZ | Servers | Clients |
|---|---|---|---|---|---|
| External | 1194 | ✓ | ✗ | ✗ | ✗ |
| Standard | 1195 | ✗ | ✓ | ✗ | ✗ |
| Power | 1196 | ✗ | ✓ | ✓ | ✗ |
| Admin | 1197 | ✓ | ✓ | ✓ | ✓ |

We checked every row by connecting with each profile and pinging the four networks. Screenshots:
[External](docs/testing/vpn/role_external.png) ·
[Standard](docs/testing/vpn/role_standard.png) ·
[Power](docs/testing/vpn/role_power.png) ·
[Admin](docs/testing/vpn/role_admin.png).

Users authenticate with X.509
certificates issued by an internal certificate authority.

**Between the firewalls: IPsec.** The link is treated as untrusted. IKEv2 with AES-256, SHA-256 and DH group 14, then ESP
in tunnel mode with AES-256-GCM. A capture on the link shows only encrypted packets for IPv4 traffic between the
protected networks:

![ESP packets captured between the two firewalls](docs/img/ipsec_esp_capture.png)

The tunnel as seen by OPNsense: [phase 2 entries](docs/testing/vpn/ipsec_phase2.png),
[security associations](docs/testing/vpn/ipsec_sad.png), [security policies](docs/testing/vpn/ipsec_spd.png).
[Captures of the link](captures).

## 3. Security policy

The policy follows NIST SP 800-41 and starts from **default deny** on every internal interface:

- **Clients** reach the Internet only through the proxy in the DMZ.
- **The DMZ** cannot open connections to the internal networks, so a compromised web server stays contained.
- **The vending machine** is treated as an untrusted IoT device and is cut off from the internal networks.
- **IPv6** from outside is dropped, because the perimeter policy was designed for IPv4 only.

The services were hardened too: Apache redirects HTTP to HTTPS, BIND resolves external names only for internal
networks (so it cannot be used for DNS amplification), and Squid accepts only known sources and ports 80 and 443. Both
firewalls send their logs to Graylog.

### Testing it

| Test | Result | Evidence |
|---|---|---|
| Direct Internet access from a client | Blocked | [screenshot](docs/testing/policy/client_no_direct_internet.png) |
| Client to the DMZ web server through the proxy | Allowed: the proxy opens the tunnel | [curl](docs/testing/policy/client_to_dmz_via_proxy.png) |
| HTTPS web server from a client | Page served | [screenshot](docs/testing/policy/client_https_webserver.png) |
| Vulnerability scanner to the clients network | Allowed, so it can scan | [ping](docs/testing/policy/scanner_reaches_clients.png) |
| `nmap` on the first 1,000 TCP ports from outside | 999 filtered, only port 80 open | [screenshot](docs/testing/attacks/nmap_tcp_from_outside.png) |
| `nmap` on the OpenVPN ports | `open\|filtered`: no answer without a valid certificate | [screenshot](docs/testing/attacks/nmap_openvpn_ports.png) |
| Packets from the clients network with the proxy's address forged as source | All dropped | below |
| ICMP flood against the internal firewall | Peak of 13 Mbps, firewall still working, Graylog alarm raised and sent by email | [traffic](docs/testing/attacks/flood_traffic.png), [email](docs/testing/attacks/flood_email_alert.png) |

![Spoofed packets dropped by the firewall](docs/img/spoofed_packets_dropped.png)

![Graylog alarms during the ICMP flood](docs/img/graylog_flooding_alarm.png)

## What's in this repository

| Path | Content |
|---|---|
| [`scripts/`](scripts) | The Scapy NDP / SLAAC attack demos from part 1, parameterised with documentation addresses |
| [`configs/`](configs) | Hardened service configs: Apache, BIND, Squid, dnsmasq |
| [`firewall/`](firewall) | The OPNsense rule sets of both firewalls, as documented in part 3 |
| [`guides/`](guides) | [Connecting two LANs with Linux](guides/linux-lan-routing.md) — a short `iproute2` practice guide I wrote |
| [`captures/`](captures) | [Packet captures](captures/README.md) of the NDP attacks and of the IPsec link |
| [`docs/`](docs) | Topology diagram and test screenshots |

The full lab reports are not published, because the course reuses its assignments.

## Tools

Proxmox · OPNsense · OpenVPN · IPsec · Scapy · Wireshark · tcpdump · nmap · hping3 · BIND · Squid · Apache · Graylog ·
Greenbone
