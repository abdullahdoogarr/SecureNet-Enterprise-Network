# SecureNet – Enterprise Network Infrastructure

A Cisco Packet Tracer Computer Networks Lab project that connects three enterprise locations: Head Office (HQ), Branch, and Disaster Recovery (DR).

## Project Owner

| Name | Student ID | Role |
|---|---|---|
| Muhammad Abdullah | S2025408023 | Project Lead |

## Network Overview

- **HQ:** Departmental VLANs for SOC, Network Administration, HR, IT Support, and Servers.
- **Branch:** Separate branch LAN connected to HQ through a router.
- **Disaster Recovery:** Separate DR LAN connected to HQ through a router.
- **Routing:** RIP version 2 between HQ, Branch, and DR.
- **Address assignment:** Central DHCP server with relay configured on client-facing router interfaces.
- **Name resolution:** DNS record for `www.securenet.local`.
- **Web service:** HTTP homepage hosted on the DNS/Web server.

## IP Addressing Plan

| Segment | Network | Default Gateway |
|---|---|---|
| HQ – SOC (VLAN 10) | 192.168.10.0/24 | 192.168.10.1 |
| HQ – Network Admin (VLAN 20) | 192.168.20.0/24 | 192.168.20.1 |
| HQ – HR (VLAN 30) | 192.168.30.0/24 | 192.168.30.1 |
| HQ – IT Support (VLAN 40) | 192.168.40.0/24 | 192.168.40.1 |
| HQ – Servers (VLAN 50) | 192.168.50.0/24 | 192.168.50.1 |
| Branch LAN | 192.168.60.0/24 | 192.168.60.1 |
| DR LAN | 192.168.70.0/24 | 192.168.70.1 |
| HQ–Branch WAN | 10.0.12.0/30 | HQ: 10.0.12.1; Branch: 10.0.12.2 |
| HQ–DR WAN | 10.0.13.0/30 | HQ: 10.0.13.1; DR: 10.0.13.2 |

### Servers

- DHCP server: `192.168.50.10`
- DNS/HTTP server: `192.168.50.20`
- DNS A record: `www.securenet.local → 192.168.50.20`

## Verification Performed

The following tests were completed successfully in Packet Tracer:

- DHCP address assignment for HQ, Branch, and DR clients.
- Inter-VLAN and inter-site routing.
- Branch PC to HQ SOC PC ping: 4 received, 0% loss.
- DR PC to HQ SOC PC ping: 4 received, 0% loss.
- Branch PC to DR PC ping: 4 received, 0% loss.
- Website access using `http://www.securenet.local` from HQ, Branch, and DR.

## Repository Structure

- `SecureNet- Cybersecuirty Company Enterprise Network.pkt` — Packet Tracer simulation.
- `docs/` — Project notes and documentation index.
- `screenshots/` — Evidence screenshots from Packet Tracer.

See the [documentation index](docs/README.md) and [screenshot evidence guide](screenshots/README.md) for the recommended organization.

## How to Open

1. Install Cisco Packet Tracer.
2. Download the `.pkt` project file from this repository.
3. Open the file in Packet Tracer.
4. Use the verification commands and tests documented in the project notes.

---
**Course:** Computer Networks Lab  
**Project:** SecureNet – Enterprise Network Infrastructure
