# Enterprise Network & Security Labs (CY Tech Coursework Notes)

Technical lab notes and Cisco IOS configuration references from the **Networking & Security** labs completed at **CY Tech (Computer Science Engineering – Year 4 / M1)** in Sept.–Oct. 2026 using **Cisco Packet Tracer** and **Wireshark**.

> *Note: Original university Packet Tracer lab files (`.pkt`) are intentionally omitted; this repository documents the architecture concepts, Cisco IOS configurations, and verification methodology practiced during the labs.*

## Lab Objectives & Security Controls

1. **VLAN Segmentation:** Isolate departments/hosts into separate Layer 2 broadcast domains to reduce the attack surface and limit lateral movement.
2. **Inter-VLAN Routing (Router-on-a-Stick):** Route authorized traffic between VLANs via 802.1Q trunking and router sub-interfaces.
3. **Static Routing:** Configure deterministic Layer 3 routes across multi-router enterprise topologies for full subnet reachability.
4. **NAT / PAT:** Translate internal private RFC 1918 addresses to external addresses while hiding internal addressing structure.
5. **Access Control Lists (ACLs):** Apply standard and extended ACLs on router interfaces to filter traffic by source/destination IP, protocol, and port.
6. **Verification & Troubleshooting:** Validate end-to-end connectivity, inspect routing/NAT/ACL tables, and analyze traffic flows.

## Contents
- [`lab-configs.md`](./lab-configs.md) — Clean Cisco IOS command reference for VLANs, Inter-VLAN routing, static routing, NAT/PAT, ACLs, and verification commands practiced in the labs.

---
*Academic lab notes compiled at CY Tech — Hicham Ahsaini ([LinkedIn](https://www.linkedin.com/in/hicham-ahsaini/))*
