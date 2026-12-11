# NexaBank | Enterprise Network Engineering

**A multi-site banking infrastructure simulation by Asfi Ahmed**

![Status](https://img.shields.io/badge/Development-Active-0e7490?style=flat-square) ![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-155e75?style=flat-square) ![Evidence](https://img.shields.io/badge/Evidence-Reconciliation%20in%20progress-d97706?style=flat-square)

![NexaBank network topology](Phase-1-Design/NexaBank_Topology_v1.png)

## Executive overview

NexaBank is a fictional commercial banking environment designed to explore enterprise network architecture, routing, switching, security, WAN connectivity and operational resilience. The project uses Cisco Packet Tracer; it is not a deployed banking network or a claim of regulatory certification.

**Start here:** [Design and topology](Phase-1-Design) · [Head office implementation](Phase-2-Head-Office) · [Security implementation](Phase-3-Security) · [Evidence register](EVIDENCE.md)

## Progress at a glance

| Metric | Status |
|---|---|
| Planned laboratories | 33 |
| Historically reported complete | 17 |
| Laboratories with identifiable artifacts | 01–15 |
| Evidence gaps | Labs 16–17 |
| Independent competency validation | Pending |
| Next planned phase | Branch connectivity, subject to reconciliation |

## Organisation

| Site | Location | Staff |
|------|----------|-------|
| Head Office | Motijheel, Dhaka | ~300 |
| Branch 1 | Gulshan, Dhaka | ~100 |
| Branch 2 | Uttara, Dhaka | ~100 |

- **Total:** 500 employees across 3 locations
- **Regulated by:** Bangladesh Bank
- **Services:** Retail banking, corporate banking, online banking, ATM network

---

## Network Architecture

### IP Addressing Scheme
| Site | Range | Purpose |
|------|-------|---------|
| Head Office | 10.1.x.x | All HO departments |
| Branch 1 | 10.2.x.x | All BR1 departments |
| Branch 2 | 10.3.x.x | All BR2 departments |
| WAN Zone | 10.9.x.x | Point-to-point WAN links |

### VLAN Design
| VLAN | Name | Subnet |
|------|------|--------|
| 10 | Management | 10.x.10.0/27 |
| 20 | IT | 10.x.20.0/26 |
| 30 | Finance | 10.x.30.0/25 |
| 40 | HR | 10.x.40.0/27 |
| 50 | Tellers | 10.x.50.0/26 |
| 60 | DMZ | 10.x.60.0/28 |
| 70 | Operations | 10.x.70.0/27 |

### Device Selection
| Role | Real World | Packet Tracer |
|------|-----------|---------------|
| Core Router | Cisco ISR 4331 | Cisco ISR 4331 |
| Firewall | Cisco ASA 5506-X | Cisco ASA 5505 / IOS ZBF on R1 |
| Core Switch (L3) | Cisco Cat 3650 | Cisco Cat 3650 |
| Access Switch (L2) | Cisco Cat 2960-X | Cisco Cat 2960 |
| Servers | Dell PowerEdge R340 | Generic Server |

---

## Project Phases

| Phase | Description | Labs | Status |
|-------|-------------|------|--------|
| Phase 1 | Network Design & Documentation | 01-03 | Historically reported complete |
| Phase 2 | Head Office Core Network | 04-10 | Historically reported complete |
| Phase 3 | Security Implementation | 11-17 | Historically reported complete |
| Phase 4 | Branch Connectivity | 18-22 | Planned / awaiting reconciliation |
| Phase 5 | Advanced Services | 23-27 | ⏳ Pending |
| Phase 6 | Compliance & Documentation | 28-30 | ⏳ Pending |
| Phase 7 | Final Integration | 31-33 | ⏳ Pending |

---

## Historical laboratory register

### Phase 1 — Foundation & Design
| Lab | Title | Key Deliverable |
|-----|-------|----------------|
| 01 | Network Design & Documentation | Full topology diagram (draw.io) |
| 02 | IP Addressing & Subnetting | Complete IP plan (Google Sheets) |
| 03 | Device Selection & Rack Design | HO rack diagram with justification |

### Phase 2 — Head Office Core Network
| Lab | Title | Key Deliverable |
|-----|-------|----------------|
| 04 | Core Switch Configuration | CS1 — VLANs, SVIs, inter-VLAN routing |
| 05 | Access Layer Switches | AS1-3 — port mapping, port security |
| 06 | Spanning Tree Protocol (RSTP) | CS1 root bridge, dual uplink redundancy |
| 07 | EtherChannel (LACP) | Po1/Po2/Po3 — link aggregation |
| 08 | Router Configuration & WAN | R1 — LAN/WAN interfaces, routing |
| 09 | NAT & Internet Access | PAT — 500 devices, single public IP |
| 10 | OSPF Multi-Area | Dynamic routing, self-healing network |

### Phase 3 — Security Implementation
| Lab | Title | Key Deliverable |
|-----|-------|----------------|
| 11 | Advanced ACLs | Port/protocol-based filtering, department isolation |
| 12 | DMZ Architecture | WEB-SVR, ATM-GW, MAIL-SVR isolated from internal LAN |
| 13 | DHCP Server & Snooping | Centralised IP assignment, rogue DHCP prevention |
| 14 | Dynamic ARP Inspection | ARP spoofing / MITM attack prevention |
| 15 | 802.1X & TACACS+ | Identity-based port auth, device management auth |
| 16 | SSH Hardening | SSHv2, banners, timeouts on all HO devices |
| 17 | Zone-Based Firewall | Stateful inspection — INSIDE/OUTSIDE/DMZ zones |

---

## Engineering Approach to Platform Limitations

Several Phase 3 labs (13, 14, 15, 17) encountered genuine Cisco Packet Tracer platform constraints — not configuration errors. Rather than skip these topics, each lab documents:

1. **Full production configuration** for real Cisco hardware (verified against Cisco documentation)
2. **What was successfully demonstrated** in the PT simulation environment
3. **A working alternative implementation** covering an adjacent, equally relevant technology

Production behavior and simulator alternatives require separate verification; a simulator workaround does not establish equivalent security outcomes.

---

## Technologies Used

- **Simulation:** Cisco Packet Tracer 8.2.1
- **Diagramming:** draw.io
- **IP Planning:** Google Sheets
- **Version Control:** GitHub
- **All tools free** — no paid software used

---

## Preliminary compliance mapping

The historical references below require edition-specific validation. They are design considerations, not an audit opinion or certification.

| Standard | Application |
|----------|------------|
| ISO 27001 | A.9 Access Control, A.11 Physical Security, A.13 Network Controls, A.17 Redundancy |
| NIST CSF | PR.AC, PR.PT, PR.DS, DE.CM, RS.RP |
| Bangladesh Bank ICT Guidelines | Network segmentation, access control, availability, audit logging |

---

## Repository Structure

| Directory | Contents |
|---|---|
| [Phase 1](Phase-1-Design) | Topology, rack design, IP plan and lab notes |
| [Phase 2](Phase-2-Head-Office) | Packet Tracer files and notes for Labs 04–10 |
| [Phase 3](Phase-3-Security) | Packet Tracer files and notes for Labs 11–15; Labs 16–17 artifacts not located |
| [Phase 4](Phase-4-Branch-Connectivity) | Placeholder |
| [Phase 5](Phase-5-Advanced-Services) | Placeholder |
| [Phase 6](Phase-6-Compliance) | Placeholder |
| [Phase 7](Phase-7-Final-Integration) | Placeholder |

---

## Author

**Asfi Ahmed**
IT Graduate, IIUM (International Islamic University Malaysia)
Dhaka, Bangladesh

> *"Built to hire — not just to learn."*
