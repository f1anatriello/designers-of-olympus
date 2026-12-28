# Packet captures

Captured in the lab; open them with Wireshark.

| File | What it shows |
|---|---|
| `ndp-attacks/packet_generation.pcapng` | IPv6 packets built and sent with Scapy |
| `ndp-attacks/ns_na_spoof_single.pcapng` | One forged Neighbor Solicitation / Advertisement |
| `ndp-attacks/ns_na_spoof_repeated.pcapng` | The same attack, repeated to keep the victim's cache poisoned |
| `ndp-attacks/rogue_ra_single.pcapng` | One rogue Router Advertisement |
| `ndp-attacks/rogue_ra_repeated.pcapng` | Repeated rogue Router Advertisements |
| `ipsec/link_esp_only.pcap` | Link between the two firewalls: ESP only |
| `ipsec/link_all_traffic.pcap` | Same link, unfiltered: ESP plus the firewalls' own traffic |
| `ipsec/link_ipv6_ping.pcap` | Same link: an IPv6 ping, in clear because the tunnel covers IPv4 only |
