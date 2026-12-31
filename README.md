# Campus Network Design – Cisco Packet Tracer

A simulated campus network designed using Cisco Packet Tracer, featuring VLAN segmentation, inter-VLAN routing, DHCP and dynamic routing using RIPv2.

## Network Topology

![Campus Network Topology](01-network-topology.png)

## Technologies Used

- Cisco Packet Tracer
- Cisco Routers and Switches
- VLANs and 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- RIPv2 Dynamic Routing
- IPv4 Networking

## Network Features

### 1. VLAN Segmentation

The network is divided into seven VLANs:

| VLAN ID | Department |
|---|---|
| 10 | Admin |
| 20 | HR |
| 30 | IT |
| 40 | CS |
| 50 | EC |
| 60 | Lab |
| 70 | Staff Room |

### 2. Inter-VLAN Routing

Router-on-a-Stick is configured using IEEE 802.1Q subinterfaces to provide communication between VLANs.

### 3. DHCP Configuration

Separate DHCP pools provide automatic IP address assignment for the configured VLAN networks.

### 4. Dynamic Routing

RIPv2 is configured between two routers to exchange network routes.

### 5. Trunking

802.1Q trunk links carry multiple VLANs between switches and routers.

## Network Validation

The following configurations and tests were inspected:

- VLAN creation and access-port assignments.
- 802.1Q trunk status and VLAN forwarding.
- Router subinterface configuration.
- DHCP pool configuration and client bindings.
- RIPv2 routing table entries.
- Successful ICMP connectivity tests between the two routers and selected VLAN gateways.

End-to-end client connectivity is still being validated.

## Project Files

- `project.pkt` – Cisco Packet Tracer simulation file.
- `01-network-topology.png` – Network topology screenshot.

## Future Improvements

- Complete end-to-end connectivity testing.
- Verify DHCP gateway assignments.
- Implement and validate ACLs.
- Configure SSH-based device management.
- Configure and test DNS and web services.
- Add detailed configuration screenshots.

---

**Author:** Aaron Raj P R

**GitHub:** [aaronraj-pr](https://github.com/aaronraj-pr)
