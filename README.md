# case-study-for-NIP
# Ex. No: 12 – Packet Tracer: Use Ping and Traceroute to Test Network Connectivity
# Date: 10/12/2026
Enterprise Case Study: Vanguard Logistics & Retail Corp.
Company Background
Vanguard Logistics & Retail Corp. is expanding its regional operations and requires a complete overhaul of its network infrastructure. As the newly hired Junior Network Engineering Team, your task is to design, simulate, and verify three distinct network topologies in Cisco Packet Tracer (Lab1.pka, Lab2.pka, and Lab3.pka). Each topology must contain at least 30 active nodes (routers, switches, PCs, servers, and IoT devices) and achieve 100% end-to-end connectivity.

Lab 1: Regional Operations Campus LAN (Lab1.pka)
Scenario:
Vanguard’s main regional campus houses three departments across two adjacent buildings: Administration, Engineering, and Warehouse Operations. Currently, all devices sit in a single flat broadcast domain, causing congestion and security risks.

Technical Requirements:

Topology & Node Count (Minimum 30 Nodes): Deploy 3 Routers, 6 Switches (distribution and access layers), and 21+ End Devices (PCs, department printers, local file servers, and warehouse barcode scanners/IoT sensors).

VLAN Segmentation:

VLAN 10 – Administration

VLAN 20 – Engineering

VLAN 30 – Warehouse & IoT

VLAN 99 – Management & Native VLAN

Inter-VLAN Routing & Links: Configure Router-on-a-Stick (802.1Q trunking) or Layer 3 SVIs so departments can communicate securely, and connect the 3 campus routers using /30 point-to-point links with static or dynamic routing (OSPF).

IPv4 Block: Subnet 10.10.0.0/16 efficiently using VLSM based on host requirements.
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/1f31af64-bb38-4035-b0f7-290dd46f7b5a" />


Lab 2: Branch Office WAN Connectivity (Lab2.pka)
Scenario:
Vanguard operates a central Headquarters (HQ) and two regional distribution hubs (Branch North and Branch South). Branch staff need reliable access to HQ’s internal ERP server, while maintaining local LAN segmentation at each site.

Technical Requirements:

Topology & Node Count (Minimum 30 Nodes): Deploy 3 Routers (HQ-R1, Branch-North-R2, Branch-South-R3), 6 Switches (2 per site), and 21+ End Devices (branch workstations, IP phones/PCs, and HQ application/ERP servers).

Routing Protocol: Implement Static Routing across all WAN links, including a default route (0.0.0.0 0.0.0.0) from the branches toward HQ and a floating static route (administrative distance > 1) on a backup WAN link between Branch North and Branch South.

IPv4 Block: Subnet 172.16.0.0/16 cleanly across HQ LANs, Branch LANs, and /30 serial/Gigabit WAN links.

Lab 3: Multi-Layer Enterprise Core & Server Farm (Lab3.pka)
Scenario:
To support future growth, Vanguard is building a resilient, hierarchical Three-Tier Enterprise Network (Core, Distribution, Access) with centralized network services and automated IP assignment.

Technical Requirements:

Topology & Node Count (Minimum 30 Nodes): Deploy at least 3 Routers (Core/Edge), 8 Switches (2 Core/Distribution switches + 6 Access switches with redundant uplinks), and 19+ End Devices (corporate workstations, IoT environmental sensors, and a dedicated Server Farm).

Centralized Services (Server Farm):

DHCP Server / Router DHCP Pools: Dynamically assign IPv4 addresses, subnet masks, default gateways, and DNS server addresses to all client VLANs (exclude static infrastructure IPs).

DNS & Web/Intranet Server: Host an internal portal accessible by domain name (e.g., intranet.vanguard.local) from any client PC.

Syslog / NTP Server: Centralize system logs and time synchronization across routers and switches.

IPv4 Block: Subnet 192.168.0.0/16 across user VLANs, infrastructure links, and a dedicated /27 Server Farm subnet. (Bonus: Enable dual-stack IPv6 on the Server Farm and Core links.)
IPv4 and IPv6 connectivity issues were diagnosed and resolved using ping and tracert commands. Routers and PCs achieved full dual-stack communication after correcting configuration errors, confirming network restoration and routing accuracy.<br>

