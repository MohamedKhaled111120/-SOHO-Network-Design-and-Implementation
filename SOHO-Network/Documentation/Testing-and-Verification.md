# Testing and Verification

## Evidence available in the supplied configuration output

| Area | Evidence | Result |
|---|---|---|
| VLANs | `show vlan brief` | VLANs 5, 10, 15 active; access ports assigned |
| Trunk | `show interfaces trunk` | Fa0/1 trunking with 802.1Q |
| Router interfaces | `show ip interface brief` | G0/0.5, G0/0.10, G0/0.15 up/up |
| Routing table | `show ip route` | Three connected /26 networks |
| DHCP pools | `show ip dhcp pool` | Three pools; two leases shown per pool |

## Additional tests to capture

1. On the switch: `show vlan brief`
2. On the switch: `show interfaces trunk`
3. On the router: `show ip interface brief`
4. On the router: `show ip route`
5. On the router: `show ip dhcp binding`
6. From one client in each VLAN: ping its default gateway.
7. Test inter-VLAN reachability with client-to-client pings.
8. If wireless APs are included, capture client association and DHCP address details.

Record actual ping outcomes and screenshots here. Do not mark a test as passed until it has been run.
