# IP Addressing Plan

## HQ VLANs

| VLAN | Department | Network | Gateway |
|---:|---|---|---|
| 10 | SOC | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Network Administration | 192.168.20.0/24 | 192.168.20.1 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 |
| 40 | IT Support | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servers | 192.168.50.0/24 | 192.168.50.1 |

## Remote LANs

| Site | Network | Gateway |
|---|---|---|
| Branch | 192.168.60.0/24 | 192.168.60.1 |
| Disaster Recovery | 192.168.70.0/24 | 192.168.70.1 |

## WAN Links

| Link | Network | HQ side | Remote side |
|---|---|---|---|
| HQ–Branch | 10.0.12.0/30 | 10.0.12.1 | 10.0.12.2 |
| HQ–DR | 10.0.13.0/30 | 10.0.13.1 | 10.0.13.2 |

## Servers

| Service | Address |
|---|---|
| DHCP server | 192.168.50.10 |
| DNS/HTTP server | 192.168.50.20 |
| DNS record | `www.securenet.local → 192.168.50.20` |

All addresses are documented from the project configuration. Check the Packet Tracer file if any device-specific host address needs to be confirmed.
