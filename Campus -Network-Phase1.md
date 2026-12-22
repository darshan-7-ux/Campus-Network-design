# Campus Network Design

A network design that connects two campus buildings, an on-premises data centre, and the internet through a central router.

> **Current status:** Phase 1 (Network Structure and Design) is complete.

---

## Table of Contents

- [About](#about)
- [Phase 1: Network Structure and Design](#phase-1-network-structure-and-design)
  - [Network Topology](#network-topology)
  - [IP Addressing and VLANs](#ip-addressing-and-vlans)
  - [Routing Design](#routing-design)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)

---

## About

This project designs a campus network where two buildings, a data centre, and an internet connection all work together. Phase 1 lays the foundation: how the devices are connected, how addresses are planned, and how traffic finds its way around.


---

## Phase 1: Network Structure and Design
![Campus Network Structure and Design](screenshots/phase1-structure%20and%20design.png)

### Network Topology

"Topology" means how the devices are laid out and connected. The campus network has:

| Component | Role |
|-----------|------|
| **Building 1** | Contains users and network devices. |
| **Building 2** | Contains users and network devices. |
| **Central Router** | Connects both buildings together. |
| **ISP Router** | Connects the campus network to external networks (the internet). |
| **Data Centre** | Hosts servers and network services. |
| **Switches** | Connect computers and other devices within the network. |

### IP Addressing and VLANs

- Different IP address ranges are used for different network segments.
- VLANs separate users and departments.
- Each VLAN has its own network and gateway.
- Separate IP networks are used for router-to-router connections.
- The Data Centre uses separate networks for its servers.
- 
- ![Sub-Interface IP Address Configuration](screenshots/phase1-ip%20address.png)
- 
- ![VLAN Configuration](screenshots/phase1-vlan.png)


### Routing Design

- **OSPF** is configured for dynamic routing inside the campus network. This lets routers learn routes to other networks automatically, so nothing has to be entered by hand for each path.
- The **central router** connects the campus buildings and provides a path toward the ISP.
- A **default route** is configured to forward external traffic (anything not on the campus network) toward the ISP router.
- ![OSPF Routing Configuration](screenshots/phase1-ospf.png)



## Tech Stack

- OSPF (dynamic routing)
- VLANs and IP addressing
- Routers and switches
- ![PDU Connectivity Test](screenshots/phase1-pdu.png)


---

## Project Structure

campus-network/
│
├── README.md
│
└── screenshots/
    ├── phase1-topology.png
    ├── phase1-vlans.png
    └── phase1-ospf.png

---



## Author

**Darshan**

