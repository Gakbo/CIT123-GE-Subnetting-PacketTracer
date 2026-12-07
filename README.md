# GE Company Network: Subnetting and Router DHCP (Cisco Packet Tracer)

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-8.2.1-1BA0D7?logo=cisco&logoColor=white)
![Network](https://img.shields.io/badge/Network-192.168.1.0%2F24-2E7D32)
![Subnets](https://img.shields.io/badge/Subnets-2%20%C3%97%20%2F25-6A1B9A)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The network of **GE**, a children's games and entertainment company with **50 employees on two floors**. The company network `192.168.1.0/24` is **divided into two subnets**, one per floor, each connected to its own router port. The **router is the DHCP server**: it gives every PC and printer an address in its floor's subnet and keeps the first address of each subnet for the gateway.

> 🎓 Assignment #3 for **CIT-123: Introduction to Networking**

---

## 📸 Topology

<img src="docs/images/01-final-topology.png" alt="Final topology" width="900">

| Floor | Subnet | Devices | Switches | Router port |
|---|---|---|---|---|
| Floor 1 | 192.168.1.0/25 | PC1 – PC20, Printer0, Printer1 | Switch0 | FastEthernet0/0 |
| Floor 2 | 192.168.1.128/25 | PC21 – PC50, Printer2, Printer3 | Switch1 + Switch7 | FastEthernet1/0 |

**59 devices**: 1 router (Router-PT), 3 switches (2960-24TT), 50 PCs and 4 printers.

---

## 📋 Assignment Requirements

- About 50 employees, each with one PC, on two floors (about 20 PCs on floor 1 and about 30 on floor 2), with **two network printers per floor**
- **Task 1:** divide `192.168.1.0/24` into two subnets, one per floor, and fill in the subnet tables
- **Task 2:** build the network in Packet Tracer (the ISP connection isn't needed), with each floor on its own router port, and configure **DHCP on the router**. The first address of each subnet must be excluded from DHCP and used as that subnet's default gateway. Save the configuration with `copy run start`.

---

## 🧮 Task 1: Subnetting

Borrowing 1 bit from the host part of the /24 gives two /25 subnets with **126 usable hosts** each, enough for 22 devices on floor 1 and 32 on floor 2.

| Subnet | Devices needing IPs | Network | Mask | Usable hosts |
|---|---|---|---|---|
| Subnet 1 (Floor 1) | 20 | 192.168.1.0/25 | 255.255.255.128 | 126 |
| Subnet 2 (Floor 2) | 30 | 192.168.1.128/25 | 255.255.255.128 | 126 |

| Subnet | First host | Last host | Broadcast |
|---|---|---|---|
| Subnet 1 (Floor 1) | 192.168.1.1 | 192.168.1.126 | 192.168.1.127 |
| Subnet 2 (Floor 2) | 192.168.1.129 | 192.168.1.254 | 192.168.1.255 |

---

## ⚙️ Task 2: Router Configuration

```
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.128
 no shutdown
!
interface FastEthernet1/0
 ip address 192.168.1.129 255.255.255.128
 no shutdown
!
ip dhcp excluded-address 192.168.1.1
ip dhcp excluded-address 192.168.1.129
!
ip dhcp pool SUBNET1
 network 192.168.1.0 255.255.255.128
 default-router 192.168.1.1
!
ip dhcp pool SUBNET2
 network 192.168.1.128 255.255.255.128
 default-router 192.168.1.129
!
end
copy running-config startup-config
```

All 54 PCs and printers use DHCP. In the saved file, the 22 floor-1 devices have gateway 192.168.1.1 and the 32 floor-2 devices have gateway 192.168.1.129.

<details>
<summary>Router screenshots</summary>

| Fa0/0 | Fa1/0 | CLI |
|:---:|:---:|:---:|
| <img src="docs/images/03-router-fa0-0.png" width="300"> | <img src="docs/images/04-router-fa1-0.png" width="300"> | <img src="docs/images/05-router-cli.png" width="220"> |

</details>

---

## ✅ Testing

| Test | Result |
|---|---|
| PC50 (floor 2) gets 192.168.1.159 / 255.255.255.128, gateway .129, from DHCP; PC4 (floor 1) pings 192.168.1.18 on its floor and PC50 on floor 2 (TTL 127, through the router) | <img src="docs/images/07-ping.png" width="520"> |

---

## 🔁 How the Design Changed

The first version had an extra cable between **Switch0 and Switch1**. It joined both floors into one broadcast domain, so DHCP requests reached both router ports and some floor-1 devices got floor 2's gateway (PC1 got 192.168.1.2 with gateway 192.168.1.129). The cable was removed in the final version, and every device now gets an address and gateway from its own floor's pool.

| First design (extra Switch0–Switch1 cable) | PC1 with the wrong gateway |
|:---:|:---:|
| <img src="docs/images/02-first-design.png" width="440"> | <img src="docs/images/06-pc1-dhcp-first-design.png" width="440"> |

---

## ⚠️ Known Issues

The files are published as they were submitted.

| # | Where | Issue |
|---|---|---|
| 1 | Report | The written commands say `interface FastEthernet0/1`, which this router doesn't have (the CLI screenshot shows "%Invalid interface type and number"). The command that was used, and that is in `GE.pkt`, is `interface FastEthernet1/0`. |
| 2 | Report | The VLAN section ("Accounting" and "salse" VLANs, and the trunk output) comes from a separate VLAN lab and isn't part of this assignment; those VLANs aren't in `GE.pkt`. |
| 3 | `GE.pkt` | Switch0's port to the router (Fa0/1) is left in trunk mode from that VLAN test. The router port isn't a trunk, but untagged VLAN 1 traffic still passes, so the network works. |
| 4 | Report | Table 2's title says "three subnets" (there are two), and the ping screenshot also shows a failed ping to an old 169.254.x address from the first design. |

---

## 🚀 Open the Project

1. Install **Cisco Packet Tracer 8.2.1 or newer** (free with a [Cisco Networking Academy](https://www.netacad.com/) account).
2. Clone the repository:
   ```bash
   git clone https://github.com/Gakbo/CIT123-GE-Subnetting-PacketTracer.git
   ```
3. Open `GE.pkt`.
4. Try it: open a PC → **Desktop** → **IP Configuration** to see its DHCP address, or **Command Prompt** → `ping` a PC on the other floor. On Router0 → **CLI**, run `show ip dhcp binding`.

---

## 📂 Project Structure

```
.
├── GE.pkt                                 # Final Packet Tracer network (59 devices)
└── docs/
    ├── CIT-123 Assignment 3 Report.docx   # Report with tables and screenshots (name and ID removed)
    └── images/                            # Topologies, router and test screenshots
```

The student's name and ID were removed from the report and from its document properties. Nothing else was changed.

---

## 📚 Course Information

| | |
|---|---|
| **Course** | CIT-123: Introduction to Networking |
| **Assignment** | #3: Subnetting and router DHCP |
| **Tool** | Cisco Packet Tracer 8.2.1 |
| **Author** | [Gakbo](https://github.com/Gakbo) |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
