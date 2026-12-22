# Phase 2: Network Security and Access Control

Part of the **Campus Network Design** project. This phase controls how users communicate with the Data Centre servers.

[← Back to Phase 1 – Network Structure and Design](project-overview.md)

---

## Table of Contents

- [Introduction](#introduction)
- [Quick Glossary](#quick-glossary)
- [Security Objectives](#security-objectives)
- [Building 1 Access Control](#building-1-access-control)
- [Building 2 Access Control](#building-2-access-control)
- [Data Centre Server Allocation](#data-centre-server-allocation)
- [Connectivity Testing](#connectivity-testing)
- [Conclusion](#conclusion)

---

## Introduction

Phase 2 focuses on implementing network security and controlling communication between users and the Data Centre servers.

The network has two buildings connected through routers. Each floor has its own router and separate user networks. Access Control Lists (ACLs) decide which server networks each team can reach.

---

## Quick Glossary

| Term | Meaning |
|------|---------|
| **ACL** | Access Control List. A set of rules on a router that allows or blocks traffic. |
| **Extended ACL** | An ACL that can filter by source, destination, and type of traffic. |
| **ICMP** | The type of traffic used by the `ping` command to check if a device is reachable. |
| **Team Leader** | A user who is allowed to access more than one server network. |
| **PDU** | A test packet sent in Cisco Packet Tracer to check that two devices can communicate. |

---

## Security Objectives

- Restrict access to authorized server networks.
- Separate user networks by floor and department.
- Allow team members to access only their assigned server network.
- Give team leaders access to multiple authorized server networks.
- Use ACLs to control network traffic.

---

## Building 1 Access Control

Building 1 has four floors with separate user networks.

| Floor | User Network | Authorized Server Network |
|-------|--------------|---------------------------|
| 3rd Floor | 10.0.0.0/8 | 192.168.10.0/24 |
| 2nd Floor | 12.0.0.0/8 | 192.168.20.0/24 |
| 1st Floor | 14.0.0.0/8 | 192.168.30.0/24 |
| Ground Floor | 16.0.0.0/8 and 17.0.0.0/8 | 192.168.40.0/24 |

![Building 1 Floor 1 Server Access](screenshots/phase2-b1-floor1-server-access.png)

![Building 1 Floor 2 Server Access](screenshots/phase2-b1-floor2-server-access.png)

![Building 1 Floor 3 Server Access](screenshots/phase2-b1-floor3-server-access.png)

### Team Leader Access

Team leaders can access these server networks:

- 192.168.10.0/24
- 192.168.20.0/24
- 192.168.30.0/24
- 192.168.50.0/24
- 192.168.60.0/24

| Floor | Team Leader IP |
|-------|----------------|
| 3rd Floor | 11.0.0.2 |
| 2nd Floor | 13.0.0.2 |
| 1st Floor | 15.0.0.2 |

### ACL Configuration

Extended IP ACL **120** contains ICMP permit entries that allow specified user networks to send ICMP traffic to their authorized server networks and it is configured on the Building 1 ground-floor router (**R4**).

![Building 1 ACL 120](screenshots/phase2-building1-acl120.png)

---

## Building 2 Access Control

Building 2 also has four floors with separate user networks.

| Floor | User Network | Authorized Server Network |
|-------|--------------|---------------------------|
| 3rd Floor | 19.0.0.0/8 | 192.168.50.0/24 |
| 2nd Floor | 21.0.0.0/8 | 192.168.60.0/24 |
| 1st Floor | 22.0.0.0/8 and 23.0.0.0/8 | 192.168.70.0/24 |
| Ground Floor | 24.0.0.0/8 and 25.0.0.0/8 | 192.168.80.0/24 |

![Building 2 Floor 3 Server Access](screenshots/phase2-b2-floor3-server-access.png)

### Team Leader Access

Team leaders can access these server networks:

- 192.168.10.0/24
- 192.168.20.0/24
- 192.168.30.0/24
- 192.168.50.0/24
- 192.168.60.0/24

| Floor | Team Leader IP |
|-------|----------------|
| 3rd Floor | 18.0.0.2 |
| 2nd Floor | 20.0.0.2 |

### ACL Configuration

Extended IP ACL **121** contains ICMP permit entries that allow specified user networks to send ICMP traffic to their authorized server networks and it is configured on the Building 2 ground-floor router (**R8**). 

![Building 2 ACL 121](screenshots/phase2-building2-acl121.png)

---

## Data Centre Server Allocation

The Data Centre has eight web servers split between two database routers.

| Router | Server | IP Address |
|--------|--------|------------|
| DBR1 | S1 | 192.168.10.2 |
| DBR1 | S2 | 192.168.20.2 |
| DBR1 | S3 | 192.168.30.2 |
| DBR1 | S4 | 192.168.40.2 |
| DBR2 | S5 | 192.168.50.2 |
| DBR2 | S6 | 192.168.60.2 |
| DBR2 | S7 | 192.168.70.2 |
| DBR2 | S8 | 192.168.80.2 |

---

## Connectivity Testing

Simple PDU tests were run in **Cisco Packet Tracer** to check that user PCs can reach their assigned servers. These tests were successful:

| Test | Result |
|------|--------|
| Building 1, 3rd floor team member to Server 1 | Success |
| Building 1, 2nd floor team member to Server 2 | Success |
| Building 1, 1st floor team member to Server 3 | Success |
| Building 1, (g)nd floor team member to Server 4 | Success |
| Building 2, 3rd floor team member to Server 5 | Success |
| Building 2, 2rd floor team member to Server 6 | Success |
| Building 2, 1rd floor team member to Server 7 | Success |
| Building 2, (g)nd floor team member to Server 8 | Success |

These results show that the tested user networks can reach their authorized server destinations.



### Screenshots

![PDU Connectivity Test](screenshots/phase1-pdu.png)


```

---

## Conclusion

Phase 2 implemented network access control using Extended ACL 120 and Extended ACL 121 on the ground-floor routers of Building 1 and Building 2.

The network separates users by floor and department and restricts their access to designated server networks. Successful connectivity tests confirmed that the tested authorized communication paths work.

Phase 2 establishes the network security and access-control foundation for the campus network project.
