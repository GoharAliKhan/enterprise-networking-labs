# Multi-Campus Enterprise Network Design and Implementation

## 1. Project Overview

This project demonstrates the design, configuration, and implementation of a Multi-Campus Enterprise Network using EVE-NG.

The network connects two geographically separate campuses (Main Campus and Small Campus) through a WAN infrastructure. It also provides connectivity to a Cloud Mail Server.

The project focuses on enterprise network architecture, IP addressing, subnetting, routing, switching, WAN connectivity, VLANs, and end-to-end communication.

## 2. Network Topology

<img width="877" height="440" alt="Screenshot 2026-12-21 200402" src="https://github.com/user-attachments/assets/2f5af594-8c2b-435a-9c2a-8ea9c3228997" />


The network consists of three major sections:

### A. Main Campus

The Main Campus consists of:

- R1 – Main Campus Router.
- R5 – Campus Distribution Switch.
- Building A – User network.
- Building B – User network.
- Building C – User network.
- Three end-user devices (VPCS).

### B. Small Campus

The Small Campus consists of:

- R10 – Small Campus Router.
- R11 – Campus Access Switch.
- Building A – User network.
- Building B – User network.
- Two end-user devices (VPCS).

### C. WAN and Cloud Infrastructure

- Three Cisco 3725 WAN routers.
- WAN connectivity between both campuses.
- Cloud Mail Server connected to the WAN.
- Communication between remote campus networks.

## 3. Proposed IP Addressing Scheme

The following IP addressing scheme is proposed for this topology.

### 3.1 Main Campus LAN Networks

| Building | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Building A | 10.10.10.0/24 | 255.255.255.0 | 10.10.10.1 |
| Building B | 10.10.20.0/24 | 255.255.255.0 | 10.10.20.1 |
| Building C | 10.10.30.0/24 | 255.255.255.0 | 10.10.30.1 |

**Router R1 Interface Assignments**

| Interface | Connected Network | IP Address |
|---|---|---|
| Ethernet0/1 | Building A | 10.10.10.1/24 |
| Ethernet0/2 | Building B | 10.10.20.1/24 |
| Ethernet0/3 | Building C | 10.10.30.1/24 |
| Ethernet0/0 | R5 | 10.255.0.18/30 |

### 3.2 Small Campus LAN Networks

The Small Campus uses two separate VLANs for its buildings.

| VLAN | Building | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 110 | Building A | 10.20.10.0/24 | 255.255.255.0 | 10.20.10.1 |
| 120 | Building B | 10.20.20.0/24 | 255.255.255.0 | 10.20.20.1 |

**Router R10 Subinterface Assignments**

| Interface | VLAN | IP Address |
|---|---|---|
| Ethernet0/1.110 | 110 | 10.20.10.1/24 |
| Ethernet0/1.120 | 120 | 10.20.20.1/24 |
| Ethernet0/0 | WAN Router | 10.255.0.14/30 |

The connection between R10 and R11 will operate as an 802.1Q trunk for VLANs 110 and 120.

### 3.3 WAN Point-to-Point Networks

The WAN connections use /30 subnets to conserve IP addresses.

| Connection | Network Address | First IP | Second IP |
|---|---|---|---|
| WAN Router 1 – WAN Router 2 | 10.255.0.0/30 | 10.255.0.1 | 10.255.0.2 |
| WAN Router 2 – WAN Router 3 | 10.255.0.4/30 | 10.255.0.5 | 10.255.0.6 |
| WAN Router 2 – R5 | 10.255.0.8/30 | 10.255.0.9 | 10.255.0.10 |
| WAN Router 3 – R10 | 10.255.0.12/30 | 10.255.0.13 | 10.255.0.14 |
| R5 – R1 | 10.255.0.16/30 | 10.255.0.17 | 10.255.0.18 |

### 3.4 Cloud Mail Server Network

| Device | Network | IP Address |
|---|---|---|
| Cloud Mail Router | 10.30.10.0/24 | 10.30.10.1 |
| Mail Server | 10.30.10.0/24 | 10.30.10.10 |
| Default Gateway | | 10.30.10.1 |

## 4. Network Addressing Summary

| Network | Network Address | Purpose |
|---|---|---|
| Main Building A | 10.10.10.0/24 | User LAN |
| Main Building B | 10.10.20.0/24 | User LAN |
| Main Building C | 10.10.30.0/24 | User LAN |
| Small Building A | 10.20.10.0/24 | VLAN 110 |
| Small Building B | 10.20.20.0/24 | VLAN 120 |
| Cloud Mail Server | 10.30.10.0/24 | Cloud Services |
| WAN Link 1 | 10.255.0.0/30 | Point-to-Point |
| WAN Link 2 | 10.255.0.4/30 | Point-to-Point |
| WAN Link 3 | 10.255.0.8/30 | Point-to-Point |
| WAN Link 4 | 10.255.0.12/30 | Point-to-Point |
| Campus Link | 10.255.0.16/30 | Point-to-Point |

## 5. Technologies and Tools

- EVE-NG
- Cisco IOS
- Cisco 3725 Routers
- Ethernet Switching
- VLANs
- IEEE 802.1Q Trunking
- Inter-VLAN Routing
- WAN Networking
- IPv4 Addressing and Subnetting
- VPCS
- Network Troubleshooting

## 6. Project Objectives

- Design a multi-campus enterprise network.
- Establish communication between geographically separated campuses.
- Implement IP addressing and subnetting.
- Configure routing between different network segments.
- Implement VLAN segmentation in the Small Campus.
- Establish WAN connectivity.
- Provide connectivity to cloud-based services.
- Perform end-to-end connectivity testing.
- Practice enterprise network troubleshooting.

## 7. Testing and Verification

The following commands will be used to verify network connectivity and device configurations:

**Router Verification**

- `show ip interface brief`
- `show ip route`
- `show running-config`
- `show cdp neighbors`

**Switch Verification**

- `show vlan brief`
- `show interfaces trunk`
- `show mac address-table`

**Connectivity Testing**

- `ping`
- `traceroute`

