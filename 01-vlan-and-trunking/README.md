# Lab 01: VLAN and Trunking Configuration

## Project Overview

In this lab, I configured VLANs and trunking between two Cisco Catalyst 2960 switches using Cisco Packet Tracer.

The objective is to understand how VLANs divide a Layer 2 network into separate broadcast domains and how trunk links transport traffic from multiple VLANs between switches.

## Network Topology

<img width="395" height="197" alt="Screenshot 2026-12-12 024537" src="https://github.com/user-attachments/assets/537911c8-083e-438e-b110-3c81651c20b8" />


## Network Devices

- 2 Cisco Catalyst 2960 switches
- 4 PCs
- 1 inter-switch trunk link

## VLAN Configuration

| VLAN ID | VLAN Name | Connected Devices |
|---|---|---|
| 10 | VLAN 10 | PC1, PC3 |
| 20 | VLAN 20 | PC2, PC4 |

## IP Addressing Table

| Device | IP Address | Subnet Mask | VLAN |
|---|---|---|---|
| PC1 | 10.0.0.1 | 255.255.255.0 | 10 |
| PC2 | 10.0.0.2 | 255.255.255.0 | 20 |
| PC3 | 10.0.0.3 | 255.255.255.0 | 10 |
| PC4 | 10.0.0.4 | 255.255.255.0 | 20 |

## Configuration Tasks

1. Create VLAN 10 and VLAN 20 on both switches.
2. Assign PC1 and PC3 access ports to VLAN 10.
3. Assign PC2 and PC4 access ports to VLAN 20.
4. Configure the inter-switch connection as an 802.1Q trunk.
5. Verify VLAN membership and trunk operation.
6. Test connectivity between PCs.

## Verification Commands

```cisco
show vlan brief
show interfaces trunk
show interfaces switchport
show mac address-table
```

## Connectivity Testing

- Test connectivity between PC1 and PC3.
- Test connectivity between PC2 and PC4.
- Test connectivity between PCs belonging to different VLANs.

## Expected Results

- PC1 and PC3 should communicate within VLAN 10.
- PC2 and PC4 should communicate within VLAN 20.
- Different VLANs should remain isolated at Layer 2 without inter-VLAN routing.

## Key Learnings

- VLANs create separate broadcast domains.
- Access ports connect end devices to specific VLANs.
- Trunk ports carry multiple VLANs between switches.
- IEEE 802.1Q provides VLAN tagging.
- VLAN configuration must be consistent across switches.

## Tools Used

- Cisco Packet Tracer
- Cisco Catalyst 2960

**Lab Status:** Completed 
