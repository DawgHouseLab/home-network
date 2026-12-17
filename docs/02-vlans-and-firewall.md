# 2. VLANs and firewall zones

UniFi Network's **zone-based firewall** groups networks into zones, and rules go between zones
instead of between every pair of networks. A new custom zone starts blocked from every other zone
except the internet (External) and the gateway, which is a good default for untrusted devices.

## The networks

| Network | VLAN | DHCP DNS | Zone | IPv6 |
|---|---|---|---|---|
| Default | 1 | Pi-hole | Internal | On |
| IoT | 20 | Pi-hole | IoT (custom) | Off |
| Cameras | 30 | Pi-hole | Cameras (custom) | Off |

- **DNS:** set each network's DHCP DNS to the Pi-hole address by turning off *Auto DNS Server*, so devices get Pi-hole from the start.
- **IPv6:** I leave it off on IoT and Cameras. It's one less path around the DNS rules, and those devices don't need it.
- **Address pools:** on Cameras, the DHCP pool starts at `.100`, which leaves a small range free for fixed addresses (the third-party cameras below).

## The rules

Custom rules sit above UniFi's built-in ones, and within a zone pair they're checked top to bottom.

| # | Name | From | To | What | Action |
|---|---|---|---|---|---|
| 1 | Allow Main to IoT | Internal | IoT | Any | Allow (+ return traffic) |
| 2 | Allow Main to Cameras | Internal | Cameras | Any | Allow (+ return traffic) |
| 3 | Allow IoT DNS to Pi-hole | IoT | Internal | Pi-hole, TCP/UDP 53 | Allow |
| 4 | Allow Cameras DNS to Pi-hole | Cameras | Internal | Pi-hole, TCP/UDP 53 | Allow |
| 5 | Block IoT DNS Bypass | IoT | External | TCP/UDP 53, 853 | Reject |
| 6 | Block Cameras DNS Bypass | Cameras | External | TCP/UDP 53, 853 | Reject |
| 7 | Allow Tapo Internet | Cameras (reserved range) | External | Any | Allow |
| 8 | Block Cameras Internet | Cameras | External | Any | Block |

What that adds up to:
- **IoT** reaches the internet and the Pi's DNS, and nothing else at home. UniFi's default already allows IoT to reach External.
- **Cameras** reach only the gateway, where Protect records. Third-party cameras in the reserved range also reach the internet, for their app and firmware updates.
- **Main** can still reach both zones, so phones, the Home app and Homebridge keep working. *Return traffic* lets the replies come back. Nothing in IoT or Cameras can open a connection into Main.
- **Outside DNS is rejected** from both zones (and from Main too, see [DNS](04-dns-pihole.md)), so devices with hard-coded DNS still get Pi-hole's filtering. Reject answers right away, while Block makes the device wait for a timeout.

Rule 8 makes UniFi ask "Block all traffic to the internet?". That's expected: rule 7 sits above it.

## Moving devices without breaking them

Creating the networks and rules changes nothing by itself. Devices only move when they join a Wi-Fi
network that belongs to the new VLAN ([Wi-Fi](03-wifi.md)). UniFi has no per-device "move this Wi-Fi
client to another VLAN" option.

1. **Move one device at a time.** Re-pair it in its own app onto the IoT Wi-Fi (or with the camera password). Some devices need a factory reset to change networks.
2. **Check it** still works from the Home app or its own app before moving the next one.
3. **Give cameras fixed addresses** in the reserved range, then update them in Protect so recording doesn't stop.
4. **To undo,** point the Wi-Fi back at the main network.

## Next: Management and Trusted

Today personal devices share VLAN 1 with the gateway, switches, APs, NAS and Pi. The plan is:

- **Leave the network gear on VLAN 1.** UniFi devices manage themselves over the untagged network, and moving them is the classic way to lose one mid-change.
- **Move personal devices to a new Trusted VLAN 10** instead. Pointing the main Wi-Fi at VLAN 10 moves every phone and laptop automatically. Wired devices are set per switch port.
- **Allow Trusted → Management** only for DNS, the apps behind the reverse proxy (443) and HomeKit to Homebridge. Admin pages are reached over Tailscale or from one trusted machine.

This waits on replacing the unmanaged main-floor switch ([Topology](01-topology-and-gear.md#the-weak-spot-the-unmanaged-switch)).
