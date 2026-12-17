# 5. Smart home and cameras

## Homebridge

Homebridge runs on the same Pi as Pi-hole and brings devices that don't support Apple Home into the
Home app. Its settings are backed up to the NAS nightly (see homelab-stack's config-backup stack).

**HomeKit across VLANs** needs two things:
- **mDNS:** HomeKit finds accessories with mDNS (Bonjour), which doesn't cross VLANs by itself. UniFi's **Gateway mDNS Proxy** set to *Auto* relays it between all networks, and *Custom* lets you pick services and networks.
- **Who starts the connection:** home hubs (Apple TV, HomePod) and Homebridge are on the main network and start the connections to IoT devices, which the rules allow. IoT devices only reply.

Keep **Apple TVs and HomePods on the main network.** They're the home hubs, and they work best next to the phones.

## Cameras on UniFi Protect

Protect runs on the gateway and records to its 512 GB SSD, about a week of 24/7 recording for six cameras.

| Camera | Count | Connection | Internet |
|---|---|---|---|
| G3 Instant | 2 | Wi-Fi | None needed. Protect handles notifications |
| G4 Doorbell Pro | 1 | Wi-Fi | None needed |
| TP-Link Tapo (C120, C210) | 3 | Wi-Fi, 2.4 GHz only | Yes, for the Tapo app and firmware |

### Third-party cameras in Protect

Protect can adopt ONVIF cameras such as Tapo by address. Two things follow from that:

- **Fixed addresses:** give each one a fixed address, inside the reserved range on the Cameras VLAN. If its address changes, Protect loses it.
- **Internet for updates only:** the firewall gives that reserved range internet access, and every other camera gets none. You lose nothing in Protect. You do lose the Tapo cloud features, but firmware updates keep working.

There's also a rule blocking inbound internet traffic to one camera specifically, left over from an earlier setup.
