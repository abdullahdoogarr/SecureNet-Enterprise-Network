# SecureNet — Testing and Verification

This document summarizes the checks performed on the SecureNet Cisco Packet Tracer simulation. Screenshots are indexed in the [screenshots folder](../screenshots/README.md).

## 1. DHCP address assignment

Client devices at HQ, Branch, and DR obtained IP addresses through DHCP. Remote-site clients use DHCP relay to reach the central DHCP server.

**Client command:**

```text
ipconfig /all
```

Check that the client has an IP address, subnet mask, default gateway, and DNS server appropriate to its network.

## 2. VLAN and interface status

HQ VLAN configuration and router interface status were inspected.

**Switch command:**

```text
show vlan brief
```

**Router command:**

```text
show ip interface brief
```

## 3. Routing table

RIP version 2 provides dynamic routing between HQ, Branch, and DR.

**Router command:**

```text
show ip route
```

Review the routing table for the remote LAN networks.

## 4. Inter-VLAN connectivity

A ping test was used to confirm communication between different HQ VLANs.

**Example command:**

```text
ping 192.168.10.100
```

Use the destination address appropriate to the client and VLAN being tested.

## 5. Inter-site connectivity

The following recorded ping checks completed successfully with **4 replies received and 0% packet loss**:

- Branch PC to the HQ SOC host (`192.168.10.100`).
- DR PC to the HQ SOC host (`192.168.10.100`).
- Branch PC to a DR host in the `192.168.70.0/24` network.

These results demonstrate connectivity for the tested endpoints; they do not imply that every possible host pair was tested.

## 6. DNS and HTTP

The internal DNS A record maps:

`www.securenet.local → 192.168.50.20`

From a client, use the hostname to open the internal website:

```text
http://www.securenet.local
```

A successful page load confirms that the tested client can resolve the hostname and reach the HTTP service.

## 7. Evidence index

The [screenshot evidence index](../screenshots/README.md) includes images for topology, VLANs, router interfaces, DHCP, routing, connectivity, DNS, and website access.

## 8. Troubleshooting checklist

If a test fails, check the following:

1. Confirm that device interfaces and links are up.
2. Verify the client IP address, subnet mask, gateway, and DNS settings.
3. Check VLAN membership and trunk configuration where applicable.
4. Confirm router subinterfaces and routing entries.
5. Check DHCP pool settings and relay configuration.
6. Verify the DNS record and HTTP service status.

Only claim a test as successful when it has been performed and its result has been checked in Packet Tracer.


## 9. Device login credentials

For the configured HQ devices (**R-HQ and S-HQ only**), use:

| Prompt / access | Password |
|---|---|
| Console login | `Cisco@123` |
| Enable mode | `SecureNet@123` |

Enter the console password at the `Password:` prompt. After reaching the device prompt, enter `enable` and provide the enable secret when requested. These credentials apply only to the selected HQ devices in this simulation.
