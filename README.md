# Small Office Network – VLANs & Inter-VLAN Routing

## 1. Project Overview

This project demonstrates the design and configuration of a small office network using Cisco Packet Tracer.

The network consists of three departments:

- Human Resources (HR)
- Information Technology (IT)
- Sales

Each department has a separate VLAN and IP subnet. Inter-VLAN communication is implemented using Router-on-a-Stick.

## 2. Network Topology

The network uses:
- 1 × Cisco 2911 Router
- 1 × Cisco 2960 Switch
- 6 × PCs

![Network Topology](screenshots/network-topology.png)

## 3. VLAN Configuration

| Department | VLAN ID | Network |
|---|---:|---|
| HR | 10 | 192.168.10.0/24 |
| IT | 20 | 192.168.20.0/24 |
| Sales | 30 | 192.168.30.0/24 |

### Switch Port Assignment

| Switch Port | Device | VLAN |
|---|---|---:|
| Fa0/3 | HR-PC1 | 10 |
| Fa0/7 | HR-PC2 | 10 |
| Fa0/2 | IT-PC1 | 20 |
| Fa0/6 | IT-PC2 | 20 |
| Fa0/1 | SALES-PC1 | 30 |
| Fa0/5 | SALES-PC2 | 30 |
| Gig0/1 | Router Gig0/0 | Trunk |

### VLAN Verification

![VLAN Configuration](screenshots/vlan-configuration.png)

## 4. IP Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| HR-PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| HR-PC2 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| IT-PC1 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| IT-PC2 | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |
| SALES-PC1 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| SALES-PC2 | 192.168.30.12 | 255.255.255.0 | 192.168.30.1 |

## 5. Trunk Configuration

The switch port GigabitEthernet0/1 was configured as a trunk port using IEEE 802.1Q.

![Trunk Configuration](screenshots/trunk-configuration.png)

## 6. Router Configuration

Router-on-a-Stick was configured using three subinterfaces on GigabitEthernet0/0.

| Subinterface | VLAN | IP Address |
|---|---:|---|
| G0/0.10 | 10 | 192.168.10.1 |
| G0/0.20 | 20 | 192.168.20.1 |
| G0/0.30 | 30 | 192.168.30.1 |

![Router Configuration](screenshots/router-configuration.png)

## 7. Connectivity Testing

Connectivity was tested using the ping command from HR-PC1 to the other five PCs.

### Connectivity Test – Part 1

![Connectivity Test 1](screenshots/connectivity-test-1.png)

### Connectivity Test – Part 2

![Connectivity Test 2](screenshots/connectivity-test-2.png)

**Final Result:** All five final connectivity tests completed successfully with 0% packet loss.

## 8. Skills Demonstrated

- Cisco Packet Tracer
- VLAN Configuration
- Access and Trunk Ports
- IEEE 802.1Q
- Router-on-a-Stick
- Inter-VLAN Routing
- IPv4 Addressing and Subnetting
- Default Gateway Configuration
- Network Troubleshooting
- Cisco IOS CLI

## 9. Project Files

- `Small_Office_Network.pkt` – Packet Tracer project file.
- `screenshots/` – Network configuration and connectivity screenshots.

## 10. Conclusion

Successfully designed and configured a small office network with three departments using VLAN segmentation and Inter-VLAN Routing.

Verified connectivity between all six PCs through successful ping tests.
