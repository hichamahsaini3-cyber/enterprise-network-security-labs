# Enterprise Network & Security Labs (Cisco Packet Tracer)

Academic network architecture and security labs completed at **CY Tech (Computer Science Engineering – Year 4 / M1)** in Sept.–Oct. 2026.

## Overview

This repository contains the Cisco Packet Tracer topology (`master-network-static-routing-acl.pkt`) designed to build and secure a multi-segment enterprise network.

### Implemented Concepts & Security Controls
- **Network Segmentation (VLANs):** Logical separation of hosts and departments to limit broadcast domains and isolate traffic.
- **Inter-VLAN Routing:** Configured routing between segmented VLANs while controlling traffic paths.
- **Static Routing:** Full end-to-end Layer 3 connectivity configured across enterprise routers.
- **NAT (Network Address Translation):** Address translation between internal private subnets and external networks.
- **Access Control Lists (ACLs):** Traffic filtering and perimeter access control rules ready for deployment and verification.
- **Traffic & Connectivity Verification:** End-to-end reachability tests and packet/flow inspection (Packet Tracer Simulation Mode / Wireshark).

## Files
- `master-network-static-routing-acl.pkt` — Full enterprise topology with static routing configured and ACL deployment ready.

## How to Open
1. Install **Cisco Packet Tracer** (version 8.x or newer recommended).
2. Open `master-network-static-routing-acl.pkt`.
3. Inspect router/switch running configurations (`show running-config`, `show ip route`, `show vlan brief`, `show access-lists`) and test connectivity across subnets.

---
*Author: Hicham Ahsaini — 4th-Year Computer Science Engineering Student @ CY Tech ([LinkedIn](https://www.linkedin.com/in/hicham-ahsaini/))*
