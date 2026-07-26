# 🚀 Enterprise Campus Switching & High Availability Lab

A comprehensive Cisco Packet Tracer lab demonstrating resilient Enterprise Campus LAN design, First Hop Redundancy, Link Aggregation, and Layer 2/3 Security.

---

## 🛠️ Key Architectural Features

* **First Hop Redundancy Protocol (FHRP):** Configured **HSRP** across Cisco 3560 Multilayer Switches to ensure seamless gateway failover and uninterrupted client connectivity.
* **Link Aggregation & Redundancy:** Deployed **LACP EtherChannel** (`channel-group`) between Core/Distribution switches for increased bandwidth and link-level redundancy.
* **Spanning Tree & VLAN Management:**
  * Implemented **Rapid Spanning Tree Protocol (RSTP)** for fast loop-free convergence.
  * Configured **VTP (Server & Client)** for central VLAN management across the switching domain.
  * Defined primary and **Backup VLANs** alongside standardized Trunk and Access port configurations.
* **Access Security:** Integrated **AAA** framework for authentication and access control across management interfaces.

---

## 📐 Topology & Architecture

* **Core / Distribution Layer:** Dual Cisco 3560 Multilayer Switches running HSRP and LACP inter-switch trunks.
* **Access Layer:** Cisco 2960 Switches supporting end-host access (PCs) across configured VLANs.

---

## 📁 Repository Contents

* `*.pkt` — Cisco Packet Tracer lab file.
* Topology screenshots for visual reference.
