# Two-Site Network: Subnetting, VLANs, OSPF & DHCP (Cisco Packet Tracer)

A two-router network connecting three subnets, built in Cisco Packet Tracer. It started as a class lab using static routes; I rebuilt it from scratch with VLANs, router-on-a-stick inter-VLAN routing, OSPF dynamic routing and DHCP.

**Skills:** IPv4 subnetting/VLSM · VLANs & 802.1Q trunking · Router-on-a-stick · OSPF · DHCP · Cisco IOS CLI · Troubleshooting

## Topology

![Network topology](networking%20project%20screenshots/network-topology.png)

## Addressing plan

| Network | VLAN | Subnet | Mask | Gateway |
|---------|------|--------|------|---------|
| WRM1 | 1 (default) | 192.168.111.0/24 | 255.255.255.0 | 192.168.111.1 (R1) |
| WRM2A | 10 | 192.168.121.0/25 | 255.255.255.128 | 192.168.121.1 (R2) |
| WRM2B | 20 | 192.168.121.128/25 | 255.255.255.128 | 192.168.121.254 (R2) |
| R1–R2 link | – | 192.168.1.0/29 | 255.255.255.248 | R1 .1 / R2 .6 |

## Devices and cabling

| Device | Port | Connects to |
|--------|------|-------------|
| R1 (2911) | G0/0 | SW1 G0/1 (WRM1 LAN) |
| R1 (2911) | G0/1 | R2 G0/1 |
| R2 (2911) | G0/0 | SW2 G0/1 (802.1Q trunk) |
| SW1 (2960) | Fa0/1–2 | WRM1 PCs |
| SW2 (2960) | Fa0/1–2 | WRM2A PCs (VLAN 10) |
| SW2 (2960) | Fa0/3–4 | WRM2B PCs (VLAN 20) |

## What I configured

- **Subnetting:** split 192.168.121.0/24 into two /25 subnets (126 usable hosts each) and used a /29 for the router-to-router link
- **VLANs & trunking:** both WRM2 subnets share one switch, separated into VLAN 10 and VLAN 20, with an 802.1Q trunk to R2
- **Router-on-a-stick:** R2 routes between the VLANs over a single trunk link, using subinterfaces `G0/0.10` and `G0/0.20`
- **OSPF (area 0):** R1 and R2 learn each other's networks automatically instead of using static routes; LAN interfaces are passive so no OSPF hellos are sent to PCs
- **DHCP:** each router hands out addresses to its own subnets. Gateway addresses are excluded from the pools, so routers keep static IPs while PCs use DHCP

## Verification

### VLANs and trunk

Ports Fa0/1–2 are in VLAN 10 and Fa0/3–4 in VLAN 20 (`show vlan brief`). G0/1 trunks both VLANs to R2 (`show interfaces trunk`).

![VLANs](networking%20project%20screenshots/vlan-brief.png)

![Trunk](networking%20project%20screenshots/trunk.png)

### Router-on-a-stick

R2's subinterfaces `G0/0.10` and `G0/0.20` are up with their gateway addresses (`show ip interface brief`).

![R2 interfaces](networking%20project%20screenshots/interfaces.png)

### OSPF

R1 and R2 form a FULL adjacency (`show ip ospf neighbor`), and R1 learns both WRM2 subnets through OSPF, shown as routes marked **O** (`show ip route`).

![OSPF neighbor](networking%20project%20screenshots/ospf-neighbor.png)

![Routing table](networking%20project%20screenshots/routing-cable.png)

### DHCP

PCs receive their address, mask and gateway automatically (`ipconfig`), and the router shows the leases it handed out (`show ip dhcp binding`).

![PC address from DHCP](networking%20project%20screenshots/dhcp-pc.png)

![DHCP bindings](networking%20project%20screenshots/dhcp-bindings.png)

### End-to-end connectivity

Pings from WRM1 reach both VLANs. TTL=126 shows the packets crossed two routers, and `tracert` shows the path R1 → R2 → PC.

![Ping](networking%20project%20screenshots/ping.png)

![Traceroute](networking%20project%20screenshots/tracert.png)

## Problems I solved

- **Commands rejected with "Invalid input detected":** I was typing configuration commands in the wrong IOS mode. I learned the mode structure (`>`, `#`, `(config)#`, `(config-if)#`) and to read the prompt before each command.
- **All PCs on SW2 failed DHCP:** SW2 was plugged into R2's G0/1, but the VLAN subinterfaces were configured on G0/0, so tagged traffic never reached them. I found it with `show ip interface brief` and by checking the cabling, then moved the SW2 cable to G0/0 and used G0/1 for the link to R1.

## Files

- [packet-tracer/two-site-network.pkt](packet-tracer/two-site-network.pkt): open with Cisco Packet Tracer 8.x or newer
- [configs/](configs): running configurations for each device (passwords removed)
  - [R1](configs/R1.txt) · [R2](configs/R2.txt) · [SW1](configs/SW1.txt) · [SW2](configs/SW2.txt)
