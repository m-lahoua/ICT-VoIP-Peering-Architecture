# Multi-Department Enterprise VoIP Network Architecture

A complete enterprise branch network and **VoIP telephony** design simulated in **Cisco Packet Tracer**, interconnecting four business departments (**Finance**, **HR**, **Sales**, and **ICT**) alongside a dedicated **Server Farm**. Built using Cisco 2811 routers and Cisco 2960 switches, the topology implements **802.1Q VLAN segmentation**, **Router-on-a-Stick inter-VLAN routing**, **OSPF dynamic routing**, centralized/distributed **DHCP**, **Cisco CallManager Express (CME) telephony**, **dial-peer call routing**, and **SSH v2** device hardening.

## Overview

Designed during a network engineering internship at **Substancium** (embedded within **Holding Al Omrane**), this project models a scalable multi-department branch deployment where every workstation daisy-chains through a Cisco 7960 IP Phone, cleanly isolating voice and data traffic across distinct subnets and VLANs while maintaining seamless cross-department calling and access to shared internal services (`HTTP`, `DNS`, `DHCP`, and `Email`).

## Key Features

* **Converged Voice & Data Segmentation:** Separates workstation/printer traffic (`192.168.100.0/24`) into per-department Data VLANs while isolating all IP Phones (`172.16.100.0/24`) into **Voice VLAN 100**.
* **Router-on-a-Stick Inter-VLAN Routing:** Uses `802.1Q` trunking (`Fa0/1`) and router subinterfaces (`Fa0/0.x` and `Fa0/0.100`) on each department's Cisco 2811 router.
* **Hybrid DHCP Architecture:**
  * **Data Subnets:** Served centrally by a dedicated DHCP server (`192.168.100.130`) in the Server Farm using `ip helper-address` DHCP relay on each departmental gateway.
  * **Voice Subnets:** Served locally by each departmental Cisco 2811 router with **DHCP Option 150** pointing IP phones to their local TFTP/CME source address.
* **OSPF Dynamic Routing:** Single-area **OSPF (`Area 0`, Process `10`)** advertises all departmental data/voice subnets, the server subnet, and `/30` serial point-to-point WAN links.
* **Cisco CME Telephony & Dial-Peering:** Configures `telephony-service` (up to 20 ephones/DNs per department) with department-prefixed extensions and VoIP `dial-peer` rules for inter-branch extension dialing.
* **Device Security & Remote Management:** Enforces encrypted console/enable passwords, MOTD banners, disabled DNS lookups, and **SSH v2** (1024-bit RSA keys) across all routers.

## Topology & Hardware Stack

* **Routers (4× Cisco 2811):** `r_finance`, `r_hr`, `r_sales`, `r_ict` connected in a ring via `/30` Serial links
* **Switches (5× Cisco 2960-24TT):** `s_finance`, `s_hr`, `s_sales`, `s_ict`, `s_serveurs`
* **End Devices:** 20 PCs + 20 Cisco 7960 IP Phones + 1 Network Printer per department (daisy-chained `Switch → IP Phone → PC`)
* **Server Farm (4× Servers):** DHCP (`192.168.100.130`), DNS (`192.168.100.131`), HTTP (`192.168.100.132`), and Email (`192.168.100.133`) attached to `r_ict` (`Fa0/1.50`)

## IP Addressing & VLAN Plan

### Data Subnets (`192.168.100.0/24`)

| Department | Router / Switch | Data VLAN | Network Address | Subnet Mask | Gateway | Usable Host Range |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **Finance** | `r_finance` / `s_finance` | `VLAN 10` | `192.168.100.0` | `/27` (`255.255.255.224`) | `192.168.100.1` | `.2` – `.30` |
| **HR** | `r_hr` / `s_hr` | `VLAN 20` | `192.168.100.32` | `/27` (`255.255.255.224`) | `192.168.100.33` | `.34` – `.62` |
| **Sales** | `r_sales` / `s_sales` | `VLAN 30` | `192.168.100.64` | `/27` (`255.255.255.224`) | `192.168.100.65` | `.66` – `.94` |
| **ICT** | `r_ict` / `s_ict` | `VLAN 40` | `192.168.100.96` | `/27` (`255.255.255.224`) | `192.168.100.97` | `.98` – `.126` |
| **Servers** | `r_ict` / `s_serveurs` | `VLAN 50` | `192.168.100.128` | `/29` (`255.255.255.248`) | `192.168.100.129` | `.130` – `.134` |

### Voice Subnets (`172.16.100.0/24`) & Dial Plan

| Department | Router | Voice VLAN | Network Address | Subnet Mask | Gateway / Option 150 | Extension Pattern |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| **Finance** | `r_finance` | `VLAN 100` | `172.16.100.0` | `/27` (`255.255.255.224`) | `172.16.100.1` | `1xx` (`101`–`120`) |
| **HR** | `r_hr` | `VLAN 100` | `172.16.100.32` | `/27` (`255.255.255.224`) | `172.16.100.33` | `2xx` (`201`–`220`) |
| **Sales** | `r_sales` | `VLAN 100` | `172.16.100.64` | `/27` (`255.255.255.224`) | `172.16.100.65` | `3xx` (`301`–`320`) |
| **ICT** | `r_ict` | `VLAN 100` | `172.16.100.96` | `/27` (`255.255.255.224`) | `172.16.100.97` | `4xx` (`401`–`420`) |

### Point-to-Point Serial WAN Links (`10.10.10.0/24`)

| Link | Subnet | Router A Interface | Router B Interface |
| :--- | :--- | :--- | :--- |
| **Finance ↔ Sales** | `10.10.10.0/30` | `r_finance` (`Se0/3/0` — `.1`) | `r_sales` (`Se0/3/0` — `.2`) |
| **Finance ↔ ICT** | `10.10.10.4/30` | `r_finance` (`Se0/3/1` — `.5`) | `r_ict` (`Se0/3/1` — `.6`) |
| **Sales ↔ HR** | `10.10.10.8/30` | `r_sales` (`Se0/3/1` — `.9`) | `r_hr` (`Se0/3/0` — `.10`) |
| **ICT ↔ HR** | `10.10.10.12/30` | `r_ict` (`Se0/3/0` — `.13`) | `r_hr` (`Se0/3/1` — `.14`) |

## Getting Started

1. Open the `.pkt` topology file in **Cisco Packet Tracer** (v8.0+ recommended).
2. Wait for OSPF neighbor adjacencies (`FULL`) and IP phone CME registrations (`IPPHONE-6-REGISTER`) to converge.
3. Verify end-to-end connectivity:
   * **Data & Services:** Ping across departments or browse to the internal HTTP/DNS server (`192.168.100.132` / `192.168.100.131`) from any PC.
   * **VoIP Calling:** Pick up any Cisco 7960 IP Phone and dial another department's extension (e.g., dial `201` for HR or `401` for ICT from Finance).
   * **Remote Admin:** Connect via SSH to any router interface (`ssh -l cisco 192.168.100.1`).

## Repository Contents

* `*.pkt` — Cisco Packet Tracer network simulation file containing all pre-configured routers, switches, IP phones, and servers.
* `rapport.docx` — Full internship report covering project requirements, step-by-step Cisco IOS CLI configurations, and validation results.
* `tableau_d'adressage.docx` — Complete VLSM subnetting tables for Data, Voice, and Serial links, plus a Traditional Fax vs. Fax over IP (FoIP) comparison.

## Author

* **Mohammed Lahoua** — EST Salé (Computer Systems & Networks) | Internship at **Substancium**[cite: 5, 6]
