# 🌐 Cisco Packet Tracer Network Design

This project demonstrates a **LAN-to-WAN hybrid topology** built using Cisco Packet Tracer.  
The design connects multiple **LANs (switch + PCs)** through **routers**, forming a **wide area network (WAN)**.  

---

## 🖼️ Network Topology

![Network Topology](image.png)
*(Replace `topology.png` with the actual name/path of your uploaded diagram)*

---

## 🔹 Topology Overview

- **LAN 1**  
  - 2 PCs connected to a Switch  
  - Switch connected to **Router 1**  
  - Subnet: `192.168.10.0/24`

- **LAN 2**  
  - 2 PCs connected to a Switch  
  - Switch connected to **Router 2**  
  - Subnet: `192.168.20.0/24`

- **LAN 3**  
  - 2 PCs connected to a Switch  
  - Switch connected to **Router 3**  
  - Subnet: `192.168.30.0/24`

- **Routers Interconnection**  
  - Router 1 ↔ Router 2 ↔ Router 3 (via **Serial & Gigabit links**)  
  - WAN subnets: `10.0.0.0/30`, `20.0.0.0/30`, `30.0.0.0/30`

---

## 🔹 Key Features

- **Star topology at LAN level** (each switch connects end devices).  
- **Point-to-Point WAN topology** between routers.  
- **Hybrid Network Topology** overall (LAN + WAN).  
- Demonstrates **IP subnetting** and **inter-router communication**.  
- Useful for practicing **static routing / dynamic routing protocols (e.g., RIP, OSPF, EIGRP)**.  

---

## 📌 Tools Used
- Cisco Packet Tracer  
- Basic network devices: PCs, Switches, Routers (ISR4331 series)  

---

## 🚀 How to Use
1. Clone this repository.  
2. Open the `.pkt` file in **Cisco Packet Tracer**.  
3. Verify IP addressing on PCs and routers.  
4. Configure routing (Static / RIP / OSPF) to enable end-to-end connectivity.  
5. Test with `ping` between different LAN PCs.  

---

## 📚 Learning Outcomes
- Understanding of **LAN vs WAN topologies**.  
- Practice on **router configurations and IP subnetting**.  
- Hands-on with **interconnecting multiple networks** in Cisco Packet Tracer.  

---

✍️ *Designed & documented by [Your Name]*  
