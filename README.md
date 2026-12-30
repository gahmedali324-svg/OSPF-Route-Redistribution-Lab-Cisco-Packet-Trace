# Multi-Branch WAN Lab (Cisco Packet Tracer)

A hub-and-spoke WAN linking headquarters to five branches: Lahore, Karachi, Islamabad, Peshawar and Multan.

## Technologies
- PPP with CHAP authentication on serial links
- GRE tunnels between HQ and branches
- OSPF (process 1, area 0)
- NAT overload (PAT) on HQ-Edge
- Primary and floating static default routes to two ISPs

## Addressing

| Branch | Serial link | Tunnel | Branch LAN |
|---|---|---|---|
| Lahore | 172.16.1.0/30 | 10.10.1.0/30 | 192.168.1.0/24 |
| Karachi | 172.16.2.0/30 | 10.10.3.0/30 | 192.168.2.0/24 |
| Islamabad | 172.16.3.0/30 | 10.10.2.0/30 | 192.168.3.0/24 |
| Peshawar | 172.16.4.0/30 | 10.10.4.0/30 | 192.168.4.0/24 |
| Multan | 172.16.5.0/30 | 10.10.5.0/30 | 192.168.5.0/24 |

## Verification
- OSPF adjacencies reached FULL over the tunnels (seen for Karachi, Islamabad and Peshawar)
- Islamabad pinged the HQ serial address 172.16.3.1 with 100% success

## Project file
`CHAP__PPP__GRE_TUNNEL.pkt` (open in Cisco Packet Tracer)
