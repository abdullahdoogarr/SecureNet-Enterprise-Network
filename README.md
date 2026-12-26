<div align="center">

# SecureNet
### Enterprise Network Infrastructure

**A multi-site enterprise network simulation built with Cisco Packet Tracer**

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-00A86B?style=for-the-badge&logo=cisco&logoColor=white)](https://www.netacad.com/cisco-packet-tracer)
[![Networking](https://img.shields.io/badge/Domain-Computer%20Networks-111827?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Project-Completed-16A34A?style=for-the-badge)](#)

**Project Lead:** Muhammad Abdullah  
**Program:** BS Cybersecurity

</div>

---

## Overview

SecureNet is an educational enterprise network designed and tested in **Cisco Packet Tracer**. It connects three locations—Headquarters (HQ), a Branch office, and a Disaster Recovery (DR) site—using routed WAN links, departmental VLANs, and centralized network services.

The project demonstrates how a small enterprise can organize departments, provide communication between locations, assign IP addresses automatically, and host an internal website.

## Network topology

The logical topology below shows the three-site design and the main network connections.

<p align="center">
  <img src="screenshots/Complete%20Logical%20Topology.png" alt="SecureNet complete logical network topology" width="100%">
</p>

## Website preview

The internal website is hosted on the DNS/HTTP server and is accessed through the local hostname `www.securenet.local`.

<p align="center">
  <img src="screenshots/Website%20Access.png" alt="SecureNet internal website opened in a client browser" width="85%">
</p>

## Key features

| Feature | Implementation |
|---|---|
| Multi-site design | HQ, Branch, and Disaster Recovery |
| Department separation | Five HQ VLANs |
| Inter-VLAN routing | 802.1Q router-on-a-stick |
| Dynamic routing | RIP version 2 |
| IP address allocation | Central DHCP with remote DHCP relay |
| Name resolution | Internal DNS record |
| Web service | Internal HTTP website |
| Basic device protection | Console and privileged access controls on selected HQ devices |

## Network design

### Sites and subnets

| Location / Department | VLAN | Network | Default gateway |
|---|---:|---|---|
| HQ — SOC | 10 | `192.168.10.0/24` | `192.168.10.1` |
| HQ — Network Administration | 20 | `192.168.20.0/24` | `192.168.20.1` |
| HQ — HR | 30 | `192.168.30.0/24` | `192.168.30.1` |
| HQ — IT Support | 40 | `192.168.40.0/24` | `192.168.40.1` |
| HQ — Servers | 50 | `192.168.50.0/24` | `192.168.50.1` |
| Branch LAN | — | `192.168.60.0/24` | `192.168.60.1` |
| DR LAN | — | `192.168.70.0/24` | `192.168.70.1` |

### WAN links

| Connection | Network | HQ address | Remote address |
|---|---|---|---|
| HQ ↔ Branch | `10.0.12.0/30` | `10.0.12.1` | `10.0.12.2` |
| HQ ↔ DR | `10.0.13.0/30` | `10.0.13.1` | `10.0.13.2` |

### Central services

| Service | Address / configuration |
|---|---|
| DHCP server | `192.168.50.10` |
| DNS and HTTP server | `192.168.50.20` |
| Internal DNS hostname | `www.securenet.local` |
| DNS destination | `192.168.50.20` |

## Verification

The network was tested in Packet Tracer using client and device-level checks.

- DHCP address assignment at HQ, Branch, and DR.
- HQ VLAN and router interface inspection.
- RIP routing table inspection.
- Inter-VLAN connectivity.
- Inter-site connectivity between Branch, HQ, and DR.
- DNS hostname resolution.
- Internal website access over HTTP.

The three recorded inter-site ping checks completed with **4 replies received and 0% packet loss**.

See the [Testing and Verification](docs/Testing-and-Verification.md) document and [screenshots](screenshots/README.md) for the evidence index.

## Repository contents

```text
SecureNet-Enterprise-Network/
├── README.md
├── SecureNet- Cybersecuirty Company Enterprise Network.pkt
├── docs/
│   ├── README.md
│   ├── Project-Overview.md
│   ├── IP-Addressing-Plan.md
│   ├── Testing-and-Verification.md
│   └── SecureNet_Final_Project_Report.pdf
└── screenshots/
    ├── README.md
    └── Packet Tracer evidence images
```

## Open the simulation

1. Download the `.pkt` file from the repository.
2. Open **Cisco Packet Tracer**.
3. Select **File → Open** and choose the downloaded project.
4. Inspect the logical topology and device configurations.
5. Use the commands in the testing document to verify the network.

## Documentation

| Resource | Description |
|---|---|
| [Final Project Report](docs/SecureNet_Final_Project_Report.pdf) | Complete written project report (PDF) |
| [Project Overview](docs/Project-Overview.md) | Purpose, topology, devices, and services |
| [IP Addressing Plan](docs/IP-Addressing-Plan.md) | VLANs, LANs, WAN links, and server addresses |
| [Testing and Verification](docs/Testing-and-Verification.md) | Test procedure, results, and useful commands |
| [Screenshot Evidence](screenshots/README.md) | Index of Packet Tracer screenshots |

## Scope and limitations

SecureNet is an **educational simulation**, not a production deployment. Basic device access protection—including an enable secret, password encryption, a login banner, and console password—was configured on **R-HQ and S-HQ only**. These controls were not applied to every router and switch. SSH and a dedicated firewall or ACL policy are not configured in the current version.


## Lab credentials

The following passwords are used in this Packet Tracer simulation on **R-HQ and S-HQ only**:

| Access type | Password |
|---|---|
| Enable secret | `SecureNet@123` |
| Console login | `Cisco@123` |

**Note:** These are educational lab credentials for the simulated devices, not production credentials. They are publicly visible in this repository. Do not reuse them on real systems or personal accounts.

## Author

**Muhammad Abdullah**  
BS Cybersecurity  
Computer Networks Lab Project

---

<div align="center">

*Designed, configured, and verified in Cisco Packet Tracer.*

</div>
