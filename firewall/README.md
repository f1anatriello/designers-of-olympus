# OPNsense firewall rules

The per-interface rule sets of the two firewalls, as documented in part 3.
Every interface ends with an implicit **default deny**, so only what is listed
is allowed. Rules are evaluated top to bottom, first match wins.

**Aliases**

| Alias | Resolves to |
|---|---|
| `ACME_INTERNAL` | Servers `100.100.1.0/24` + Clients `100.100.2.0/24` |
| `HOST_WEB` | `100.100.6.2` (web server) |
| `HOST_PROXY` | `100.100.6.3` (proxy) |
| `HOST_GRAYLOG` | `100.100.1.10` (Graylog) |

## Main router-firewall

### WAN
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | IPv4 TCP | * | `HOST_WEB` | 443 | NAT to DMZ web server (HTTPS) |
| Pass | IPv4 TCP | * | `HOST_WEB` | 80 | NAT to DMZ web server (HTTP) |
| Pass | IPv4 TCP | * | `HOST_PROXY` | 3128 | NAT to DMZ proxy |
| Pass | IPv4 UDP | * | WAN address | 1194–1197 | Allow OpenVPN road warriors |
| Block | IPv6 | * | * | * | NIST policy — drop ingress IPv6 |
| Block | IPv4 | * | * | * | Default deny (implicit) |

### DMZ
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | IPv4 TCP | `HOST_GRAYLOG` | * | * | Graylog to DMZ net |
| Block | IPv4 | DMZ net | `ACME_INTERNAL` | * | Prevent DMZ from reaching internal nets |
| Pass | IPv4 TCP | `HOST_PROXY` | * | 80, 443 | Allow proxy to access Internet |
| Pass | IPv4 | `HOST_WEB` | Ext. clients net | * | Allow web server to connect out |
| Block | IPv4+6 | * | * | * | Default deny (implicit) |

### EXTERNAL_CLIENTS
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Block | IPv4 | Ext. clients net | `ACME_INTERNAL` | * | Block IoT from reaching company nets |
| Pass | IPv4 TCP | * | `HOST_WEB` | 443 | Allow traffic to web server (HTTPS) |
| Block | IPv4+6 | * | * | * | Default deny (implicit) |

### INTERNAL (towards the trunk)
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | IPv4+6 | `ACME_INTERNAL` | * | * | Allow outbound from internal networks |
| Block | IPv4+6 | * | * | * | Default deny (implicit) |

## Internal router-firewall

### EXTERNAL (towards the Main firewall)
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | IPv4 | `10.10.4.0/24` | * | * | Allow admin VPN range inbound |
| Pass | IPv4 | `10.10.3.0/24` | Servers net | * | Allow power-user VPN range to Servers |
| Pass | IPv4 | Clients net | DMZ net | * | Allow Clients to reach the DMZ |
| Pass | IPv4 TCP/UDP | `HOST_PROXY` | `HOST_GRAYLOG` | 514 | Proxy syslog to Graylog |
| Block | IPv4+6 | * | * | * | Default deny (implicit) |

### SERVERS
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | IPv4+6 | Servers net | * | * | Allow Servers outbound Internet access |
| Block | IPv4+6 | * | * | * | Default deny (implicit) |

### CLIENTS
| Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|
| Pass | IPv4 | Clients net | `HOST_PROXY` | * | Allow Clients to use the DMZ proxy |
| Pass | IPv4+6 TCP/UDP | Clients net | `HOST_GRAYLOG` | 514 | Syslog (Clients → Graylog) |
| Pass | IPv4+6 | Clients net | Servers net | * | Allow Clients to reach Internal Servers |
| Pass | IPv4 TCP | Clients net | `HOST_WEB` | 80 | Allow Clients to web server (HTTP) |
| Pass | IPv4 TCP | Clients net | `HOST_WEB` | 443 | Allow Clients to web server (HTTPS) |
| Block | IPv4+6 | * | * | * | Default deny (implicit) |
