# SOHO Network Design and Implementation

**Platform:** Cisco Packet Tracer  
**Project type:** Small Office/Home Office (SOHO) network  
**Base network:** `192.168.1.0/24`

## 1. Project Overview

This project implements a SOHO network for three departments: Admin / IT, Finance / HR, and Customer Service / Reception. The network uses a Cisco router and a Layer 2 access switch. Departmental traffic is separated using VLANs, and inter-VLAN communication is provided through Router-on-a-Stick.

The router also provides DHCP address allocation for the three departmental subnets.

## 2. Network Topology

The implementation uses:
- One Cisco router.
- One Layer 2 access switch.
- Three departmental VLANs.
- One 802.1Q trunk between the switch and router.
- End devices connected to access ports in their department VLAN.

Add the original Packet Tracer file and a topology screenshot to the repository before publishing.

## 3. VLAN and Switch Port Assignment

| Department | VLAN ID | Access ports |
|---|---:|---|
| Admin / IT | 5 | Fa0/2–Fa0/4 |
| Finance / HR | 10 | Fa0/5–Fa0/7 |
| Customer Service / Reception | 15 | Fa0/8–Fa0/10 |

`Fa0/1` is configured as an 802.1Q trunk. The switch output reports VLANs 1, 5, 10, and 15 as active on the trunk.

## 4. IPv4 Addressing Plan

The `192.168.1.0/24` address space is divided into three `/26` subnets.

| Department | VLAN | Network | Subnet mask | Default gateway | Broadcast |
|---|---:|---|---|---|---|
| Admin / IT | 5 | 192.168.1.0/26 | 255.255.255.192 | 192.168.1.1 | 192.168.1.63 |
| Finance / HR | 10 | 192.168.1.64/26 | 255.255.255.192 | 192.168.1.65 | 192.168.1.127 |
| Customer Service / Reception | 15 | 192.168.1.128/26 | 255.255.255.192 | 192.168.1.129 | 192.168.1.191 |

Each `/26` subnet contains 64 total addresses, including 62 usable host addresses.

## 5. Router-on-a-Stick

The router's `GigabitEthernet0/0` physical interface has no IP address. Three subinterfaces provide the departmental gateways:

- `GigabitEthernet0/0.5` — VLAN 5 — `192.168.1.1/26`
- `GigabitEthernet0/0.10` — VLAN 10 — `192.168.1.65/26`
- `GigabitEthernet0/0.15` — VLAN 15 — `192.168.1.129/26`

Each subinterface uses IEEE 802.1Q encapsulation with its matching VLAN ID.

## 6. DHCP

The router is configured with three DHCP pools:

- `Admin-Pool` for `192.168.1.0/26`
- `HR-Pool` for `192.168.1.64/26`
- `Recption-Pool` for `192.168.1.128/26`

The configuration supplies a default-router and DNS-server option for each pool. The uploaded configuration uses the corresponding gateway address as the DNS-server option. This documents the configured DHCP option; it does not by itself prove that a DNS service is running at that address.

The captured `show ip dhcp pool` output reports two leased addresses in each pool at the time the output was collected.

## 7. Verification Evidence

The uploaded command output confirms:
- VLANs 5, 10, and 15 exist and are active.
- Access ports are assigned to their intended VLANs.
- `Fa0/1` is trunking with 802.1Q.
- Router subinterfaces are up/up.
- Three connected `/26` routes appear in the router routing table.
- Three DHCP pools exist, each showing two leases in the captured output.

Recommended additional evidence before claiming full end-to-end validation:
- `show ip interface brief`
- `show interfaces trunk`
- `show vlan brief`
- `show ip route`
- `show ip dhcp binding`
- Successful pings from a client to its gateway and to clients in the other VLANs.
- Wireless client association and IP configuration, if wireless access points are part of the final topology.

## 8. Important DHCP Address Reservation Note

The captured configuration shows **zero excluded addresses** in each DHCP pool. The DHCP ranges shown begin at the gateway addresses (`192.168.1.1`, `192.168.1.65`, and `192.168.1.129`).

Reserve the gateway addresses before treating this configuration as production-ready. On the router, configure:

```cisco
ip dhcp excluded-address 192.168.1.1
ip dhcp excluded-address 192.168.1.65
ip dhcp excluded-address 192.168.1.129
```

Then verify the pools and client leases again. This is a recommended correction, not a claim that it was present in the uploaded configuration.

## 9. Scope and Documentation Accuracy

This README documents the router and switch configuration contained in the uploaded `Configuration.txt`. Wireless access-point settings and wireless client tests are not shown in that configuration file, so they should only be described as completed after adding corresponding topology/configuration screenshots or test evidence.

## 10. Repository Structure

```text
SOHO-Network-Design-and-Implementation/
├── README.md
├── Packet-Tracer/
│   └── <your-original-project>.pkt
├── Configurations/
│   ├── Router-Configuration.txt
│   └── Switch-Configuration.txt
├── Documentation/
│   ├── IP-Addressing-Plan.md
│   └── Testing-and-Verification.md
└── Screenshots/
    ├── Network-Topology.png
    ├── VLAN-Configuration.png
    ├── Trunk-Configuration.png
    ├── Router-Interfaces.png
    └── DHCP-Pools.png
```

## 11. Skills Demonstrated

- Cisco Packet Tracer
- VLAN configuration and segmentation
- Access-port and 802.1Q trunk configuration
- IPv4 subnetting
- Router-on-a-Stick
- Inter-VLAN routing
- DHCP configuration
- Routing-table verification
- Network troubleshooting and documentation
