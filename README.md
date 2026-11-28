# CCNA Lab 04 — IPv4 & IPv6 Floating Static Routing

## Project Overview

This Cisco Packet Tracer lab demonstrates the implementation, verification, and troubleshooting of dual-stack floating static routes in a redundant network topology.

The network automatically switches to a backup routing path when the primary path becomes unavailable and returns to the preferred path when connectivity is restored.

**CCNA 200-301 v1.1 — Domain 3.3: IP Connectivity**

## Technologies and Concepts

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco IOS CLI
- IPv4 and IPv6 addressing
- Static routing
- Floating static routing
- Administrative distance
- Network redundancy
- Automatic failover
- Primary path recovery
- Network troubleshooting

## Network Topology

![Network Topology](screenshots/01_Network_Topology.png)

### Network Design

- 3 Cisco 2911 routers
- 2 end-user PCs
- Dual-stack IPv4 and IPv6 configuration
- Primary path: R1 → R2 → R3
- Backup path: R1 → R3
- Primary administrative distance: 1
- Backup administrative distance: 10

## IP Addressing Table

| Device | Interface | IPv4 Address | IPv6 Address |
|---|---|---|---|
| PC1 | Fa0 | 192.168.1.10/24 | 2001:DB8:1::10/64 |
| R1 | G0/0 | 192.168.1.1/24 | 2001:DB8:1::1/64 |
| R1 | G0/1 | 10.0.12.1/30 | 2001:DB8:12::1/64 |
| R1 | G0/2 | 10.0.13.1/30 | 2001:DB8:13::1/64 |
| R2 | G0/0 | 10.0.12.2/30 | 2001:DB8:12::2/64 |
| R2 | G0/1 | 10.0.23.1/30 | 2001:DB8:23::1/64 |
| R3 | G0/0 | 192.168.2.1/24 | 2001:DB8:2::1/64 |
| R3 | G0/1 | 10.0.23.2/30 | 2001:DB8:23::2/64 |
| R3 | G0/2 | 10.0.13.2/30 | 2001:DB8:13::3/64 |
| PC2 | Fa0 | 192.168.2.10/24 | 2001:DB8:2::10/64 |

## Static Routing Configuration

IPv6 routing was enabled on all three routers using:

```cisco
ipv6 unicast-routing
```

### R1 — Primary Routes

```cisco
ip route 192.168.2.0 255.255.255.0 10.0.12.2
ipv6 route 2001:DB8:2::/64 2001:DB8:12::2
```

### R1 — Floating Static Routes

```cisco
ip route 192.168.2.0 255.255.255.0 10.0.13.2 10
ipv6 route 2001:DB8:2::/64 2001:DB8:13::3 10
```

### R2 — Static Routes

```cisco
ip route 192.168.1.0 255.255.255.0 10.0.12.1
ip route 192.168.2.0 255.255.255.0 10.0.23.2
ipv6 route 2001:DB8:1::/64 2001:DB8:12::1
ipv6 route 2001:DB8:2::/64 2001:DB8:23::2
```

### R3 — Primary Routes

```cisco
ip route 192.168.1.0 255.255.255.0 10.0.23.1
ipv6 route 2001:DB8:1::/64 2001:DB8:23::1
```

### R3 — Floating Static Routes

```cisco
ip route 192.168.1.0 255.255.255.0 10.0.13.1 10
ipv6 route 2001:DB8:1::/64 2001:DB8:13::1 10
```

## Phase 1 — Primary Path Verification

Under normal network conditions, the routers select the primary static routes because their administrative distance of 1 is lower than the backup administrative distance of 10.

### R1 IPv4 Routing Table

![R1 Primary IPv4](screenshots/04_R1_Primary_IPv4_Routing_Table.png)

### R1 IPv6 Routing Table

![R1 Primary IPv6](screenshots/05_R1_Primary_IPv6_Routing_Table.png)

### Primary Path Connectivity

![Primary Connectivity](screenshots/08_Primary_Path_Successful_Pings.png)

## Phase 2 — Simulated Network Failure

A network outage was simulated by administratively shutting down both active interfaces on R2.

```cisco
configure terminal
interface gigabitEthernet 0/0
shutdown
exit
interface gigabitEthernet 0/1
shutdown
end
show ip interface brief
```

![Network Outage](screenshots/09_Network_Topology_R2_Outage.png)

![R2 Interface Shutdown](screenshots/10_R2_Shutdown_Interface_Status.png)

Both primary next hops became unavailable, allowing the floating static routes to enter the routing tables.

## Phase 3 — Automatic Failover

The routers automatically selected the backup path with an administrative distance of 10.

### R1 Backup IPv4 Routing Table

![R1 Backup IPv4](screenshots/11_R1_Backup_IPv4_Routing_Table.png)

### R1 Backup IPv6 Routing Table

![R1 Backup IPv6](screenshots/12_R1_Backup_IPv6_Routing_Table.png)

### R3 Backup IPv4 Routing Table

![R3 Backup IPv4](screenshots/13_R3_Backup_IPv4_Routing_Table.png)

### R3 Backup IPv6 Routing Table

![R3 Backup IPv6](screenshots/14_R3_Backup_IPv6_Routing_Table.png)

### Backup Path Connectivity

![Backup Connectivity](screenshots/15_Backup_Path_Successful_Pings.png)

Successful IPv4 and IPv6 connectivity tests confirmed that the backup path was operational.

## Phase 4 — Primary Path Recovery

R2 interfaces were restored using the following commands:

```cisco
configure terminal
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/1
no shutdown
end
show ip interface brief
```

![R2 Restored Interfaces](screenshots/16_R2_Restored_Interface_Status.png)

The routers automatically returned to the primary routes because of their lower administrative distance.

### R1 Restored Routing Tables

![R1 Restored Routes](screenshots/17_R1_Restored_Routing_Tables.png)

### R3 Restored Routing Tables

![R3 Restored Routes](screenshots/18_R3_Restored_Routing_Tables.png)

### Final Connectivity Verification

![Final Connectivity](screenshots/19_Final_Successful_Pings.png)

## Testing Results

| Network Condition | IPv4 PC1 to PC2 | IPv4 PC2 to PC1 | IPv6 PC1 to PC2 | IPv6 PC2 to PC1 |
|---|---|---|---|---|
| Primary path operational | PASS | PASS | PASS | PASS |
| Simulated R2 outage | PASS | PASS | PASS | PASS |
| Primary path restored | PASS | PASS | PASS | PASS |

**Final Result: 12/12 connectivity tests successful, including an initial IPv4 test that succeeded on retry.**

## Administrative Distance Verification

| Network Condition | Active Route | Administrative Distance |
|---|---|---|
| Normal operation | Primary static route | 1 |
| Primary path unavailable | Floating static route | 10 |
| Primary path restored | Primary static route | 1 |

## Troubleshooting Case Study

During configuration, an IPv6 static route on R1 failed to appear in the routing table.

### Root Cause

The configured IPv6 next-hop address contained a typographical error.

Incorrect next hop:

```cisco
2001:DB:12::2
```

Correct next hop:

```cisco
2001:DB8:12::2
```

### Resolution

The running configuration was inspected, the incorrect route was removed, and the correct route was configured.

```cisco
show running-config
configure terminal
no ipv6 route 2001:DB8:2::/64 2001:DB:12::2
ipv6 route 2001:DB8:2::/64 2001:DB8:12::2
end
show ipv6 route
```

The corrected route appeared in the routing table, and end-to-end connectivity was verified.

## Verification Commands

```cisco
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
show running-config
ping
copy running-config startup-config
```

## Lab Performance

| Assessment | Result |
|---|---|
| Independent IOS command recall | 100/104 (96.2%) |
| Theory assessment | 5/5 (100%) |
| Connectivity tests | 12/12 |
| Backup route verification | 4/4 |
| Primary route recovery verification | 4/4 |
| Documentation screenshots | 19 |

## Skills Demonstrated

- Dual-stack network configuration
- IPv4 and IPv6 static routing
- Floating static route implementation
- Administrative distance manipulation
- Redundant network design
- Network failure simulation
- Automatic routing failover
- Primary path recovery
- Cisco IOS troubleshooting
- Routing table interpretation
- Technical documentation

## Lab Scope and Limitations

This lab simulates an outage by disabling both R2-facing links. Basic floating static routes do not detect every remote network failure without additional tracking mechanisms.

Failover convergence time and uninterrupted packet delivery during the transition were not measured.

## Additional Configuration Evidence

- [R1 Running Configuration](screenshots/02_R1_Running_Configuration.png)
- [R3 Running Configuration](screenshots/03_R3_Running_Configuration.png)
- [R3 Primary IPv4 Routing Table](screenshots/06_R3_Primary_IPv4_Routing_Table.png)
- [R3 Primary IPv6 Routing Table](screenshots/07_R3_Primary_IPv6_Routing_Table.png)

## Packet Tracer Project

[Download Packet Tracer Lab](labs/CCNA_3.3_Lab04_IPv4_IPv6_Floating_Static_Routes.pkt)

## Previous CCNA Projects

- [Lab 01 — IPv4 Static Routing](https://github.com/BryceWhite1/CCNA-IPv4-Static-Routing-Lab)
- [Lab 02 — IPv6 Static Routing](https://github.com/BryceWhite1/CCNA-IPv6-Static-Routing-Lab)
- [Lab 03 — IPv4 and IPv6 Host Routing](https://github.com/BryceWhite1/CCNA-IPv4-IPv6-Host-Routing-Lab)

## Author

**Bryce White**

- CompTIA Security+ Certified
- CompTIA Network+ Certified
- Cisco CCNA Candidate
- Computer Information Sciences Undergraduate
- Lamar University

This project is part of my ongoing hands-on CCNA preparation and networking engineering portfolio.
