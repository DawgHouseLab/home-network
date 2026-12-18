# 8. Hardening

What's switched on to keep the network safe, beyond the VLANs and firewall zones in
[VLANs and firewall zones](02-vlans-and-firewall.md). Most of it is free and built into UniFi.

## Threat protection (UniFi CyberSecure)

| Setting | State | What it does |
|---|---|---|
| **Intrusion Prevention (IPS)** | On | Inspects traffic for known exploits, malware callbacks and scans, using UniFi's free signature set, and blocks matches. The UCG Max runs it at close to gigabit, so the 1 Gbps fiber doesn't notice. |
| Content filtering, ad blocking, encrypted DNS | Off, on purpose | Pi-hole already does this for every device. Filtering in two places makes breakage hard to trace. |
| Region blocking | Off, on purpose | Nothing is forwarded in from the internet, so there's little to gain, and it breaks things when traveling. |

Every IPS block, plus admin sign-ins and other events, is sent to Grafana: see
[Watching the network](#watching-the-network) below.

## Keeping the gateway safe from mistakes

| Setting | What it does |
|---|---|
| **Test & Confirm** | If a change cuts the console off from a device, UniFi rolls the change back on its own. |
| **Device Auto-Recovery** | Restores a device that stops responding after an update or change. |
| **Rogue DHCP detection** | Alerts if any other device starts handing out addresses, which is a common sign of a misplugged router or an attack. |
| **Automatic backups** | The UniFi configuration is backed up weekly, on top of manual downloads before big changes. |
| **Automatic updates** | UniFi devices install firmware updates on their own. |
| **Push notifications** | The UniFi app alerts on devices or the internet going offline. |

## Inbound: nothing forwarded

- **Zero port-forwarding rules** on the gateway.
- **Remote access only over Tailscale** ([Remote access](06-remote-access.md)). The gateway's own VPN servers are off, Teleport included.
- **UPnP stays on, for the Xbox's online games.** It lets a device ask the gateway to open a port for itself. That's how one of the third-party cameras once exposed itself to the internet, so a firewall rule now blocks all inbound internet traffic to that camera, and the camera VLAN takes away the rest of that risk.

## DNS that can't be skipped

- Every network hands out Pi-hole as its only DNS server, over IPv4 and IPv6.
- Firewall rules reject DNS (ports 53 and 853) to the internet from everything except the Pi, so a device with hard-coded DNS can't get around the filtering. See [DNS with Pi-hole](04-dns-pihole.md) and [Internet and IPv6](07-internet-and-ipv6.md).
- Unbound resolves names itself, so no outside DNS company sees the lookups.

## The Raspberry Pi stays patched

The Pi runs DNS for the whole house, so it updates itself, carefully:

- **Nightly at 3:30 AM,** `unattended-upgrades` installs Raspberry Pi OS (Debian) updates, including security fixes, Unbound, and Homebridge from its own repo.
- **Reboots only when an update needs one,** at 4:30 AM, so DNS is down for about a minute when nobody's using it.
- **Pi-hole is the exception.** It's the house's DNS, so it updates by hand with `pihole -up`. A small script sends a phone alert, once per new version, when a Pi-hole update is waiting.
- **Every run that changes something sends an ntfy alert** listing what updated, so nothing changes silently.

## Wi-Fi

- **WPA2/WPA3** on the main Wi-Fi, so newer devices use WPA3. 6 GHz is WPA3 only.
- **Client isolation** on the IoT Wi-Fi, so smart devices can't talk to each other directly.
- **No guest network** for now.

## Accounts

- Admin pages on the NAS sit behind single sign-on with a passkey ([homelab-stack](https://github.com/DawgHouseLab/homelab-stack/blob/main/docs/02-dns-and-https.md#single-sign-on-authelia)).

## Watching the network

The gateway sends its security log (IPS blocks, honeypot hits, firewall blocks, admin sign-ins) to the
NAS in Common Event Format, where Alloy and Loki store it and a **UniFi Security** dashboard in Grafana
shows it. Blocked attacks from the internet are normal background noise, so they stay on the dashboard.
Two alerts go to the phone instead, because they point at trouble inside the house: the UniFi honeypot
being touched, and IPS blocking traffic from one of my own devices. Setup is in homelab-stack's
[monitoring guide](https://github.com/DawgHouseLab/homelab-stack/blob/main/docs/06-monitoring-alerts.md).

## Next

- **Limit UPnP** to the Xbox alone, or turn it off and check the Xbox's NAT type.
- **Honeypot:** turn on UniFi's decoy address, so the honeypot alert has something to watch.
- **Management/Trusted split** ([#2](https://github.com/DawgHouseLab/home-network/issues/2)), so personal devices can't reach the gateway and switch admin pages at all.
