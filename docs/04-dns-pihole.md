# 4. DNS with Pi-hole

Every device on every network uses one DNS server: Pi-hole on a Raspberry Pi.

## Pi-hole + Unbound

- **Pi-hole** filters ads and trackers for the whole house, including smart TVs and apps where an ad blocker can't be installed.
- **Unbound** makes the Pi a full recursive resolver. It asks the root and authoritative servers directly, so no third-party DNS company sees what we look up.
- **Local app names:** one Pi-hole rule answers every name under my domain with the NAS's address, so `jellyfin.<domain>` and the rest work at home with real HTTPS. See homelab-stack's [DNS guide](https://github.com/DawgHouseLab/homelab-stack/blob/main/docs/02-dns-and-https.md).

**Listening mode:** Pi-hole's default only answers its own subnet. With more than one VLAN, or Tailscale clients, set it to answer all origins. The Pi isn't reachable from the internet, so that's safe.

## DNS can't be bypassed

Some devices ignore DHCP and use their own DNS server, like `8.8.8.8`. Firewall rules stop that:

| Rule | From | To | Ports | Action |
|---|---|---|---|---|
| Allow Pi-hole IPv6 DNS | the Pi | Internet | 53, 853 | Allow |
| Block DNS Bypass | Main, except the Pi | Internet | TCP/UDP 53, 853 | Reject |
| Block DNS Bypass IPv6 | Main, except the Pi | Internet | TCP/UDP 53, 853 | Reject |
| Block IoT / Cameras DNS Bypass | IoT, Cameras | Internet | TCP/UDP 53, 853 | Reject |

**How the "except the Pi" part works:** in UniFi's rule, set the source to the Pi's address and tick
**Match Opposite**, so the rule covers everything except the Pi.

**Why Reject rather than Block:** a rejected device gives up immediately and falls back to the DNS it
was handed. A blocked one waits for a timeout.

**IPv6:** the main network advertises the Pi's link-local IPv6 address as its only DNS server, and the
same bypass rules exist for IPv6. The IoT and camera networks don't use IPv6 at all. Details are in
[Internet and IPv6](07-internet-and-ipv6.md).

## What it blocks that you might need

**Apps that break:** if a household app stops working, check Pi-hole's query log before blaming
the network. Allowlisting a few domains is normal. I had to allow one video app's domains, because
blocking them broke live streaming from it.

## Next: a second Pi-hole

With one Pi, a dead SD card means no DNS for the house. The plan is a second Pi-hole on a Raspberry
Pi 3, kept in sync automatically, with both handed out by DHCP.
