# Cisco-Packet-Tracer-Networking-Labs
- Packet Tracer labs covering network configuration, static routing, dynamic routing protocols (RIP, OSPF, and EIGRP), routing tables, and network troubleshooting for CompTIA Network+ N10-009.

- **Table of contents**
  - **Network Diagram**
  - **Static Routing**
  - **RIP Routing**
  - **OSPF Routing**
  - **EIGRP Routing**

## Network Diagram

<img width="608" height="239" alt="image" src="https://github.com/user-attachments/assets/55a196bc-59df-422e-93c7-7b074810d22d" />

## IP Address Configuration

| Device | Interface | IP Address |
|---|---|---|
| PC1 | FastEthernet0 | `192.168.10.10` |
| NY Router | G0/1 | `192.168.10.1` |
| NY Router | G0/0 | `192.168.20.1` |
| LA Router | G0/0 | `192.168.20.2` |
| LA Router | G0/1 | `192.168.30.1` |
| PC2 | FastEthernet0 | `192.168.30.10` |

**Subnet Mask:** `255.255.255.0` (`/24`)

### Network 1: New York Local Network

This is the network where PC1 is located.

- **Network Address:** `192.168.10.0/24`

**PC1**
- Interface: FastEthernet0
- IP Address: `192.168.10.10`
- Default Gateway: `192.168.10.1`

**NY Router**
- Interface: GigabitEthernet0/1 (G0/1)
- IP Address: `192.168.10.1`

The NY router's G0/1 interface connects to the New York switch. This interface acts as PC1's default gateway, allowing it to communicate with networks outside its local subnet.

### Network 2: Router-to-Router Connection

This network allows the NY and LA routers to communicate with each other.

- **Network Address:** `192.168.20.0/24`

**NY Router**
- Interface: GigabitEthernet0/0 (G0/0)
- IP Address: `192.168.20.1`

**LA Router**
- Interface: GigabitEthernet0/0 (G0/0)
- IP Address: `192.168.20.2`

Both routers use their G0/0 interfaces to connect to the same network. This connection allows them to exchange traffic and routing information.

### Network 3: Los Angeles Local Network

This is the network where PC2 is located.

- **Network Address:** `192.168.30.0/24`

**LA Router**
- Interface: GigabitEthernet0/1 (G0/1)
- IP Address: `192.168.30.1`

**PC2**
- Interface: FastEthernet0
- IP Address: `192.168.30.10`
- Default Gateway: `192.168.30.1`

The LA router's G0/1 interface connects to the Los Angeles switch. This interface acts as PC2's default gateway, allowing it to communicate with networks outside its local subnet.

## Static Routing

### Overview

This lab demonstrates how to configure static routing between two separate networks using Cisco Packet Tracer.

Static routing requires network administrators to manually configure routes on routers so they know how to reach remote networks.

### Lab Objectives

- Configure static routes on the NY and LA routers.
- Understand how routers use next-hop IP addresses to forward packets.
- Examine routing tables using `show ip route`.
- Verify connectivity between PC1 and PC2 using `ping`.

### Commands

**NY Router**

```bash
enable
configure terminal
ip route 192.168.30.0 255.255.255.0 192.168.20.2
```

**LA Router**

```bash

enable
configure terminal
ip route 192.168.10.0 255.255.255.0 192.168.20.1
```

## RIP Routing

### Overview

This lab demonstrates how to configure RIP (Routing Information Protocol) between two separate networks using Cisco Packet Tracer.

RIP is a dynamic routing protocol that allows routers to automatically exchange routing information and learn how to reach remote networks.

### Lab Objectives

- Configure RIP version 2 on the NY and LA routers.
- Understand how routers exchange routing information.
- Learn how RIP uses hop count to select routes.
- Verify connectivity between PC1 and PC2 using `ping`.

### Commands

**NY Router**

```bash
enable
configure terminal
router rip
version 2
network 192.168.10.0
network 192.168.20.0
```

**LA Router**

```bash
enable
configure terminal
router rip
version 2
network 192.168.20.0
network 192.168.30.0
```

## OSPF Routing

### **Overview**

This lab demonstrates how to configure OSPF (Open Shortest Path First) between two separate networks using Cisco Packet Tracer.

OSPF is a dynamic link-state routing protocol that allows routers to exchange routing information and calculate the best path to remote networks using cost.

### **Lab Objectives**

- Configure OSPF on the NY and LA routers.
- Understand how routers establish OSPF neighbor relationships.
- Learn how OSPF uses cost to select the best route.
- Understand OSPF areas and wildcard masks.
- Verify connectivity between PC1 and PC2 using `ping`.

### **Commands**

**NY Router**
```bash
enable
configure terminal
router ospf 1
network 192.168.10.0 0.0.0.255 area 1
network 192.168.20.0 0.0.0.255 area 1
```


**LA Router**

```bash
enable
configure terminal
router ospf 1
network 192.168.20.0 0.0.0.255 area 1
network 192.168.30.0 0.0.0.255 area 1
```

## EIGRP Routing

### **Overview**

This lab demonstrates how to configure EIGRP (Enhanced Interior Gateway Routing Protocol) between two separate networks using Cisco Packet Tracer.

EIGRP is an advanced distance-vector dynamic routing protocol that allows routers to exchange routing information and automatically learn routes to remote networks.

### **Lab Objectives**

- Configure EIGRP on the NY and LA routers.
- Understand how routers establish EIGRP neighbor relationships.
- Learn how EIGRP uses a composite metric to select routes.
- Understand the role of the Diffusing Update Algorithm (DUAL).
- Verify connectivity between PC1 and PC2 using `ping`.

### **Commands**

**NY Router**
```bash
enable
configure terminal
router eigrp 10
network 192.168.10.0
network 192.168.20.0
```

**LA Router**
```bash
enable
configure terminal
router eigrp 10
network 192.168.20.0
network 192.168.30.0
```

