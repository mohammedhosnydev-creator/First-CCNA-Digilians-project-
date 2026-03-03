🔹 Project Overview

We designed and implemented an enterprise network that includes:

🏢 Multiple Departments (HR, Sales, IT, PR)

🌐 VLAN segmentation for traffic isolation

🔁 Inter-VLAN Routing using Router-on-a-Stick

🛡️ First Hop Redundancy using HSRP

🔄 Load balancing between two routers

🌉 Trunking between switches

🌳 Spanning Tree Protocol (PVST)

🔐 Port Security & BPDU Guard

📡 DHCP Relay using IP Helper

🔒 Device Hardening & Basic Security Configuration

📊 SNMP Configuration for Monitoring

🔹 Technical Concepts Implemented

✅ VLAN Segmentation

VLAN 10 – HR

VLAN 20 – Sales

VLAN 30 – IT

VLAN 40 – PR

Each department was isolated in its own broadcast domain.

✅ Inter-VLAN Routing (Router-on-a-Stick)

Subinterfaces configured with encapsulation dot1Q

Gateway IPs configured per VLAN

Centralized routing between departments

✅ HSRP (High Availability & Load Distribution)
We configured HSRP on both routers with different priorities per VLAN:

R1 Active for VLANs 10 & 30

R2 Active for VLANs 20 & 40

This achieved:
✔ Gateway Redundancy
✔ Traffic Load Sharing
✔ Automatic Failover
✔ Preemption enabled

✅ DHCP Relay (IP Helper Address)
Configured ip helper-address to forward DHCP requests to the DHCP server located in VLAN 30.

✅ Switch Security Implementation

🔹 Port Security with:

Sticky MAC

Violation mode: Restrict

🔹 BPDU Guard enabled on access ports

🔹 PortFast on end-user ports

🔹 Unused ports administratively shutdown

✅ Trunking

802.1Q trunking between core and access switches

Allowed VLAN control on trunk links

✅ Spanning Tree

PVST mode enabled

BPDU Guard protection

Loop prevention mechanisms

✅ Device Hardening

service password-encryption

enable secret

Console & VTY login protection

MOTD Banner

SNMP configuration

CEF enabled

🔹 What This Project Demonstrates

💡 Enterprise Network Design
💡 High Availability Architecture
💡 Layer 2 & Layer 3 Integration
💡 Network Security Best Practices
💡 Redundancy & Load Balancing
💡 Real-world Cisco Configuration

This project strengthened my practical skills in:

🔹 HSRP
🔹 VLAN & Trunking
🔹 STP
🔹 Port Security
🔹 Inter-VLAN Routing
🔹 Network Hardening

Grateful to be part of this journey and excited for the next challenge 💪🔥
