# 🌐 Cisco Packet Tracer Network Design

This project demonstrates a **Hybrid Network Topology** built using Cisco Packet Tracer.  
The design connects multiple **LANs (switch + PCs)** through **routers**, which are interconnected in a **Ring WAN Topology**.  

---

## 🖼️ Network Topology

![3LAN](image-1.png) 


---

## 🔹 Topology Overview

### LAN Segments
- **LAN 1**
  - PC1 → `192.168.10.2`
  - PC2 → `192.168.10.3`
  - Router 1 (LAN Interface) → `192.168.10.1` (**Default Gateway**)
  - Subnet: `192.168.10.0/24`

- **LAN 2**
  - PC4 → `192.168.20.2`
  - PC5 → `192.168.20.3`
  - Router 2 (LAN Interface) → `192.168.20.1` (**Default Gateway**)
  - Subnet: `192.168.20.0/24`

- **LAN 3**
  - PC2 → `192.168.30.2`
  - PC3 → `192.168.30.3`
  - Router 3 (LAN Interface) → `192.168.30.1` (**Default Gateway**)
  - Subnet: `192.168.30.0/24`

### WAN Connections (Routers)
- **Router 1 ↔ Router 2** → Subnet `10.0.0.0/30`
- **Router 2 ↔ Router 3** → Subnet `20.0.0.0/30`
- **Router 3 ↔ Router 1** → Subnet `30.0.0.0/30`

 This creates a **Ring Topology** between the routers.

---

## 🔹 Key Features

- **Star topology at LAN level** (each switch connects PCs to a router).  
- **Ring topology at WAN level** (routers connected in a closed loop).  
- **Hybrid Network Topology** overall (Star + Ring).  
- Demonstrates **default gateway usage** for each LAN.  
- Supports testing of **static routing** and **dynamic routing protocols** (RIP, OSPF, EIGRP).  

---

## Tools Used
- Cisco Packet Tracer  
- Devices: PCs, Switches, Routers 

---

## How to Use
1. Clone this repository.  
2. Open the `.pkt` file in **Cisco Packet Tracer**.  
3. Configure IP addresses on PCs and routers as shown above.  
4. Set each PC’s **Default Gateway** to the router interface of its LAN.  
5. Configure **routing** (Static / RIP / OSPF) on the routers for full LAN-to-LAN communication.  
6. Test with `ping` between different LAN PCs.  

---

---

*Designed & documented by Alvee*
