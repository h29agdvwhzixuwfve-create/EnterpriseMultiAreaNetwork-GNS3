# Enterprise Multi-Area Network Design & Implementation

Enterprise network topology built with GNS3, Cisco IOS/Dynamips, IOU switching, and VPCS endpoints.

## Included scenarios

- OSPF multi-area design with Area 0 and special area types
- RIP-to-OSPF route redistribution
- Rapid-PVST+, EtherChannel (LACP/PAgP), and VTP
- Layer 2 protections: PortFast, BPDU Guard, Root Guard, Loop Guard, UDLD, Port Security, DHCP Snooping, and DAI
- HSRP load sharing with IP SLA tracking
- GRE, static routing, centralized DHCP, and DHCP relay

## Open the project

1. Install GNS3 and the IOS/IOU images required by the topology.
2. Open `The Biggest project.gns3` from GNS3.
3. Start the nodes and review the startup configurations under `project-files`.

The repository keeps the topology and startup configurations. Runtime logs, packet captures, and private device files are intentionally excluded.

## Technologies

`GNS3` · `Cisco IOS` · `OSPF` · `RIP` · `HSRP` · `GRE` · `EtherChannel` · `Network Security`
