# 3. Wi-Fi

Two Wi-Fi networks. Every extra network name costs airtime, so I keep the count low.

| Wi-Fi | Bands | Security | Lands on |
|---|---|---|---|
| **Main** | 2.4, 5 and 6 GHz | WPA2/WPA3 | Default (later Trusted) |
| **IoT** | 2.4 GHz only | WPA2 with PPSK | IoT or Cameras, depending on the password |

## The main Wi-Fi

It runs on all three bands, so Wi-Fi 6E and 7 devices get 6 GHz. That's also why the guest network
doesn't share this Wi-Fi name through PPSK: **6 GHz requires WPA3, and PPSK only works with WPA2.**
Turning PPSK on here would switch off 6 GHz and the U7 Pro XG's Wi-Fi 7 speed with it.

## The IoT Wi-Fi

Smart devices are fussy about joining Wi-Fi. UniFi's IoT settings for this network:

- **2.4 GHz only,** because most smart devices are 2.4 GHz anyway and some can't pick a band on a dual-band network.
- **Force Wi-Fi 4 mode,** for old radio chips that misbehave with newer features.
- **Client device isolation on,** so devices on this Wi-Fi can't talk to each other directly. The Pi (wired) and the main network can still reach them.
- **No band steering, fast roaming or BSS transition,** since IoT devices often don't support them.

### One Wi-Fi, two VLANs: PPSK

UniFi's **Private Pre-Shared Keys** let one Wi-Fi name have several passwords, each mapped to a
network. IoT and Cameras share this one Wi-Fi:

- IoT password → IoT VLAN
- Camera password → Cameras VLAN

When you turn PPSK on, map the Wi-Fi's existing password to IoT. Devices already using it then move
to the IoT VLAN with no re-pairing.

**Do cameras suffer on a 2.4 GHz-only network?** Not in practice. An HD stream needs a few Mbps, and
2.4 GHz reaches farther through walls and windows. One of my G3 Instants on 5 GHz was sitting around
-78 dBm. The firewall rules don't slow streams either: video only goes to the gateway, which is where
the rules run.

## Placement and health

See [Topology](01-topology-and-gear.md#access-points-one-per-floor). Short version: one AP per floor
on existing jacks, which works but isn't ideal. UniFi's **WiFi Doctor** and the dashboard's "AP
deployment density" warning are worth checking after any change.
