<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:A78BFA,100:134E4A&height=230&section=header&text=Enterprise%20Network%20Documentation&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=phpIPAM%20%C2%B7%20VLSM%20%C2%B7%20VLANs%20%C2%B7%20Inter-VLAN%20routing%20%C2%B7%20Audit%20%C2%B7%20Planted%20faults&descSize=17&descAlignY=58" alt="Enterprise Network Documentation" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/IPAM-phpIPAM_1.9.4-A78BFA?style=for-the-badge&labelColor=134E4A" alt="phpIPAM 1.9.4" />
  <img src="https://img.shields.io/badge/PLATFORM-Ping_My_Network-134E4A?style=for-the-badge&labelColor=A78BFA" alt="Ping My Network" />
  <img src="https://img.shields.io/badge/OS-Cisco_IOS-A78BFA?style=for-the-badge&labelColor=134E4A" alt="Cisco IOS" />
  <img src="https://img.shields.io/badge/HOST-Ubuntu_26.04_on_WSL2-134E4A?style=for-the-badge&labelColor=A78BFA" alt="Ubuntu 26.04 on WSL2" />
  <br />
  <img src="https://img.shields.io/badge/ADDRESSING-VLSM_10.10.0.0%2F24-A78BFA?style=for-the-badge&labelColor=134E4A" alt="VLSM 10.10.0.0/24" />
  <img src="https://img.shields.io/badge/VLANS-5-134E4A?style=for-the-badge&labelColor=A78BFA" alt="5 VLANs" />
  <img src="https://img.shields.io/badge/FAULTS-3_planted%2C_3_fixed-A78BFA?style=for-the-badge&labelColor=134E4A" alt="3 planted faults, 3 fixed" />
  <img src="https://img.shields.io/badge/EVIDENCE-25_figures-134E4A?style=for-the-badge&labelColor=A78BFA" alt="25 figures" />
</p>

<p align="center">
  <b>An IPAM-driven enterprise campus: the plan is recorded in phpIPAM, the network is built on Cisco IOS, and an audit shows that the two agree.</b>
</p>

| Question | Answer |
|---|---|
| What is it? | A small campus network documented in phpIPAM and built on Cisco IOS in Ping My Network. |
| What is proven? | 5 VLANs, 8 subnets, 15 addresses and 2 trunks match phpIPAM line by line. 3 planted faults were found and fixed. |
| Evidence | 25 numbered figures in `images/`, 5 device configs in `configs/`, 3 diagrams in `diagrams/`, 1 runbook in `docs/`. |
| Not covered | Real hardware, DHCP, NAT, ACLs and automatic phpIPAM discovery (see section 12). |

---

## 01 · 🧭 Network design
<img src="https://img.shields.io/badge/01-NETWORK_DESIGN-134E4A?style=for-the-badge&labelColor=A78BFA" alt="01 Network design" />

What this lab builds and proves:

- A VLSM IP plan for management, operations, finance, servers, guest and two routed /30 links.
- 5 VLANs and 2 trunks, each with a real `allowed vlan` list.
- Inter-VLAN routing on a Layer 3 switch.
- A routed /30 link to an edge router, with static routes.
- An audit that compares every phpIPAM entry with the network.
- Three planted faults (wrong mask, VLAN missing on a trunk, wrong gateway), found and fixed.

<p align="center">
  <img src="images/01-topology-pingmynetwork.png" width="90%" alt="Figure 01 Topology in Ping My Network" /><br />
  <sub><b>Figure 01.</b> The lab as built in Ping My Network: 9 nodes, all running.</sub>
</p>

**Devices**

| Device | Role | phpIPAM type | Main address | Notes |
|---|---|---|---|---|
| CORE-L3 | Layer 3 core switch, inter-VLAN routing | Switch | 10.10.0.241 (Vlan10) | Owns the gateway of every VLAN |
| ACC-SW1 | Layer 2 access switch | Switch | 10.10.0.242 (Vlan10) | Carries VLANs 10, 20, 30 |
| ACC-SW2 | Layer 2 access switch | Switch | 10.10.0.243 (Vlan10) | Carries VLANs 10, 40, 50 |
| EDGE-R | Edge router | Router | 10.10.0.250 (G0/0) | Static routes only |
| ISP-SIM | Simulated ISP router | Router | 10.10.0.254 (G0/0) | Loopback0 198.51.100.1 is a pretend internet address |

**End hosts**

| Host | VLAN | Address | Mask | Gateway |
|---|---|---|---|---|
| PC-OPS | 20 | 10.10.0.10 | 255.255.255.128 | 10.10.0.1 |
| PC-FIN | 30 | 10.10.0.140 | 255.255.255.192 | 10.10.0.129 |
| PC-GUEST | 50 | 10.10.0.200 | 255.255.255.224 | 10.10.0.193 |
| SRV-1 | 40 | 10.10.0.230 | 255.255.255.240 | 10.10.0.225 |

**Cables, both ends of every link**

| Cable | From (device, port) | To (device, port) | Purpose |
|---|---|---|---|
| C1 | CORE-L3 F0/1 | ACC-SW1 F0/1 | Trunk, VLANs 10, 20, 30 |
| C2 | CORE-L3 F0/2 | ACC-SW2 F0/1 | Trunk, VLANs 10, 40, 50 |
| C3 | CORE-L3 G0/1 | EDGE-R G0/0 | Routed link 10.10.0.248/30 |
| C4 | EDGE-R G0/1 | ISP-SIM G0/0 | Routed link 10.10.0.252/30 |
| C5 | ACC-SW1 F0/2 | PC-OPS F0 | Access port, VLAN 20 |
| C6 | ACC-SW1 F0/3 | PC-FIN F0 | Access port, VLAN 30 |
| C7 | ACC-SW2 F0/2 | SRV-1 F0 | Access port, VLAN 40 |
| C8 | ACC-SW2 F0/3 | PC-GUEST F0 | Access port, VLAN 50 |

> **Port note.** The simulator switches only have two Gigabit ports, so the switch links use FastEthernet. This is a lab choice. In production, links between network devices use GigabitEthernet or faster.

---

## 02 · 🗺️ Diagrams
<img src="https://img.shields.io/badge/02-DIAGRAMS-134E4A?style=for-the-badge&labelColor=A78BFA" alt="02 Diagrams" />

All three diagrams are drawn from the lab in Figure 01 and from the verified outputs in this repo. Nothing in them is invented. Racks and room locations are not shown, because the lab has no physical equipment.

<p align="center">
  <img src="diagrams/physical-topology.svg" width="100%" alt="Diagram A Physical topology" /><br />
  <sub><b>Diagram A.</b> Physical topology: devices, ports and cables C1 to C8.</sub>
</p>

<p align="center">
  <img src="diagrams/logical-topology.svg" width="100%" alt="Diagram B Logical topology" /><br />
  <sub><b>Diagram B.</b> Logical topology: VLANs, subnets, gateways, routed links and static routes.</sub>
</p>

<p align="center">
  <img src="diagrams/data-path-animated.svg" width="100%" alt="Diagram C Animated data path" /><br />
  <sub><b>Diagram C.</b> Animated data path. Flow A is a ping from PC-OPS to SRV-1. Flow B is a trace from PC-OPS to 198.51.100.1. It is an illustration built from the real results in Figures 14 to 16.</sub>
</p>

---

## 03 · 🧮 VLSM address plan
<img src="https://img.shields.io/badge/03-VLSM_ADDRESS_PLAN-134E4A?style=for-the-badge&labelColor=A78BFA" alt="03 VLSM address plan" />

The block `10.10.0.0/24` is cut from the largest need to the smallest, so nothing overlaps and nothing is wasted.

| Block | Use | VLAN | Design target | Network | Mask | Usable hosts | Gateway or link ends |
|---|---|---|---|---|---|---|---|
| 1 | Operations | 20 | 100 hosts | 10.10.0.0/25 | 255.255.255.128 | 126 | 10.10.0.1 |
| 2 | Finance | 30 | 50 hosts | 10.10.0.128/26 | 255.255.255.192 | 62 | 10.10.0.129 |
| 3 | Guest | 50 | 25 hosts | 10.10.0.192/27 | 255.255.255.224 | 30 | 10.10.0.193 |
| 4 | Servers | 40 | 12 hosts | 10.10.0.224/28 | 255.255.255.240 | 14 | 10.10.0.225 |
| 5 | Management | 10 | 6 devices | 10.10.0.240/29 | 255.255.255.248 | 6 | 10.10.0.241 |
| 6 | Link CORE-L3 to EDGE-R | none | 2 ends | 10.10.0.248/30 | 255.255.255.252 | 2 | .249 CORE-L3 G0/1, .250 EDGE-R G0/0 |
| 7 | Link EDGE-R to ISP-SIM | none | 2 ends | 10.10.0.252/30 | 255.255.255.252 | 2 | .253 EDGE-R G0/1, .254 ISP-SIM G0/0 |

The seven blocks add up to 256 addresses, which is the whole /24.

<p align="center">
  <img src="images/03-phpipam-vlsm-subnet-tree.png" width="90%" alt="Figure 03 phpIPAM subnet tree" /><br />
  <sub><b>Figure 03.</b> phpIPAM shows the plan as a tree. Strict mode accepted every subnet with no overlap, and each VLAN subnet is linked to its VLAN.</sub>
</p>

---

## 04 · 🗂️ phpIPAM documentation
<img src="https://img.shields.io/badge/04-PHPIPAM_DOCUMENTATION-134E4A?style=for-the-badge&labelColor=A78BFA" alt="04 phpIPAM documentation" />

phpIPAM runs on Ubuntu 26.04 LTS inside WSL2 and is opened in the Windows browser.

| Component | Version |
|---|---|
| Operating system | Ubuntu 26.04.1 LTS (WSL2) |
| Web server | Apache 2 (site root points to phpIPAM's `public/` folder) |
| Database | MariaDB 11.8.6 |
| PHP | 8.5.4 |
| phpIPAM | 1.9.4 (git clone, helper libraries installed with Composer) |

The demo sections and VLANs that phpIPAM ships with were deleted first. Everything below was entered by hand: 1 section, 5 VLANs, 8 subnets, 5 devices and 15 addresses.

<p align="center">
  <img src="images/02-phpipam-section.png" width="90%" alt="Figure 02 phpIPAM section" /><br />
  <sub><b>Figure 02.</b> The section "Enterprise Campus" with Strict mode on. Operators have write access and Guests have read access.</sub>
</p>

<p align="center">
  <img src="images/04-phpipam-device-inventory.png" width="90%" alt="Figure 04 phpIPAM device inventory" /><br />
  <sub><b>Figure 04.</b> The device inventory. The "Number of hosts" column counts the addresses linked to each device.</sub>
</p>

<p align="center">
  <img src="images/05-phpipam-address-register.png" width="90%" alt="Figure 05 phpIPAM address register" /><br />
  <sub><b>Figure 05.</b> All 15 addresses, grouped by subnet (phpIPAM Search for 10.10.0).</sub>
</p>

**IP address register** (the same 15 entries as Figure 05)

| IP address | Hostname | Description | phpIPAM device | Subnet |
|---|---|---|---|---|
| 10.10.0.1 | CORE-L3 | CORE-L3 Vlan20 SVI - OPERATIONS | CORE-L3 | 10.10.0.0/25 |
| 10.10.0.10 | PC-OPS | PC-OPS on ACC-SW1 F0/2 | none | 10.10.0.0/25 |
| 10.10.0.129 | CORE-L3 | CORE-L3 Vlan30 SVI - FINANCE | CORE-L3 | 10.10.0.128/26 |
| 10.10.0.140 | PC-FIN | PC-FIN on ACC-SW1 F0/3 | none | 10.10.0.128/26 |
| 10.10.0.193 | CORE-L3 | CORE-L3 Vlan50 SVI - GUEST | CORE-L3 | 10.10.0.192/27 |
| 10.10.0.200 | PC-GUEST | PC-GUEST on ACC-SW2 F0/3 | none | 10.10.0.192/27 |
| 10.10.0.225 | CORE-L3 | CORE-L3 Vlan40 SVI - SERVERS | CORE-L3 | 10.10.0.224/28 |
| 10.10.0.230 | SRV-1 | SRV-1 on ACC-SW2 F0/2 | none | 10.10.0.224/28 |
| 10.10.0.241 | CORE-L3 | CORE-L3 Vlan10 SVI - MANAGEMENT | CORE-L3 | 10.10.0.240/29 |
| 10.10.0.242 | ACC-SW1 | ACC-SW1 Vlan10 Management | ACC-SW1 | 10.10.0.240/29 |
| 10.10.0.243 | ACC-SW2 | ACC-SW2 Vlan10 Management | ACC-SW2 | 10.10.0.240/29 |
| 10.10.0.249 | CORE-L3 | CORE-L3 G0/1 routed link to EDGE-R | CORE-L3 | 10.10.0.248/30 |
| 10.10.0.250 | EDGE-R | EDGE-R G0/0 routed link to CORE-L3 | EDGE-R | 10.10.0.248/30 |
| 10.10.0.253 | EDGE-R | EDGE-R G0/1 routed link to ISP-SIM | EDGE-R | 10.10.0.252/30 |
| 10.10.0.254 | ISP-SIM | ISP-SIM G0/0 routed link to EDGE-R | ISP-SIM | 10.10.0.252/30 |

---

## 05 · 🔌 VLANs, trunks and inter-VLAN routing
<img src="https://img.shields.io/badge/05-VLANS_TRUNKS_ROUTING-134E4A?style=for-the-badge&labelColor=A78BFA" alt="05 VLANs, trunks and inter-VLAN routing" />

| Trunk | CORE-L3 port | Access switch port | Allowed VLANs | Encapsulation |
|---|---|---|---|---|
| C1 | F0/1 | ACC-SW1 F0/1 | 10, 20, 30 | 802.1Q, native VLAN 1 |
| C2 | F0/2 | ACC-SW2 F0/1 | 10, 40, 50 | 802.1Q, native VLAN 1 |

Each trunk carries only the VLANs its switch needs. Inter-VLAN routing is done with `ip routing` and one SVI per VLAN on CORE-L3:

| SVI | Address | Mask |
|---|---|---|
| Vlan10 | 10.10.0.241 | 255.255.255.248 |
| Vlan20 | 10.10.0.1 | 255.255.255.128 |
| Vlan30 | 10.10.0.129 | 255.255.255.192 |
| Vlan40 | 10.10.0.225 | 255.255.255.240 |
| Vlan50 | 10.10.0.193 | 255.255.255.224 |

<p align="center">
  <img src="images/06-core-interfaces-and-trunks.png" width="90%" alt="Figure 06 CORE-L3 interfaces and trunks" /><br />
  <sub><b>Figure 06.</b> CORE-L3: every SVI and the routed port are up/up, and the trunks show the allowed VLAN lists.</sub>
</p>

<p align="center">
  <img src="images/07-core-vlan-brief.png" width="90%" alt="Figure 07 CORE-L3 VLAN brief" /><br />
  <sub><b>Figure 07.</b> CORE-L3 knows VLANs 10 to 50, with the same names as phpIPAM.</sub>
</p>

<p align="center">
  <img src="images/08-acc-sw1-vlans-and-trunks.png" width="90%" alt="Figure 08 ACC-SW1 VLANs and trunk" /><br />
  <sub><b>Figure 08.</b> ACC-SW1: VLANs 10, 20, 30. F0/2 is in VLAN 20, F0/3 is in VLAN 30, and the trunk allows 10, 20, 30.</sub>
</p>

<p align="center">
  <img src="images/09-acc-sw2-vlans-and-trunk.png" width="90%" alt="Figure 09 ACC-SW2 VLANs and trunk" /><br />
  <sub><b>Figure 09.</b> ACC-SW2: VLANs 10, 40, 50. F0/2 is in VLAN 40, F0/3 is in VLAN 50, and the trunk allows 10, 40, 50.</sub>
</p>

---

## 06 · 🛣️ Routed links and static routes
<img src="https://img.shields.io/badge/06-ROUTED_LINKS_AND_ROUTES-134E4A?style=for-the-badge&labelColor=A78BFA" alt="06 Routed links and static routes" />

| Device | Route | Next hop | Why |
|---|---|---|---|
| CORE-L3 | 0.0.0.0/0 | 10.10.0.250 | Send everything unknown to EDGE-R |
| EDGE-R | 0.0.0.0/0 | 10.10.0.254 | Send everything unknown towards ISP-SIM |
| EDGE-R | 10.10.0.0/24 | 10.10.0.249 | Return path into the campus |
| ISP-SIM | 10.10.0.0/24 | 10.10.0.253 | Return path to the campus |

Static routes only. There is no NAT and no routing protocol in this lab.

<p align="center">
  <img src="images/10-core-routing-table.png" width="90%" alt="Figure 10 CORE-L3 routing table" /><br />
  <sub><b>Figure 10.</b> CORE-L3 routing table: five connected VLAN subnets, the routed /30, and the default route via 10.10.0.250.</sub>
</p>

<p align="center">
  <img src="images/11-edge-router-interfaces-and-routes.png" width="90%" alt="Figure 11 EDGE-R interfaces and routes" /><br />
  <sub><b>Figure 11.</b> EDGE-R: both routed interfaces up/up, the default route via 10.10.0.254, and 10.10.0.0/24 via 10.10.0.249.</sub>
</p>

<p align="center">
  <img src="images/12-isp-router-interfaces-and-routes.png" width="90%" alt="Figure 12 ISP-SIM interfaces and routes" /><br />
  <sub><b>Figure 12.</b> ISP-SIM: the link to EDGE-R, Loopback0 198.51.100.1, and the return route to the campus.</sub>
</p>

---

## 07 · ✅ Connectivity tests
<img src="https://img.shields.io/badge/07-CONNECTIVITY_TESTS-134E4A?style=for-the-badge&labelColor=A78BFA" alt="07 Connectivity tests" />

| Test | From | To | Result | Figure |
|---|---|---|---|---|
| Ping | CORE-L3 | 10.10.0.242 and 10.10.0.243 (access switches) | 100 percent (5/5) each | 13 |
| Ping | PC-OPS | Gateway 10.10.0.1 | Replies, TTL 255 | 14 |
| Ping | PC-OPS | SRV-1 10.10.0.230 | Replies, TTL 127 | 14 |
| Ping | PC-OPS | Pretend internet 198.51.100.1 | Replies, TTL 253 | 14 |
| Trace | PC-OPS | 10.10.0.230 | 2 hops: 10.10.0.1, then the server | 15 |
| Trace | PC-OPS | 198.51.100.1 | 3 hops: 10.10.0.1, 10.10.0.250, then the destination | 15 |
| Ping | SRV-1 | PC-OPS, PC-FIN, PC-GUEST | Replies, TTL 127 each | 16 |

The hop counts only include routers and the Layer 3 switch. Layer 2 switches do not change the TTL, so they never appear in a trace.

<p align="center">
  <img src="images/13-core-ping-switch-management.png" width="90%" alt="Figure 13 CORE-L3 pings the access switches" /><br />
  <sub><b>Figure 13.</b> CORE-L3 reaches both access-switch management addresses.</sub>
</p>

<p align="center">
  <img src="images/14-pc-ops-connectivity.png" width="90%" alt="Figure 14 PC-OPS connectivity" /><br />
  <sub><b>Figure 14.</b> PC-OPS: its address settings, and pings to the gateway, SRV-1 and 198.51.100.1.</sub>
</p>

<p align="center">
  <img src="images/15-pc-ops-traceroute.png" width="90%" alt="Figure 15 PC-OPS traceroute" /><br />
  <sub><b>Figure 15.</b> Traceroute from PC-OPS to SRV-1 (2 hops) and to 198.51.100.1 (3 hops).</sub>
</p>

<p align="center">
  <img src="images/16-srv1-ping-other-vlans.png" width="90%" alt="Figure 16 SRV-1 pings the other VLANs" /><br />
  <sub><b>Figure 16.</b> SRV-1 reaches hosts in VLANs 20, 30 and 50 through CORE-L3.</sub>
</p>

---

## 08 · 🔍 IPAM-versus-network audit
<img src="https://img.shields.io/badge/08-IPAM_VS_NETWORK_AUDIT-134E4A?style=for-the-badge&labelColor=A78BFA" alt="08 IPAM versus network audit" />

**Method.** Take every entry in phpIPAM, find the same fact on the device, and compare. There is no loose pass mark: every line must match, and one mismatch is a finding.

```
show vlan brief
show interfaces trunk
show ip interface brief
show running-config | section ^interface
ipconfig                      (on the hosts)
```

`show ip interface brief` does not print masks, so the masks come from the config extracts in `configs/` and from `ipconfig` on the hosts.

**VLANs**

| VLAN | phpIPAM name | CORE-L3 (Fig 07) | ACC-SW1 (Fig 08) | ACC-SW2 (Fig 09) | Result |
|---|---|---|---|---|---|
| 10 | MANAGEMENT | MANAGEMENT | MANAGEMENT | MANAGEMENT | ✅ Match |
| 20 | OPERATIONS | OPERATIONS | OPERATIONS | not carried | ✅ Match |
| 30 | FINANCE | FINANCE | FINANCE | not carried | ✅ Match |
| 40 | SERVERS | SERVERS | not carried | SERVERS | ✅ Match |
| 50 | GUEST | GUEST | not carried | GUEST | ✅ Match |

**Trunks** (phpIPAM device descriptions, Figure 04)

| Trunk | phpIPAM plan | CORE-L3 side | Access switch side | Result |
|---|---|---|---|---|
| C1 | VLANs 10, 20, 30 | Fa0/1 allows 10,20,30 (Fig 06) | Fa0/1 allows 10,20,30 (Fig 08) | ✅ Match |
| C2 | VLANs 10, 40, 50 | Fa0/2 allows 10,40,50 (Fig 06) | Fa0/1 allows 10,40,50 (Fig 09) | ✅ Match |

**Addresses**

| IP address | Host | phpIPAM subnet and mask | Network evidence | Result |
|---|---|---|---|---|
| 10.10.0.1 | CORE-L3 Vlan20 | 10.10.0.0/25, 255.255.255.128 | Fig 06, CORE-L3.txt | ✅ Match |
| 10.10.0.10 | PC-OPS | 10.10.0.0/25, 255.255.255.128 | Fig 14 (ipconfig) | ✅ Match |
| 10.10.0.129 | CORE-L3 Vlan30 | 10.10.0.128/26, 255.255.255.192 | Fig 06, CORE-L3.txt | ✅ Match |
| 10.10.0.140 | PC-FIN | 10.10.0.128/26, 255.255.255.192 | Fig 25 (ipconfig) | ✅ Match |
| 10.10.0.193 | CORE-L3 Vlan50 | 10.10.0.192/27, 255.255.255.224 | Fig 06, CORE-L3.txt | ✅ Match |
| 10.10.0.200 | PC-GUEST | 10.10.0.192/27, 255.255.255.224 | Fig 19 (ipconfig) | ✅ Match |
| 10.10.0.225 | CORE-L3 Vlan40 | 10.10.0.224/28, 255.255.255.240 | Fig 06, CORE-L3.txt | ✅ Match |
| 10.10.0.230 | SRV-1 | 10.10.0.224/28, 255.255.255.240 | Fig 16 (ipconfig) | ✅ Match |
| 10.10.0.241 | CORE-L3 Vlan10 | 10.10.0.240/29, 255.255.255.248 | Fig 06, CORE-L3.txt | ✅ Match |
| 10.10.0.242 | ACC-SW1 Vlan10 | 10.10.0.240/29, 255.255.255.248 | Fig 13 (ping), ACC-SW1.txt | ✅ Match |
| 10.10.0.243 | ACC-SW2 Vlan10 | 10.10.0.240/29, 255.255.255.248 | Fig 13 (ping), ACC-SW2.txt | ✅ Match |
| 10.10.0.249 | CORE-L3 G0/1 | 10.10.0.248/30, 255.255.255.252 | Fig 06, CORE-L3.txt | ✅ Match |
| 10.10.0.250 | EDGE-R G0/0 | 10.10.0.248/30, 255.255.255.252 | Fig 11, EDGE-R.txt | ✅ Match |
| 10.10.0.253 | EDGE-R G0/1 | 10.10.0.252/30, 255.255.255.252 | Fig 11, EDGE-R.txt | ✅ Match |
| 10.10.0.254 | ISP-SIM G0/0 | 10.10.0.252/30, 255.255.255.252 | Fig 12, ISP-SIM.txt | ✅ Match |

**Baseline result:** 5 of 5 VLANs, 2 of 2 trunks (4 ends) and 15 of 15 addresses match. This is the clean state that the three faults below were planted into.

---

## 09 · 🧪 Planted faults and troubleshooting matrix
<img src="https://img.shields.io/badge/09-PLANTED_FAULTS-134E4A?style=for-the-badge&labelColor=A78BFA" alt="09 Planted faults and troubleshooting matrix" />

Three faults were planted one at a time into the clean network. Each one was found, fixed, and proven fixed. A fault was only called fixed after the same checks passed again.

| # | Fault planted | What you see | How it was found | Root cause | Fix | Evidence |
|---|---|---|---|---|---|---|
| 1 | Wrong mask on PC-GUEST: 255.255.255.0 instead of 255.255.255.224 | Nothing. Pings still work, because the Layer 3 switch answers for remote addresses (proxy ARP, on by default). | Audit: the PC's mask differs from phpIPAM. `arp -a` shows 10.10.0.10 and the gateway sharing one physical address. | The host thinks far-away addresses are on its own network. | Set the mask back to 255.255.255.224 | Figs 17, 18, 19 |
| 2 | VLAN 40 removed from the CORE-L3 trunk to ACC-SW2 | SRV-1 cannot reach its gateway. The reply "Destination host unreachable" comes from SRV-1's own address. | `show interfaces trunk` on CORE-L3 shows 10,50 instead of the planned 10,40,50. `show ip interface brief` shows Vlan40 line protocol down. | VLAN 40 is no longer allowed on the trunk, so its frames are dropped. Only one end of the trunk was wrong. | `switchport trunk allowed vlan add 40` | Figs 20, 21, 22, 23 |
| 3 | Wrong gateway on PC-FIN: 10.10.0.130 instead of 10.10.0.129 | PC-FIN reaches its real gateway but nothing outside its VLAN. | The PC's gateway differs from phpIPAM (Figure 03, "gateway 10.10.0.129"). Pings to other VLANs fail. | Nobody owns 10.10.0.130, so the PC cannot find a gateway. | Set the gateway back to 10.10.0.129 | Figs 24, 25 |

> **Reading ping results in this simulator.** After "Destination host unreachable", Windows still prints "Lost = 0 (0% loss)". This is a simulator quirk. Read the Reply lines, not the loss percentage.

### Fault 1: wrong mask on PC-GUEST (hidden by proxy ARP)

<p align="center">
  <img src="images/17-fault1-pcguest-wrong-mask.png" width="90%" alt="Figure 17 PC-GUEST with the wrong mask" /><br />
  <sub><b>Figure 17.</b> The mask is 255.255.255.0, yet the ping to 10.10.0.10 still answers. In the ARP table, 10.10.0.10 and the gateway 10.10.0.193 share the physical address 30-82-76-92-b6-37.</sub>
</p>

<p align="center">
  <img src="images/18-fault1-phpipam-expected-mask.png" width="90%" alt="Figure 18 phpIPAM expected mask" /><br />
  <sub><b>Figure 18.</b> phpIPAM says this subnet is 10.10.0.192/27, which is mask 255.255.255.224. The audit finds the mismatch that ping missed.</sub>
</p>

<p align="center">
  <img src="images/19-fault1-fixed.png" width="90%" alt="Figure 19 Fault 1 fixed" /><br />
  <sub><b>Figure 19.</b> Fixed. The mask is 255.255.255.224, the ARP table only holds the gateway, and the broadcast address is now 10.10.0.223.</sub>
</p>

### Fault 2: VLAN 40 missing from a trunk

<p align="center">
  <img src="images/20-fault2-core-trunk-vlan40-missing.png" width="90%" alt="Figure 20 VLAN 40 missing from the trunk" /><br />
  <sub><b>Figure 20.</b> After removing VLAN 40, the switch logs that Vlan40 went down. The trunk on Fa0/2 allows only 10,50.</sub>
</p>

<p align="center">
  <img src="images/21-fault2-srv1-unreachable.png" width="90%" alt="Figure 21 SRV-1 cannot reach its gateway" /><br />
  <sub><b>Figure 21.</b> SRV-1 cannot reach its gateway or any other VLAN.</sub>
</p>

<p align="center">
  <img src="images/22-fault2-core-fixed.png" width="90%" alt="Figure 22 CORE-L3 fixed" /><br />
  <sub><b>Figure 22.</b> Fixed. Fa0/2 allows 10,40,50 again and Vlan40 is up/up.</sub>
</p>

<p align="center">
  <img src="images/23-fault2-srv1-fixed.png" width="90%" alt="Figure 23 SRV-1 fixed" /><br />
  <sub><b>Figure 23.</b> SRV-1 reaches its gateway (TTL 255) and PC-OPS (TTL 127).</sub>
</p>

### Fault 3: wrong default gateway on PC-FIN

<p align="center">
  <img src="images/24-fault3-pcfin-wrong-gateway.png" width="90%" alt="Figure 24 PC-FIN with the wrong gateway" /><br />
  <sub><b>Figure 24.</b> The gateway is 10.10.0.130. The real gateway 10.10.0.129 answers, but traffic to other VLANs fails.</sub>
</p>

<p align="center">
  <img src="images/25-fault3-fixed.png" width="90%" alt="Figure 25 Fault 3 fixed" /><br />
  <sub><b>Figure 25.</b> Fixed. The gateway is 10.10.0.129, and PC-OPS (TTL 127) and 198.51.100.1 (TTL 253) answer.</sub>
</p>

---

## 10 · 📘 Runbook
<img src="https://img.shields.io/badge/10-RUNBOOK-134E4A?style=for-the-badge&labelColor=A78BFA" alt="10 Runbook" />

The faults above became a step-by-step guide for the next outage: [docs/runbook-network-outage.md](docs/runbook-network-outage.md). It starts at the affected host, compares the host with phpIPAM, reads who answers "Destination host unreachable", checks VLANs, trunks and SVIs, then routes, and ends with a fix-and-record checklist.

---

## 11 · 🧾 Device configs
<img src="https://img.shields.io/badge/11-DEVICE_CONFIGS-134E4A?style=for-the-badge&labelColor=A78BFA" alt="11 Device configs" />

Final working state of each device, after all three faults were fixed.

| Device | File |
|---|---|
| CORE-L3 | [configs/CORE-L3.txt](configs/CORE-L3.txt) |
| ACC-SW1 | [configs/ACC-SW1.txt](configs/ACC-SW1.txt) |
| ACC-SW2 | [configs/ACC-SW2.txt](configs/ACC-SW2.txt) |
| EDGE-R | [configs/EDGE-R.txt](configs/EDGE-R.txt) |
| ISP-SIM | [configs/ISP-SIM.txt](configs/ISP-SIM.txt) |

The files are built from filtered `show running-config` output. VLAN names are not stored in the running config on this platform, so the `vlan` blocks come from `show vlan brief` and are marked in each file.

---

## 12 · ⚠️ Scope and limits
<img src="https://img.shields.io/badge/12-SCOPE_AND_LIMITS-134E4A?style=for-the-badge&labelColor=A78BFA" alt="12 Scope and limits" />

This README only claims what the figures show.

- This is a simulation in Ping My Network, not production hardware.
- FastEthernet on the switch links is a lab choice. Production uses GigabitEthernet or faster between network devices.
- phpIPAM is used as documentation only. It is not connected to the devices, and no discovery or scanning was used. The audit is done by hand.
- Static routes only. No DHCP, NAT, ACLs or routing protocol.
- No passwords are set on the lab devices.
- The phpIPAM installer was not disabled. In production, set `$disable_installer = true` in `config.php`.
- Racks and room locations are not documented, because there is no physical equipment.
- The three faults were planted on purpose. Fault 1 was hidden from ping by proxy ARP, which is the default behaviour of this simulator's Layer 3 switch.

---

## 13 · 🗃️ Repository structure
<img src="https://img.shields.io/badge/13-REPOSITORY_STRUCTURE-134E4A?style=for-the-badge&labelColor=A78BFA" alt="13 Repository structure" />

```
enterprise-network-documentation-ipam/
├── README.md
├── configs/
│   ├── CORE-L3.txt
│   ├── ACC-SW1.txt
│   ├── ACC-SW2.txt
│   ├── EDGE-R.txt
│   └── ISP-SIM.txt
├── diagrams/
│   ├── physical-topology.svg
│   ├── logical-topology.svg
│   └── data-path-animated.svg
├── docs/
│   └── runbook-network-outage.md
└── images/
    └── 01-topology-pingmynetwork.png ... 25-fault3-fixed.png   (25 figures)
```

**Rebuild order:** install phpIPAM, then create the section, VLANs, subnets, devices and addresses. Paste the configs from `configs/` into the five devices, set the four host addresses from section 01, then run the audit commands from section 08.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C6BC4,100:134E4A&height=180&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=28&fontColor=ffffff&fontAlignY=58&desc=Network%20Engineer%20%7C%20Johannesburg%2C%20South%20Africa%20%7C%20Enterprise%20Network%20Documentation%20with%20phpIPAM%20Lab&descSize=14&descAlignY=78" width="100%" alt="footer banner"/>

</div>
