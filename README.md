# Multi-Area OSPF Enterprise Network Design

![OSPF Network Topology](Diagrams/OSPF.png)

---

## 🧠 Project Overview

This project demonstrates the implementation of a **multi-area OSPF (Open Shortest Path First) network**
designed using enterprise hierarchical principles.

The network is divided into **four distinct areas (Area 1–4)** connected through a **central backbone (Area 0)**,
ensuring efficient routing, scalability, and optimized convergence.

Each area represents a large-scale enterprise network segment supporting hundreds of thousands to millions of hosts.

---

## 🌐 Network Design Summary

### 🔹 Enterprise Addressing Scheme

| Network | Hosts | Network Address | Subnet Mask | Default Gateway |
|--------|------|----------------|-------------|----------------|
| Area 1 | 1,000,000 | 20.0.0.0/12 | 255.240.0.0 | 20.15.255.254 |
| Area 2 | 500,000 | 20.16.0.0/13 | 255.248.0.0 | 20.23.255.254 |
| Area 3 | 250,000 | 20.24.0.0/14 | 255.252.0.0 | 20.27.255.254 |
| Area 4 | 130,000 | 20.28.0.0/15 | 255.254.0.0 | 20.29.255.254 |

### 🔹 Point-to-Point Links
- 192.168.1.0/28  
- 192.168.2.0/28  
- 192.168.3.0/28  
- 192.168.4.0/28  

---

## 🏗️ Architecture

- **Area 0 (Backbone):** Core routing network
- **ABR Routers:** Connect each area to Area 0
- **Loopback Interfaces:** Used for router IDs
- **Hierarchical Model:** Core → Distribution → Access

---

## ⚙️ OSPF Implementation

- Separate OSPF process per router
- Wildcard masks used for network advertisement
- Passive interfaces configured for security
- High-speed reference bandwidth manually defined

---

## 🔍 Key Features

✔ Multi-area OSPF (Area 0–4)  
✔ Area Border Router (ABR) design  
✔ Scalable enterprise addressing  
✔ Loopback-based router IDs  
✔ Controlled LSA propagation  
✔ Efficient backbone routing  

---

## 🧪 Verification

- Neighbor adjacency established across backbone  
- Inter-area routing successful  
- Full connectivity across all networks  
- Routing tables populated correctly  

---

## 🎯 Learning Outcomes

- Multi-area OSPF design and deployment  
- Enterprise IP addressing and subnetting  
- ABR configuration and behavior  
- Backbone routing principles (Area 0)  
- Network scalability techniques  

---

## 👤 Author

**EDWIN MWANGI**  
Networking & ICT  
Enterprise Routing & OSPF Design