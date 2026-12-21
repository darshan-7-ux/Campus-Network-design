<div align="center">

# 🌐 Phase 3
## Network Services, Internet Access & Secure Remote Management

![Phase](https://img.shields.io/badge/Phase-3_of_the_Campus_Network-blue)
![Tool](https://img.shields.io/badge/Tool-Cisco_Packet_Tracer-1BA0D7)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**DNS • HTTP • Wi-Fi • DHCP • NAT • SSH • ACLs**

</div>

---

**Project Documentation:**

- [Phase 1 – Campus Network Foundation](project-overview.md)
- [Phase 2 – Network Security and Access Control](Phase2.md)

## 📑 Table of Contents

- [🎯 Introduction](#-introduction)
- [✅ Objectives](#-objectives)
- [🗺️ How It Fits Together](#️-how-it-fits-together)
- [🔎 DNS Server](#-dns-server)
- [🌍 HTTP Web Services](#-http-web-services)
- [📶 Conference Hall Wireless](#-conference-hall-wireless)
- [🔁 NAT (Internet Access)](#-nat-internet-access)
- [🔐 SSH Remote Management](#-ssh-remote-management)
- [🛡️ Named Extended ACLs](#️-named-extended-acls)
- [🧪 Testing & Verification](#-testing--verification)
- [🏁 Conclusion](#-conclusion)

---

## 🎯 Introduction

Phase 3 adds **network services, wireless connectivity, Internet access and secure remote device management** to the existing campus network.

> [!NOTE]
> This phase builds on the network infrastructure from Phase 1 and the access-control rules from Phase 2.

---

---

## ✅ Objectives

- [x] Configure DNS services for internal web servers
- [x] Enable HTTP services and hostname-based website access
- [x] Implement wireless connectivity in the Conference Hall
- [x] Configure separate DHCP pools for Admin and Team Leaders
- [x] Implement NAT overload for Internet access
- [x] Configure SSH for secure remote router management
- [x] Verify the updated named Extended ACL configurations
- [x] Test connectivity to an external server

---

## 🗺️ How It Fits Together

```mermaid
flowchart LR
    PC["💻 Campus PC"] -->|1. asks for a name| DNS["🔎 DNS Server9<br/>192.168.90.2"]
    DNS -->|2. returns IP| PC
    PC -->|3. opens website| WEB["🖥️ Web Servers<br/>www1 – www8"]
    PC -->|Internet traffic| R10["🔁 Router10<br/>NAT overload"]
    R10 -->|100.0.0.2 → 100.0.0.1| ISP["🌐 ISP"]
    ISP --> EXT["☁️ External Server"]
```

---

## 🔎 DNS Server

A dedicated DNS server (**Server9**) was configured in the Data Centre.

| Parameter | Configuration |
|-----------|---------------|
| IP Address | `192.168.90.2` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.90.1` |
| DNS Service | Enabled ✅ |

**DNS records**

| Domain Name | IP Address |
|-------------|------------|
| `www1.campusnet.local` | 192.168.10.2 |
| `www2.campusnet.local` | 192.168.20.2 |
| `www3.campusnet.local` | 192.168.30.2 |
| `www4.campusnet.local` | 192.168.40.2 |
| `www5.campusnet.local` | 192.168.50.2 |
| `www6.campusnet.local` | 192.168.60.2 |
| `www7.campusnet.local` | 192.168.70.2 |
| `www8.campusnet.local` | 192.168.80.2 |

DNS resolution was tested successfully using a domain name from a campus PC.

![DNS records](screenshots/phase3-dns-server-records.png)

---

## 🌍 HTTP Web Services

HTTP services were configured on the web servers in the Data Centre. A campus PC opened a website using its DNS hostname:

```text
http://www1.campusnet.local
```

The browser resolved the hostname and loaded the matching web page. ✅

![HHTP Web Access Test](screenshots/phase3-http-web-access-test.png)

---

## 📶 Conference Hall Wireless

Wireless connectivity in the Conference Hall uses **two separate Access Points**, so each user group gets its own Wi-Fi network:

| Access Point | Serves |
|--------------|--------|
| Team Leader AP | Team Leaders |
| Admin AP | Admin staff |

### DHCP Configuration

The Conference Hall router has two DHCP pools.

| Parameter | 👔 Team Leaders | 🗂️ Admin |
|-----------|----------------|----------|
| DHCP Pool | `LEADERS` | `admin` |
| Network | `50.0.0.0/8` | `60.0.0.0/8` |
| Default Gateway | `50.0.0.1` | `60.0.0.1` |
| DNS Server | `192.168.90.2` | `192.168.90.2` |

Wireless clients automatically received their IP address and network settings through DHCP. ✅

![Team Leader Dhcp configuration](screenshots/phase3-team-leader-dhcp.png)

![Admin Dhcp configuration](screenshots/phase3-admin-dhcp.pngphase3-team-leader-dhcp.png)

![conference hall dhcp pools](screenshots/phase3-conference-hall-dhcp-pools.pngphase3-team-leader-dhcp.png)


---

## 🔁 NAT (Internet Access)

**NAT overload (PAT)** is configured on **Router10**. It lets the internal campus networks share the external interface address when reaching outside networks.

### Interface Configuration

| Interface | IP Address | NAT Role |
|-----------|------------|----------|
| GigabitEthernet0/0 | `172.20.0.1` | Inside |
| GigabitEthernet0/1 | `172.21.0.1` | Inside |
| Serial0/3/0 | `100.0.0.2` | Outside |

### NAT Overload

- Multiple NAT pools were configured, including **GP10 through GP25** and **GP50**, each with ACL-based NAT overload rules.
- The `overload` keyword lets many internal devices share translated addresses using port translation.

A default route sends outside traffic to the ISP next hop:

```text
ip route 0.0.0.0 0.0.0.0 100.0.0.1
```

Internet connectivity was tested from the campus network using an external server. ✅

![NAT Translation Table](screenshots/phase3-nar-overload-rules.png)

![External Server Connectivity Test](screenshots/phase3-internet-connectivity.pngphase3-team-leader-dhcp.png)

---

## 🔐 SSH Remote Management

**SSH (Secure Shell)** was configured on the campus routers for encrypted remote command-line management.

| Setting | Value |
|---------|-------|
| Domain name | `campus.local` |
| Local admin account | `admin` |
| RSA key size | 1024-bit |
| SSH version | 2 |
| VTY authentication | Local |
| Remote access | SSH only (`transport input ssh`) |

The configuration was saved on the routers.

SSH was tested successfully from a campus PC, including access to routers on other floors and the Data Centre routers. ✅

### SSH Router Configuration

![SSH Router Configuration](screenshots/phase3-ssh-router-config.png)

### SSH Remote Login

![SSH Remote Login](screenshots/phase3-ssh-remote-login.pngphase3-ssh-remote-login.png)

---

## 🛡️ Named Extended ACLs

The earlier numbered ACLs were replaced with **named Extended ACLs**, which are easier to read and manage.

| Building | ACL Name | Router |
|----------|----------|--------|
| Building 1 | `web` | B1F1-R4 |
| Building 2 | `web2` | B2F1-R8 |

The ACLs permit **HTTP, DNS and ICMP** traffic according to the network's access-control requirements, controlling communication between user networks and the authorised server networks.

### Building 1 – Named Extended ACL

![Building 1 Named ACL](screenshots/phase3-building-named-acl.png)
[Building 1 Named ACL](screenshots/phase3-building-named-acl2.png)

### Building 2 – Named Extended ACL

![Building 2 Named ACL](screenshots/phase3-building2-named-acl.png)

---

## 🧪 Testing & Verification

| # | Test | Result |
|---|------|--------|
| 1 | DNS service and hostname resolution | ✅ Verified |
| 2 | HTTP website opened using its DNS hostname | ✅ Success |
| 3 | Conference Hall wireless connectivity | ✅ Verified |
| 4 | Team Leader and Admin clients received DHCP addresses | ✅ Success |
| 5 | DNS settings received by wireless clients | ✅ Success |
| 6 | SSH remote login | ✅ Success |
| 7 | Remote router interface information viewed over SSH | ✅ Success |
| 8 | NAT configuration | ✅ Verified |
| 9 | Named Extended ACL configurations | ✅ Verified |
| 10 | Internet connectivity to an external server | ✅ Success |

---

## 🏁 Conclusion

Phase 3 added **DNS, HTTP, wireless networking, DHCP, NAT and secure remote router management** to the campus network. The named Extended ACLs kept enforcing the network's access restrictions.

With these services and tests complete, the campus network now works like a more complete enterprise-style environment, with internal services, wireless access, Internet connectivity and secure device administration.

<div align="center">

**Phase 3 ✅ Complete**

</div>
