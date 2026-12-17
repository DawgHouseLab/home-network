# 6. Remote access

**Nothing is open to the internet.** The gateway has zero port-forwarding rules.

## Tailscale, not the gateway's VPN

A Tailscale node on the NAS advertises the home subnet as a route, so a phone or laptop on Tailscale
can reach everything at home, not just the NAS.

- **DNS while away:** Tailscale's split DNS sends lookups for my domain to the Pi, so the same app names work at home and away. See homelab-stack's [remote access guide](https://github.com/DawgHouseLab/homelab-stack/blob/main/docs/03-remote-access.md).
- **Only when needed:** phones use VPN On Demand, with Tailscale on only when off the home Wi-Fi.
- **New VLANs:** each new subnet you want reachable remotely has to be added to the advertised routes, then approved in the Tailscale admin console.

### Why not UniFi Teleport or the built-in VPN server?

They work fine. Tailscale was already running for the NAS, works the same on every device, and
doesn't need the gateway to accept anything from outside. I tested Teleport and left it on, so
turning it off is on the list: there should be only one way in.

## Admin access

Admin pages (gateway, switches, NAS, Dockge, Pi-hole) are only reachable from the home network or
over Tailscale. On top of that, the NAS apps' admin pages sit behind single sign-on with a passkey.
See homelab-stack's [Authelia guide](https://github.com/DawgHouseLab/homelab-stack/blob/main/docs/02-dns-and-https.md#single-sign-on-authelia).
After the Management/Trusted split, the gateway, switch and AP admin pages won't be reachable from
personal devices at all, only over Tailscale or from one trusted machine.
