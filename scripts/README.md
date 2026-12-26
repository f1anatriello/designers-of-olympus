# NDP / SLAAC attack demos

Three short Scapy scripts from part 1 of the project, demonstrating that IPv6
Neighbor Discovery trusts anyone on the local link. They were written for a
controlled virtual lab (Practical Network Defense, based on the RIPE NCC IPv6
Security Training) to understand the weaknesses **and the defences against
them** — not to be run against networks you do not own.

| Script | Attack |
|---|---|
| `ndp_ns_spoof.py` | Poison a host's neighbour cache with a forged Neighbor Solicitation |
| `ndp_na_spoof.py` | Same, with an unsolicited Neighbor Advertisement |
| `rogue_ra.py` | Advertise a bogus prefix and default route via a rogue Router Advertisement |

Addresses are placeholders in the RFC 3849 documentation range (`2001:db8::/32`)
and the MACs are dummies; edit the constants at the top before running.

```bash
pip install scapy
sudo python3 ndp_ns_spoof.py
```

## Defences

- **RA Guard** on the Layer-2 switches drops Router Advertisements coming from
  ports that are not the legitimate router. It is the practical mitigation,
  though weak implementations can be bypassed with fragmented packets.
- **SEND** (Secure Neighbor Discovery) signs NDP messages cryptographically,
  but is almost never deployed in practice.
- **Host filtering** (`ip6tables`) can drop Router Advertisements that do not
  come from the known gateway.
