# Multi-Building Network Infrastructure

A Cisco Packet Tracer simulation of a network infrastructure connecting four buildings through a centralized core network. The design uses VLAN segmentation, Router-on-a-Stick inter-VLAN routing, centralized DHCP, LACP EtherChannel, and access-port security.

This project was developed as an academic Computer Network Management assignment.

- **Simulation:** Cisco Packet Tracer
- **Packet Tracer file:** [`simulation/multi-building-network.pkt`](simulation/multi-building-network.pkt)
- **Configuration documentation:** [`docs/router-switch-cli-configuration.pdf`](docs/router-switch-cli-configuration.pdf)
- **Connectivity test evidence:** [`docs/connectivity-test-results.pdf`](docs/connectivity-test-results.pdf)
- **Bahasa Indonesia:** [README.id.md](README.id.md)

## 1. Network Overview

The design uses Building A as the core/data-center location. Router A provides inter-VLAN routing and centralized DHCP services. Switch A connects to the switches in Buildings B, C, and D through LACP EtherChannel links. Each building has its own LAN VLAN, while wireless clients use a separate VLAN.

### Main components

| Component | Role |
|---|---|
| Router A (Cisco 1941) | Inter-VLAN routing and centralized DHCP |
| Switch A (Cisco 2960) | Core switch connected to Router A and the other building switches |
| Switches B, C, and D (Cisco 2960) | Building access/distribution switches |
| Access points A-D | Wireless access for each building |
| PCs and laptops | Wired and wireless client endpoints |

## 2. VLAN and IP Address Plan

The following networks are taken from the Router A subinterface and DHCP pool configuration.

| VLAN | Network segment | Subnet | Default gateway |
|---:|---|---|---|
| 10 | Building A LAN | `192.168.3.0/24` | `192.168.3.1` |
| 20 | Building B LAN | `10.12.3.0/24` | `10.12.3.1` |
| 30 | Building C LAN | `10.10.3.0/24` | `10.10.3.1` |
| 40 | Building D LAN | `10.20.3.0/24` | `10.20.3.1` |
| 50 | Wireless network | `20.3.0.0/23` | `20.3.0.1` |

## 3. Implemented Features

- **VLAN segmentation:** Separate LAN segments for four buildings and a dedicated wireless VLAN.
- **802.1Q trunking:** Carries the required VLANs across inter-switch and router links.
- **Router-on-a-Stick:** Router A provides the gateway for each VLAN through subinterfaces.
- **Centralized DHCP:** Router A provides DHCP pools for the four building LANs and the wireless network.
- **LACP EtherChannel:** Three port-channel groups connect the building switches.
- **Port security:** Configured access ports use sticky MAC learning and a maximum of three MAC addresses.
- **Unused-port control:** Unused switch ports are administratively shut down.
- **Wireless access:** The wireless network uses the `NET_OFFICE` SSID with WPA2-PSK. The lab key is intentionally not published in this repository.

## 4. Verification

The submitted test documentation contains the following scenarios:

- Wireless laptop connectivity to the VLAN 50 gateway.
- Automatic IP address assignment through DHCP.
- Connectivity between wireless clients and LAN devices across buildings.
- LAN PC connectivity to the gateway in each building.
- Connectivity between PCs in the same VLAN.

See [`docs/connectivity-test-results.pdf`](docs/connectivity-test-results.pdf) for the recorded test evidence.

## 5. Repository Contents

```text
multi-building-network-infrastructure/
├── README.md
├── README.id.md
├── simulation/
│   └── multi-building-network.pkt
└── docs/
    ├── router-switch-cli-configuration.pdf
    └── connectivity-test-results.pdf
```

## 6. Open the Simulation

1. Install Cisco Packet Tracer 8.2.2 or a compatible version.
2. Download `simulation/multi-building-network.pkt`.
3. Open the file in Packet Tracer.
4. Inspect the topology, device configurations, VLANs, EtherChannel groups, and end-device connectivity.
5. Re-run the documented connectivity tests in the simulation.

The `.pkt` file is the primary simulation artifact. PDF files provide the configuration and test documentation.

## 7. Notes

- This is a simulated academic lab, not a production-ready network deployment.
- The wireless key and personal student identifiers are not included in the public repository.
- The original presentation and XML export should be reviewed and sanitized before publication. The XML export contains the wireless key in readable form, and the presentation contains group identifiers.
- No claim is made that this design has been security-audited for production use.
