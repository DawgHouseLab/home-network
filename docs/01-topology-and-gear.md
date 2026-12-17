# 1. Topology and gear

## How it's wired

The house is three floors with Ethernet the builder ran to a network panel on the bottom floor. I kept
that wiring and added one new run, to my office.

- **Gateway → main switch.** The UCG Max sits in the network panel in the garage, with a USW Ultra 60W and the Raspberry Pi next to it. The gateway's 2.5 GbE port faces the internet, and one LAN port feeds the switch.
- **Main switch → everything else.** It feeds the bottom-floor access point, the Pi, the office switch, the top-floor wall-plate access point, and the main-floor run.
- **Main floor.** One cable lands at an unmanaged switch that serves the Wi-Fi 7 access point and the TV, receiver, Xbox and a desktop PC. That switch has no PoE, so the access point gets power from a PoE injector.
- **Office.** A USW Flex Mini serves the NAS and my desk dock.

## Access points: one per floor

| Floor | Access point | Mounted | Notes |
|---|---|---|---|
| Bottom | U6 Pro | Just outside the network panel | Also covers the front door |
| Main | U7 Pro XG | On furniture, central | The busiest AP; carries almost half the clients |
| Top | U6 In-Wall | Swapped into the builder's wall jack | Its built-in Ethernet ports wire up the TV and Apple TV in that room |

Using existing jacks meant no new holes. The trade-off is coverage, because ceiling-mounted APs
cover a floor better than ones sitting at outlet height. UniFi's Wi-Fi check rates connection
success around 93% and flags access point density, and two window-mounted Wi-Fi cameras see a weak
signal. Ceiling mounts aren't planned: running clean cable up to the ceilings would mean too much
drywall work. Coverage gets tuned where the APs are instead, by checking channels and transmit power
in UniFi after each change.

## Power over Ethernet

The main switch powers the access points wired straight to it. Check each AP's PoE class before
buying a switch: the U7 Pro XG needs **PoE+** (about 22 W), and anything behind a non-PoE switch needs
an injector.

## Wired where it matters

The NAS, the Pi, every TV, the receiver, the Xbox, the desktop PC and my desk are on Ethernet.
Wi-Fi is for things that move.

## The weak spot: the unmanaged switch

An unmanaged switch passes everything through on one network. UniFi can't see the devices behind it,
and they can't be put on separate VLANs. It's the main blocker for splitting personal devices from
the network gear. The fix is a small managed PoE switch, which would also power the access point
and remove the injector:

- **USW Lite 8 PoE:** 8× 1 GbE, fanless, cheapest.
- **USW Flex 2.5G PoE:** 8× 2.5 GbE with a 10G uplink, if the core goes multi-gig later.
