# SecureNet — IP Addressing Plan

This document summarizes the IPv4 addressing used in the Packet Tracer simulation.

## 1. HQ departmental VLANs

| VLAN ID | Department | Network | Default gateway |
|---:|---|---|---|
| 10 | SOC | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Network Administration | `192.168.20.0/24` | `192.168.20.1` |
| 30 | HR | `192.168.30.0/24` | `192.168.30.1` |
| 40 | IT Support | `192.168.40.0/24` | `192.168.40.1` |
| 50 | Servers | `192.168.50.0/24` | `192.168.50.1` |

All five HQ VLANs use a /24 subnet mask (`255.255.255.0`).

## 2. Remote site LANs

| Site | Network | Default gateway |
|---|---|---|
| Branch | `192.168.60.0/24` | `192.168.60.1` |
| Disaster Recovery | `192.168.70.0/24` | `192.168.70.1` |

## 3. WAN point-to-point links

| Link | Network | HQ interface address | Remote interface address |
|---|---|---|---|
| HQ–Branch | `10.0.12.0/30` | `10.0.12.1` | `10.0.12.2` |
| HQ–DR | `10.0.13.0/30` | `10.0.13.1` | `10.0.13.2` |

The /30 subnets provide two usable IPv4 addresses for each point-to-point connection.

## 4. Central servers

| Service | Address | Purpose |
|---|---|---|
| DHCP server | `192.168.50.10` | Central client address allocation |
| DNS/HTTP server | `192.168.50.20` | Internal name resolution and website hosting |

## 5. DNS record

| Hostname | Record type | Destination |
|---|---|---|
| `www.securenet.local` | A | `192.168.50.20` |

Clients configured to use the internal DNS service can open the website at:

`http://www.securenet.local`

## 6. Addressing notes

- The gateway addresses shown above are the default gateways for their respective LANs or VLANs.
- DHCP relay is used where remote clients need to reach the centralized DHCP server.
- This is the documented addressing plan. Refer to the Packet Tracer file for individual client addresses and interface-level details.
