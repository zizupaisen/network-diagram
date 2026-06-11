# FakeCorp Network Simulation

**Super simple explanation**

## Network Diagram
![FakeCorp Network](network-diagram.png)

## What Each Part Does

- **ISP Router**: Connects the FakeCorp network to the external internet.
- **Firewall**: Enforces security policies by inspecting and filtering all inbound/outbound traffic.
- **Core L3 Switch**: Central routing and switching device that interconnects network segments.
- **VLAN10 (Users)**: Dedicated segment for employee workstations (192.168.10.0/24).
- **VLAN20 (Servers)**: Isolated segment for internal servers and applications.
- **VLAN30 (DMZ)**: Demilitarized zone for externally accessible services.
- **Internal DNS**: Authoritative name resolution service for internal domains (e.g., server.fakecorp.local).
- **VPN Concentrator**: Provides secure remote access tunnels for off-site users.
- **Remote Users**: External clients connecting securely via VPN.
