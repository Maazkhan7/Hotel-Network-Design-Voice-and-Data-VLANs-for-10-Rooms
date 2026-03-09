<div align="center">

# Hotel Network Design: Voice and Data VLANs for 10 Rooms

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-VOIP-2ea44f)

</div>

---

## Overview

A hotel floor with ten rooms. Every room has an IP phone with a PC behind it, on one switch port, with voice and data in separate VLANs.

| Item | Detail |
|---|---|
| **Lab date** | 9 March 2026 |
| **Rooms** | 10, each with a Cisco 7960 phone and a PC |
| **Data VLAN** | 10, 192.168.1.0/24 |
| **Voice VLAN** | 20, 192.168.2.0/24 |
| **DHCP server** | 200.100.100.2 |
| **Devices** | One 2811 router and one switch |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

> 📝 **Note:** This repository holds the design and the Packet Tracer file. No verification output was captured.

## Key Takeaways

- The phone has a small switch inside, so one wall socket serves both devices.
- `switchport voice vlan 20` tags the voice traffic, the PC stays untagged in VLAN 10.
- A separate voice VLAN makes QoS simple: one VLAN, one priority.

## Files

| File | Description |
|---|---|
| `Hotel-Network-Design-Voice-and-Data-VLANs-for-10-Rooms.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |

*Lab completed on 9 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
