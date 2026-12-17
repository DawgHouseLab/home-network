<div align="center">

# Home Network

**The network side of my home lab, documented:** a UniFi gateway, switches and Wi-Fi, VLANs with
zone-based firewall rules, Pi-hole DNS that can't be bypassed, and Homebridge for Apple Home.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![UniFi](https://img.shields.io/badge/UniFi-0559C9?logo=ubiquiti&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?logo=pi-hole&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)

</div>

This is the companion to [**homelab-stack**](https://github.com/DawgHouseLab/homelab-stack), which
covers the NAS and its Docker apps. This repo covers everything between the internet and the devices:
how it's wired, how it's segmented, and why. It's written so you can copy the ideas onto your own UniFi
network, and it's honest about what isn't done yet.

## The network at a glance

```mermaid
flowchart TB
  NET[Internet] --> GW[UCG Max gateway<br/>firewall · routing · Protect recorder]
  GW --> SW[Main switch<br/>USW Ultra 60W · PoE]
  SW --> AP1[U6 Pro<br/>bottom floor]
  SW --> UM[Unmanaged switch<br/>main floor]
  UM --> AP2[U7 Pro XG<br/>main floor · PoE injector]
  UM --> AV[TVs · receiver · Xbox · PC]
  SW --> AP3[U6 In-Wall<br/>top floor]
  SW --> PI[Raspberry Pi<br/>Pi-hole + Unbound · Homebridge]
  SW --> OF[Office switch<br/>USW Flex Mini]
  OF --> NAS[TrueNAS server<br/>see homelab-stack]
  PHONE[Phone away from home] -. Tailscale .-> NAS
```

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

## What isn't perfect yet

- **Devices are still moving.** The IoT and camera VLANs and their rules are built, and devices are being re-paired onto them one at a time.
- **One flat network for everything else.** Personal devices still share VLAN 1 with the network gear and the server, until the [Management/Trusted split](https://github.com/DawgHouseLab/home-network/issues).
- **An unmanaged switch on the main floor.** UniFi can't see or VLAN the devices behind it, and the Wi-Fi 7 AP needs a separate PoE injector.
- **Access points sit low.** They're at existing jacks and on furniture, not on ceilings, and UniFi's Wi-Fi check flags access point density.
- **DNS depends on one Pi.** A second Pi-hole is planned.
- **No UPS.**

Progress is tracked in the [issues](https://github.com/DawgHouseLab/home-network/issues).

## License

[MIT](LICENSE). Use it, change it, share it.
