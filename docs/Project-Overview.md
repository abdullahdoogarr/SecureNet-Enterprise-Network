# SecureNet – Project Overview

## 1. Introduction
SecureNet is a simulated enterprise network built in Cisco Packet Tracer for a Computer Networks Lab project. It connects a Head Office (HQ), a Branch office, and a Disaster Recovery (DR) site.

## 2. Objectives
- Build a multi-site enterprise topology.
- Segment HQ departments using VLANs.
- Provide inter-VLAN and inter-site communication.
- Configure centralized DHCP and DNS/HTTP services.
- Verify connectivity and basic device access controls.

## 3. Topology and Devices
- 3 Cisco 2911 routers: R-HQ, R-BRANCH, R-DR.
- 4 Cisco 2960 switches: S-HQ, S-SERVER, S-BRANCH, S-DR.
- DHCP server and DNS/HTTP server.
- End devices connected at HQ, Branch, and DR.

## 4. Network Design
HQ uses VLANs 10, 20, 30, 40, and 50 for SOC, Network Administration, HR, IT Support, and Servers. Branch and DR use separate LAN subnets. Router-on-a-stick provides HQ inter-VLAN routing. RIP v2 advertises routes between the three sites.

## 5. Network Services
- DHCP: Central address allocation, with DHCP relay on remote client-facing interfaces.
- DNS: `www.securenet.local` resolves to the DNS/HTTP server.
- HTTP: Internal website hosted on the DNS/HTTP server.

## 6. Security Scope
Basic device access protection was configured on R-HQ and S-HQ, including enable secret, password encryption, login banner, and console password. These controls were not configured on every router and switch. SSH and a dedicated firewall/ACL policy are not part of the current implementation.

## 7. Simulation Scope
This is an educational Packet Tracer simulation, not a production network deployment. Refer to [Testing and Verification](Testing-and-Verification.md) for the checks performed.
