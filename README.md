# EIGRP Dynamic Routing Using Cisco Packet Tracer

## Project Overview

This project demonstrates the implementation of Enhanced Interior Gateway Routing Protocol (EIGRP), a dynamic routing protocol, using Cisco Packet Tracer.

The main objective of this project is to establish communication between multiple networks by enabling routers to dynamically exchange routing information and select optimal routing paths using the Diffusing Update Algorithm (DUAL).

## Network Topology

![Network Topology](Images/Network-Topology.png)

## Project Objectives

- Design a multi-router network.
- Configure IPv4 addressing.
- Implement EIGRP dynamic routing.
- Establish EIGRP neighbor relationships.
- Enable communication between different networks.
- Understand automatic route learning and path selection.
- Verify routing tables and end-to-end connectivity.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Enhanced Interior Gateway Routing Protocol (EIGRP)
- Dynamic Routing
- IPv4 Addressing
- ICMP

## Routing Protocol

EIGRP is an advanced distance-vector routing protocol originally developed by Cisco. It uses the Diffusing Update Algorithm (DUAL) to calculate efficient, loop-free routing paths and achieve fast network convergence.

### EIGRP Characteristics

| Parameter | Description |
|---|---|
| Protocol Type | Advanced Distance Vector |
| Routing Type | Dynamic Routing |
| Algorithm | Diffusing Update Algorithm (DUAL) |
| Default Metric | Bandwidth and Delay |
| Internal Administrative Distance | 90 |
| External Administrative Distance | 170 |
| IP Protocol Number | 88 |
| Default Maximum Hop Count | 100 |
| Maximum Configurable Hop Count | 255 |
| Multicast Address | 224.0.0.10 |
| Hello Interval | 5 Seconds (Ethernet default) |
| Hold Time | 15 Seconds (Ethernet default) |
| Convergence | Fast |
| Load Balancing | Equal and Unequal Cost |

## Network Implementation

- Configure IP addresses on router interfaces and end devices.
- Enable router interfaces.
- Configure EIGRP on each router.
- Configure a matching Autonomous System (AS) number on participating routers.
- Advertise directly connected networks.
- Establish EIGRP neighbor relationships.
- Exchange routing information between routers.
- Calculate optimal routing paths using DUAL.
- Verify dynamically learned routes.
- Test communication between different networks.

## EIGRP Tables

EIGRP maintains three important tables:

- **Neighbor Table:** Stores information about directly connected EIGRP neighbors.
- **Topology Table:** Stores destination networks and routing information learned from neighbors.
- **Routing Table:** Stores the selected best routes used for packet forwarding.

## Verification Commands

| Command | Purpose |
|---|---|
| `show ip route` | Display routing table |
| `show ip eigrp neighbors` | Verify EIGRP neighbor relationships |
| `show ip eigrp topology` | Display EIGRP topology table |
| `show ip eigrp interfaces` | Display EIGRP-enabled interfaces |
| `show ip protocols` | Verify routing protocol configuration |
| `show ip interface brief` | Verify interface status |
| `show running-config` | Display device configuration |
| `ping` | Verify network connectivity |
| `traceroute` | Identify packet traversal path |

Routes marked with **D** in the routing table indicate internal EIGRP routes, while **D EX** indicates external EIGRP routes.

## Connectivity Testing

Connectivity can be verified by performing ping tests between end devices belonging to different networks, examining EIGRP neighbor relationships and checking dynamically learned routes in the routing tables.

## Expected Outcome

Successful end-to-end communication between different networks through dynamically learned EIGRP routes, without manually configuring static routes for each remote network.

## Repository Structure

- `Configurations/` – Router configuration files.
- `Image/` – Network topology and connectivity testing screenshots.
- `Network-Design/` – Cisco Packet Tracer project file.
- `README.md` – Project documentation.

## Learning Outcomes

- Understanding advanced distance-vector routing.
- Configuring EIGRP on Cisco routers.
- Understanding the DUAL algorithm.
- Understanding bandwidth and delay metrics.
- Understanding Autonomous System numbers.
- Establishing EIGRP neighbor relationships.
- Understanding successors and feasible successors.
- Analyzing neighbor, topology and routing tables.
- Verifying end-to-end network connectivity.
- Troubleshooting dynamic routing issues.

## Conclusion

This project demonstrates how EIGRP enables routers to dynamically exchange routing information, calculate efficient routing paths, achieve fast convergence and establish communication between multiple interconnected networks.
