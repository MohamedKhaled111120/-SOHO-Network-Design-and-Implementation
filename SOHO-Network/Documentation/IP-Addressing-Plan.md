# IP Addressing Plan

Base network: `192.168.1.0/24`

| Department | VLAN | Network | Mask | Gateway | Broadcast | Usable host range |
|---|---:|---|---|---|---|---|
| Admin / IT | 5 | 192.168.1.0/26 | 255.255.255.192 | 192.168.1.1 | 192.168.1.63 | 192.168.1.1–192.168.1.62 |
| Finance / HR | 10 | 192.168.1.64/26 | 255.255.255.192 | 192.168.1.65 | 192.168.1.127 | 192.168.1.65–192.168.1.126 |
| Customer Service / Reception | 15 | 192.168.1.128/26 | 255.255.255.192 | 192.168.1.129 | 192.168.1.191 | 192.168.1.129–192.168.1.190 |

Each `/26` has 64 total addresses and 62 usable host addresses. The gateway addresses should be excluded from DHCP allocation.
