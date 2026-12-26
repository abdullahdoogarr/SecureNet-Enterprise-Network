# SecureNet — Enterprise Network Infrastructure

A multi-site enterprise network designed, configured, and tested in **Cisco Packet Tracer** for a Computer Networks Lab project.

**Project lead:** Muhammad Abdullah  
**Student ID:** S2025408023  
**Program:** BS Cybersecurity

## Project at a glance

SecureNet connects three locations:
- **Headquarters (HQ):** Departmental VLANs and centralized network services.
- **Branch:** Remote LAN connected to HQ.
- **Disaster Recovery (DR):** Separate remote LAN connected to HQ.

### Main technologies
- VLAN segmentation and 802.1Q router-on-a-stick inter-VLAN routing.
- RIP version 2 dynamic routing between sites.
- Central DHCP with DHCP relay for remote networks.
- DNS and internal HTTP website.
- Basic console/enable access protection on selected HQ devices.

## Network addressing

| Network | Subnet | Gateway |
|---|---|---|
| HQ SOC — VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| HQ Network Admin — VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| HQ HR — VLAN 30 | 192.168.30.0/24 | 192.168.30.1 |
| HQ IT Support — VLAN 40 | 192.168.40.0/24 | 192.168.40.1 |
| HQ Servers — VLAN 50 | 192.168.50.0/24 | 192.168.50.1 |
| Branch LAN | 192.168.60.0/24 | 192.168.60.1 |
| DR LAN | 192.168.70.0/24 | 192.168.70.1 |
| HQ–Branch WAN | 10.0.12.0/30 | .1 / .2 |
| HQ–DR WAN | 10.0.13.0/30 | .1 / .2 |

**Servers**
- DHCP: `192.168.50.10`
- DNS/HTTP: `192.168.50.20`
- Internal hostname: `www.securenet.local`

## Verification summary

The Packet Tracer tests include DHCP address assignment, VLAN/interface inspection, RIP routing, inter-VLAN ping, inter-site ping, DNS resolution, and HTTP website access. Three recorded inter-site ping checks completed with 4 replies and 0% packet loss.

See [Testing and Verification](docs/Testing-and-Verification.md) and the [screenshot evidence index](screenshots/README.md).

## Repository layout

```text
SecureNet-Enterprise-Network/
├── README.md
├── SecureNet- Cybersecuirty Company Enterprise Network.pkt
├── docs/
│   ├── README.md
│   ├── Project-Overview.md
│   ├── IP-Addressing-Plan.md
│   └── Testing-and-Verification.md
└── screenshots/
    ├── README.md
    └── [Packet Tracer evidence images]
```

## Open the simulation

1. Download the `.pkt` file from the repository.
2. Open Cisco Packet Tracer.
3. Open the downloaded project file.
4. Review the topology and use the commands in the testing document to verify devices and services.

## Project scope and limitations

This is an educational simulation. Basic device access protection was configured on R-HQ and S-HQ only; it was not applied to every network device. SSH and a dedicated firewall/ACL policy are not configured in the current version. The project should not be described as a fully hardened production network.

## Documentation

- [Project overview](docs/Project-Overview.md)
- [IP addressing plan](docs/IP-Addressing-Plan.md)
- [Testing and verification](docs/Testing-and-Verification.md)
- [Screenshot evidence](screenshots/README.md)

---
*Computer Networks Lab | SecureNet Enterprise Network*
