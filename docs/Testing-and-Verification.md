# Testing and Verification

The following tests were performed in the Cisco Packet Tracer simulation. Screenshots are stored in the [screenshots folder](../screenshots/).

## 1. DHCP
Client devices at HQ, Branch, and DR obtained addresses through DHCP. Remote-site address assignment uses DHCP relay.

Useful checks:
```text
ipconfig /all
```

## 2. VLAN and Interface Checks
HQ VLAN configuration and router interface status were inspected.

Useful router/switch commands:
```text
show vlan brief
show ip interface brief
```

## 3. Routing
RIP version 2 is used for routing between HQ, Branch, and DR.

Useful command:
```text
show ip route
```

## 4. Inter-Site Connectivity
The following ping tests completed with 4 replies received and 0% packet loss:
- Branch PC to HQ SOC host (192.168.10.100).
- DR PC to HQ SOC host (192.168.10.100).
- Branch PC to a DR host (192.168.70.x).

## 5. DNS and HTTP
The DNS record `www.securenet.local` resolves to `192.168.50.20`. The internal website was opened using:

```text
http://www.securenet.local
```

## 6. Evidence
See the image list in [screenshots/README.md](../screenshots/README.md). Only the tests represented by uploaded screenshots should be treated as visual evidence.
