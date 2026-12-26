# Connecting two LANs with Linux (`iproute2`)

A short guide I wrote to practise for the Practical Network Defense course. Two LANs, each behind its own router, are
connected through an internal network. A third router is the gateway to the Internet.

```text
lan1pc1, lan1pc2 ── LAN 1 ── r1 ──┐
                                  ├── Internal ── r0 ── Internet
lan2pc1, lan2pc2 ── LAN 2 ── r2 ──┘
```

## 1. Read the topology

Before typing any command, work out:

- how many networks there are;
- how many routers, and how many interfaces each one has;
- which router is the gateway to the Internet;
- which interface faces the LAN and which one the internal network.

Here `eth0` on `r1` and `r2` faces their LAN, and `eth1` on all three routers faces the internal network. `eth0` on `r0` is
already connected to the Internet and must not be changed.

## 2. Plan the subnets

Split the assigned block (`172.16.0.0/16`) into one subnet per network:

| Network | Subnet | Gateway | Hosts |
|---|---|---|---|
| LAN 1 | `172.16.1.0/24` | r1: `172.16.1.1` | lan1pc1: `.2`, lan1pc2: `.3` |
| LAN 2 | `172.16.2.0/24` | r2: `172.16.2.1` | lan2pc1: `.2`, lan2pc2: `.3` |
| Internal | `172.16.254.0/24` | r0: `172.16.254.1` | r1: `.2`, r2: `.3` |

Gateways usually take the first (`.1`) or last (`.254`) address. Either works, as long as you are consistent.

## 3. Configure the PCs

Each PC needs an address, a default gateway and a DNS server. On `lan1pc1`:

```bash
ip addr add 172.16.1.2/24 dev eth0
ip link set eth0 up
ip route add default via 172.16.1.1
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

The others follow the same pattern: `172.16.1.3` on `lan1pc2`, then `172.16.2.2` and `172.16.2.3` with gateway
`172.16.2.1` on LAN 2.

## 4. Configure the routers

Each router needs an address on every interface and a route to the networks it cannot reach directly.

```bash
# r1
ip addr add 172.16.1.1/24 dev eth0
ip addr add 172.16.254.2/24 dev eth1
ip link set eth0 up && ip link set eth1 up
ip route add default via 172.16.254.1
ip route add 172.16.2.0/24 via 172.16.254.3    # LAN 2, straight through r2
```

```bash
# r2
ip addr add 172.16.2.1/24 dev eth0
ip addr add 172.16.254.3/24 dev eth1
ip link set eth0 up && ip link set eth1 up
ip route add default via 172.16.254.1
ip route add 172.16.1.0/24 via 172.16.254.2    # LAN 1, straight through r1
```

```bash
# r0 (do not touch eth0)
ip addr add 172.16.254.1/24 dev eth1
ip link set eth1 up
ip route add 172.16.1.0/24 via 172.16.254.2
ip route add 172.16.2.0/24 via 172.16.254.3
```

## 5. Turn on forwarding

Linux does not forward packets between interfaces by default. On all three routers:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

For Internet access, private addresses also need NAT. If nothing upstream provides it, add it on `r0`:

```bash
iptables -t nat -A POSTROUTING -s 172.16.0.0/16 -o eth0 -j MASQUERADE
```

## 6. Check that it works

```bash
ping 172.16.2.2        # from lan1pc1 to lan2pc1
wget www.google.com    # from any PC to the Internet
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Network is unreachable` | Interface not configured or down | Set the address first, then the route |
| Ping works inside a LAN but not between LANs | Forwarding off or a missing route | Turn on `ip_forward`, check the routes |
| Ping to an Internet address works, `wget` by name fails | No DNS server | Check `/etc/resolv.conf` |
| LANs reach each other but not the Internet | Missing NAT or default route | Check the default routes and step 5 |
| Nothing works on a router | `eth0` and `eth1` swapped | Check with `ip addr show` and reassign |

```bash
ip addr show        # addresses
ip link show        # interface state
ip route show       # routing table
traceroute <IP>     # path of the packets
```
