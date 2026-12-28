<div align="center">

<img src="assets/banner.svg" alt="DawgHouseLab Home Network: UniFi, VLAN segmentation, zone-based firewall, Pi-hole, Homebridge, Tailscale" width="100%">

**The network side of my home lab, documented end to end:** a UniFi gateway, switches and Wi-Fi, VLANs with
zone-based firewall rules, Pi-hole DNS that can't be bypassed, and Homebridge for Apple Home.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/DawgHouseLab/home-network)](https://github.com/DawgHouseLab/home-network/commits/main)
[![Roadmap](https://img.shields.io/github/issues/DawgHouseLab/home-network?label=roadmap%20items)](#roadmap)
![UniFi](https://img.shields.io/badge/UniFi-0559C9?logo=ubiquiti&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?logo=pi-hole&logoColor=white)
![Homebridge](https://img.shields.io/badge/Homebridge-491F59?logo=homebridge&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)

**[🌐 Read the case study](https://dawghouselab.github.io/home-network/)** · [The network](#the-network-at-a-glance) · [Networks](#networks) · [Guides](#guides) · [Roadmap](#roadmap) · [What isn't perfect yet](#what-isnt-perfect-yet)

</div>

## What this shows

- **Network segmentation:** separate IoT and camera VLANs, each in its own firewall zone, with a Management/Trusted split planned.
- **Least-privilege firewall policy:** 8 ordered zone rules. The main network can reach in; nothing in IoT or Cameras can start a connection back.
- **DNS security:** recursive DNS with Pi-hole and Unbound, and rules that stop devices from bypassing it, over IPv4 and IPv6.
- **Dual-stack internet:** the ISP gateway in passthrough (no double NAT), with IPv6 prefix delegation and a 10/10 IPv6 test score.
- **Threat protection and visibility:** UniFi intrusion prevention, with every block, honeypot hit and admin sign-in sent to Grafana.
- **No port forwarding:** remote access only over Tailscale, with no exposed VPN.
- **Mixed-vendor integration:** third-party cameras in UniFi Protect, and non-HomeKit devices in Apple Home through Homebridge.
- **Documentation and planning:** every decision written down, with known gaps tracked as issues on a phased roadmap.

This is the companion to [**homelab-stack**](https://github.com/DawgHouseLab/homelab-stack), which
covers the NAS and its Docker apps. This repo covers everything between the internet and the devices:
how it's wired, how it's segmented, and why. It's written so you can copy the ideas onto your own UniFi
network, and it's honest about what isn't done yet.

## The network at a glance

<p align="center"><img src="assets/network-map.svg?v=7" alt="Network diagram by floor. Bottom floor: fiber comes in through the ISP gateway in passthrough mode, then into a UCG Max gateway and a USW Ultra 60W PoE switch in the garage network panel, alongside a Raspberry Pi running Pi-hole and Homebridge. The switch feeds a U6 Pro access point and an office USW Flex Mini switch with the TrueNAS server. Main floor: an unmanaged switch feeds a U7 Pro XG access point through a PoE injector, plus wired TV, AV gear, a console and a PC. Top floor: a U6 In-Wall access point whose built-in ports wire a TV and streaming box. Round icons around each access point show the kinds of Wi-Fi devices it serves: phones, laptops, smart plugs, lights and cameras. Below the house, about 50 devices are grouped by VLAN: Main (VLAN 1) for phones, laptops, TVs, consoles and servers; IoT (VLAN 20) for about 25 smart devices that are moving over; Cameras (VLAN 30) for 3 UniFi and 3 Tapo cameras; and a planned Trusted VLAN 10. Away from home, a phone or laptop reaches the NAS over Tailscale." width="100%"></p>

| Gear | Role |
|---|---|
| **UCG Max** | Gateway, firewall, UniFi console, and UniFi Protect recording to a 512 GB SSD |
| **USW Ultra 60W** | Main 8-port PoE switch, next to the gateway |
| **USW Flex Mini** | Office switch for the NAS and desk, on the one cable run I added |
| **U7 Pro XG, U6 Pro, U6 In-Wall** | One access point per floor, all on the builder's existing Ethernet |
| **Raspberry Pi** | Pi-hole with Unbound (recursive DNS) and Homebridge |
| **Cameras** | 2× G3 Instant and a G4 Doorbell Pro, plus 3 TP-Link Tapo cameras adopted into Protect |

## Networks

| VLAN | Name | Who's on it | Can reach |
|---|---|---|---|
| 1 | Default (becoming **Management**) | Everything today; later the gateway, switches, APs, NAS and Pi | Everything |
| 10 | **Trusted** *(planned)* | Phones, laptops, TVs, consoles | Internet, plus DNS, the apps behind the reverse proxy, and HomeKit |
| 20 | **IoT** | Smart plugs and bulbs, thermostats, appliances | Internet and Pi-hole DNS only |
| 30 | **Cameras** | UniFi and third-party cameras | The gateway recorder; third-party cameras also get internet for updates |

Your main network can reach IoT and Cameras, so phones and Homebridge keep control, but nothing in
those zones can start a connection back. There is no port forwarding at all.

## Guides

1. **[Topology and gear](docs/01-topology-and-gear.md)**: what's where, how it's powered, and why
2. **[VLANs and firewall zones](docs/02-vlans-and-firewall.md)**: the IoT and camera segments, rule by rule
3. **[Wi-Fi](docs/03-wifi.md)**: two networks, IoT optimization, PPSK and its 6 GHz limit, access point placement
4. **[DNS with Pi-hole](docs/04-dns-pihole.md)**: recursive DNS, local app names, and blocking DNS bypass
5. **[Smart home and cameras](docs/05-smart-home-and-cameras.md)**: Homebridge, HomeKit across VLANs, Protect with third-party cameras
6. **[Remote access](docs/06-remote-access.md)**: Tailscale instead of open ports or the gateway's built-in VPN
7. **[Internet and IPv6](docs/07-internet-and-ipv6.md)**: the ISP gateway in passthrough, and IPv6 without a way around Pi-hole
8. **[Hardening](docs/08-hardening.md)**: intrusion prevention, safe-change settings, nothing forwarded in, and security events in Grafana

## Roadmap

Segmentation is being rolled out in phases, so nothing breaks at once. Hardware comes before the last
phase because devices behind an unmanaged switch can't be put on separate VLANs.

```mermaid
flowchart LR
  P1["✅ Phase 1<br/>Segmentation built"] --> P2["🔄 Phase 2<br/>Move devices"]
  P2 --> P3["🛒 Phase 3<br/>Hardware upgrades"]
  P3 --> P4["🔒 Phase 4<br/>Management / Trusted split"]
```

| Phase | Status | Work | Tracking |
|---|---|---|---|
| **1. Segmentation built** | ✅ Done | IoT (VLAN 20) and Cameras (VLAN 30) networks, IoT and Cameras firewall zones, 8 ordered rules, Pi-hole-only DNS with bypass blocked, camera internet limited to the third-party cameras that need updates | [#1](https://github.com/DawgHouseLab/home-network/issues/1) |
| **2. Move devices** | 🔄 In progress | Private pre-shared keys (PPSK) on the IoT Wi-Fi so one network name serves both VLANs; re-pair about 25 smart devices one at a time; fixed addresses for the cameras; ~~turn off the unused built-in VPN~~ ✅ | [#5](https://github.com/DawgHouseLab/home-network/issues/5), [#6](https://github.com/DawgHouseLab/home-network/issues/6) |
| **3. Hardware upgrades** | 🛒 Planned | Replace the main-floor unmanaged switch with a UniFi PoE switch (also retires the PoE injector); add a UPS for the gateway, switch, Pi and NAS; add a second Pi-hole on a Raspberry Pi 3, then rebuild the main Pi on Raspberry Pi OS Trixie; move the panel gear into a 10-inch rack (spring) | [#3](https://github.com/DawgHouseLab/home-network/issues/3), [#7](https://github.com/DawgHouseLab/home-network/issues/7), [#4](https://github.com/DawgHouseLab/home-network/issues/4), [#9](https://github.com/DawgHouseLab/home-network/issues/9), [#8](https://github.com/DawgHouseLab/home-network/issues/8) |
| **4. Management / Trusted split** | 🔒 After phase 3 | Keep network gear, the NAS and the Pi on VLAN 1 as Management; move phones, laptops, TVs and consoles to a new Trusted VLAN 10 with only the access they need | [#2](https://github.com/DawgHouseLab/home-network/issues/2) |

## What isn't perfect yet

- **Devices are still moving.** The IoT and camera VLANs and their rules are built, and devices are being re-paired onto them one at a time.
- **One flat network for everything else.** Personal devices still share VLAN 1 with the network gear and the server, until the [Management/Trusted split](https://github.com/DawgHouseLab/home-network/issues/2).
- **An unmanaged switch on the main floor.** UniFi can't see or VLAN the devices behind it, and the Wi-Fi 7 AP needs a separate PoE injector.
- **DNS depends on one Pi.** A second Pi-hole is planned.
- **No UPS.**

Each gap maps to a roadmap phase above, and progress is tracked in the [issues](https://github.com/DawgHouseLab/home-network/issues).

## About

Designed, built and documented as part of **DawgHouseLab**, my home lab.
The NAS side lives in [homelab-stack](https://github.com/DawgHouseLab/homelab-stack).

## License

[MIT](LICENSE). Use it, change it, share it.
