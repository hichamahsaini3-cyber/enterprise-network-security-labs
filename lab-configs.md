# Cisco IOS Lab Configuration Reference

Summary of the core Cisco IOS configurations and verification commands practiced during the CY Tech Enterprise Network & Security Labs (Sept.–Oct. 2026).

---

## 1. VLANs & Trunking (Switch)

```cisco
enable
configure terminal

! Create VLANs
vlan 10
 name STAFF
vlan 20
 name SERVERS
exit

! Assign access port to VLAN 10
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

! Configure 802.1Q trunk link to router
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
exit
```

---

## 2. Inter-VLAN Routing — Router-on-a-Stick (Router)

```cisco
interface GigabitEthernet0/0
 no shutdown
exit

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
```

---

## 3. Static Routing (Router)

```cisco
! Static route toward remote subnet
ip route 10.0.20.0 255.255.255.0 172.16.0.2

! Default route toward external gateway
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

---

## 4. NAT / PAT Overload (Edge Router)

```cisco
! Mark inside and outside interfaces
interface GigabitEthernet0/0.10
 ip nat inside
exit

interface GigabitEthernet0/1
 ip nat outside
exit

! Define internal subnet allowed for NAT
access-list 1 permit 192.168.10.0 0.0.0.255

! Enable PAT (NAT Overload) on external interface
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

---

## 5. Access Control Lists — Traffic Filtering (Router)

```cisco
! Extended ACL: allow HTTP/HTTPS from STAFF (VLAN 10) to SERVERS (VLAN 20), deny other direct access
ip access-list extended ACL_STAFF_TO_SERVERS
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 80
 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 443
 deny   ip  192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip  any any
exit

! Apply inbound on VLAN 10 gateway sub-interface (closest to source)
interface GigabitEthernet0/0.10
 ip access-group ACL_STAFF_TO_SERVERS in
exit
```

---

## 6. Verification & Troubleshooting Commands

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip nat translations
show access-lists
show running-config
```
