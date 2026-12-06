# SmartOffice | Computer Networks & IoT

**Developer:** Şevin Hatice Yağcı  
**Academic project:** Computer Networks, Fenerbahçe University

A networking lab combining segmented IPv4 networks, automatic address allocation, routing and smart-office IoT automation. The implementation uses Cisco Packet Tracer and a separate OpenWrt-based GNS3 lab.

## Project overview

- Cisco Packet Tracer: VLAN segmentation, router-on-a-stick, DHCP and static routing.
- Smart office: four IoT devices, a home gateway, a registration server and four automation rules.
- GNS3: OpenWrt router, two IPv4 LANs, two Ethernet switches and four VPCS clients.

## Cisco Packet Tracer

![Smart office network diagram](diagrams/packet-tracer.svg)

The topology consists of two Cisco 2911 routers, two 2960 switches, four PCs, one registration server, one home gateway and four IoT devices. Personnel and management use separate VLANs with 802.1Q router-on-a-stick routing. DHCP provides client addresses, and static routes connect the office networks.

| Network | Subnet | Gateway |
| --- | --- | --- |
| Personnel (VLAN 10) | 192.168.10.0/24 | 192.168.10.1 |
| Management (VLAN 20) | 192.168.20.0/24 | 192.168.20.1 |
| Router transit | 10.0.0.0/30 | R1 .1 / R2 .2 |
| Office B | 192.168.30.0/24 | 192.168.30.1 |
| IoT WAN | 192.168.40.0/24 | 192.168.40.1 |
| IoT wireless LAN | 192.168.25.0/24 | 192.168.25.1 |

See [Packet Tracer configuration notes](docs/packet-tracer-configuration.md).

### IoT automation

Four devices register with the simulated IoT server at 192.168.30.2.

| Condition | Action |
| --- | --- |
| Temperature > 28 °C | Fan High |
| Temperature < 25 °C | Fan Off |
| Motion detected | Light On |
| No motion detected | Light Off |

Separate fan thresholds avoid rapid switching. The fan was observed in High at 37.28 °C and Off at 19.47 °C. The light-on response was observed; the light-off rule was configured but needs a separate live verification.

## GNS3 DHCP lab

![GNS3 network diagram](diagrams/gns3.svg)

OpenWrt 24.10.2 runs in GNS3 2.2.61 using GNS3 VM and VMware Workstation. A single router connects two Ethernet switches and four VPCS clients. LAN 1 uses eth0/br-lan; LAN 2 uses eth2. Both logical interfaces belong to the LAN firewall zone, allowing communication between the two local subnets.

| LAN | Gateway | DHCP range | Lease |
| --- | --- | --- | --- |
| LAN 1 | 192.168.50.1/24 | 192.168.50.100–199 | 12 h |
| LAN 2 | 192.168.60.1/24 | 192.168.60.100–199 | 12 h |

### Observed test results

| Host | DHCP address obtained |
| --- | --- |
| PC1 | 192.168.50.177/24 |
| PC2 | 192.168.50.178/24 |
| PC3 | 192.168.60.179/24 |
| PC4 | 192.168.60.180/24 |

PC1 received five responses from each of the two gateways and three peer PCs: **25/25 replies, 0% packet loss** in this test run. Addresses may change on later DHCP requests.

## Reproducing the GNS3 lab

1. Install GNS3 and configure its VM. Obtain the OpenWrt x86-64 image from the official [OpenWrt release directory](https://downloads.openwrt.org/releases/24.10.2/targets/x86/64/).
2. Add a router, two Ethernet switches and four VPCS clients. Connect router Ethernet0 to Switch1 and Ethernet2 to Switch2; attach two clients to each switch.
3. On a fresh OpenWrt instance, check that the default LAN uses br-lan/eth0, eth2 is free and firewall zone 0 is named lan. Apply the commands in [GNS3 configuration notes](docs/gns3-configuration.md) only in the isolated lab.
4. On each VPCS client run `ip dhcp`, `show ip` and `save`. Check `cat /tmp/dhcp.leases` on OpenWrt and ping the gateways and peers using their current addresses.

## Scope of this public edition

This repository documents the lab design and observed results. Diagrams are reconstructed schematics, not simulator screenshots. Original simulator project binaries, OS images, academic submission report and credential-bearing configuration are intentionally excluded. The public reproduction notes are not a portable simulator export and have not been independently rerun.
