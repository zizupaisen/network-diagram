# FakeCorp Network Simulation

**Super simple explanation**

## Network Diagram
![FakeCorp Network](network-diagram.png)

## What Each Part Does

- **ISP Router**: Box that connects your whole fake company to the real internet.
- **Firewall**: Security guard. Checks all traffic and blocks bad stuff.
- **Core L3 Switch**: Main traffic cop. Connects everything and sends data between different groups.
- **VLAN10 (Users)**: Separate area for normal employee computers (like 192.168.10.x addresses).
- **VLAN20 (Servers)**: Separate area for company files and apps.
- **VLAN30 (DMZ)**: Safe zone for things the internet can see (like a website).
- **Internal DNS**: Phone book. Turns names like "server.fakecorp.local" into numbers (IP addresses).
- **VPN Concentrator**: Makes secure tunnels so people working from home can safely connect.
- **Remote Users**: People outside the office connecting through VPN.