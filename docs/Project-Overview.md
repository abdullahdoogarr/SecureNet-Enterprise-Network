# SecureNet — Project Overview

## 1. Introduction

SecureNet is a simulated enterprise network developed in **Cisco Packet Tracer** for a Computer Networks Lab project. It connects three locations: Headquarters (HQ), a Branch office, and a Disaster Recovery (DR) site.

The design focuses on departmental network segmentation, communication between sites, centralized network services, and basic device access protection.

## 2. Project objectives

- Design a multi-site enterprise network.
- Separate HQ departments using VLANs.
- Enable communication between VLANs and remote sites.
- Provide centralized DHCP, DNS, and HTTP services.
- Use dynamic routing between the three locations.
- Test connectivity and document the results.

## 3. Network components

| Device | Quantity | Role |
|---|---:|---|
| Cisco 2911 router | 3 | Routing at HQ, Branch, and DR |
| Cisco 2960 switch | 4 | LAN connectivity and VLAN switching |
| Server | 2 | DHCP and DNS/HTTP services |
| End devices | Multiple | Client connectivity and testing |

### Device names

- Routers: `R-HQ`, `R-BRANCH`, `R-DR`
- Switches: `S-HQ`, `S-SERVER`, `S-BRANCH`, `S-DR`

## 4. Network architecture

### Headquarters

HQ contains five VLANs:

| VLAN | Department |
|---:|---|
| 10 | SOC |
| 20 | Network Administration |
| 30 | HR |
| 40 | IT Support |
| 50 | Servers |

Router-on-a-stick uses 802.1Q subinterfaces to route traffic between the HQ VLANs.

### Branch and Disaster Recovery

The Branch and DR locations each use a separate LAN subnet and connect to HQ through point-to-point WAN links. RIP version 2 is used to exchange routes between the sites.

## 5. Network services

- **DHCP:** The central DHCP server assigns addresses to clients. DHCP relay supports address requests from remote networks.
- **DNS:** The internal hostname `www.securenet.local` resolves to `192.168.50.20`.
- **HTTP:** The DNS/HTTP server hosts the internal website, which clients can access using the hostname.

## 6. Basic security configuration

Basic device access protection was configured on **R-HQ and S-HQ**. This includes an enable secret, password encryption, a login banner, and a console password.

These settings were not applied to every network device. SSH and a dedicated firewall or ACL policy are not included in the current implementation.

## 7. Testing

The simulation was checked for DHCP assignment, VLAN and interface status, routing, inter-VLAN connectivity, inter-site connectivity, DNS resolution, and HTTP access.

Refer to [Testing and Verification](Testing-and-Verification.md) for the recorded checks and commands.

## 8. Project scope

This project demonstrates core enterprise networking concepts in a simulated environment. It is intended for academic learning and demonstration, not as a fully secured production network.


## 7. Lab credentials

The following credentials are configured on **R-HQ and S-HQ only**:

| Access type | Password |
|---|---|
| Enable secret | `SecureNet@123` |
| Console login | `Cisco@123` |

These are Packet Tracer lab credentials for academic demonstration. They are not production credentials.
