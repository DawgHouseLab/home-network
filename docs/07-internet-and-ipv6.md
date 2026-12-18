# Internet and IPv6

How the internet connection reaches the UniFi gateway, and how IPv6 runs end to end without opening a way
around Pi-hole.

## The ISP gateway stays in passthrough

The fiber service comes with the ISP's own gateway, and it has to stay in the path: it handles the fiber
authentication. Instead of letting it route, it runs in **IP passthrough**:

| Setting on the ISP gateway | Value | Why |
|---|---|---|
| IP passthrough | On, fixed to the UCG Max's MAC address | The UCG Max gets the public IPv4 address, so there's no double NAT |
| Wi-Fi | Off | One set of Wi-Fi networks, all managed in UniFi |
| Firewall and port rules | None | The UCG Max is the only firewall |

That means one router, one firewall and one place to manage everything.

**Why not remove the ISP gateway entirely?** Some fiber services can be connected straight to a UniFi gateway
through an SFP module, skipping the ISP box. It saves a device and a little latency, but it means extracting
authentication certificates and relying on an unofficial setup that can break after an ISP update. With
passthrough working cleanly, it wasn't worth the risk.

## IPv6

IPv6 is on for the main network and off for IoT and Cameras.

### WAN

| Setting | Value |
|---|---|
| IPv6 connection | DHCPv6 |
| Prefix delegation size | /64 |

The ISP delegates a /64 to the UCG Max through the passthrough, and it usually stays the same for months.

### Main network (VLAN 1)

| Setting | Value | Why |
|---|---|---|
| IPv6 interface type | Prefix delegation | Uses the /64 from the WAN |
| Client addressing | SLAAC, with router advertisements on | Devices give themselves an address; nothing to manage |
| IPv6 DNS server | **The Pi's link-local address only** | Devices ask Pi-hole over IPv6 too, so ad blocking still works |
| Auto DNS | Off | Stops the gateway from advertising itself as a DNS server |

**Why the Pi's link-local address?** A link-local (`fe80::`) address never depends on the ISP's prefix,
so it can't change when the prefix does. The Pi builds it from its own MAC address (`addr-gen-mode eui64` in
NetworkManager), so it's stable across reboots too. Apple, Windows and Android devices all accept a link-local
DNS server.

A private `fd00::` address doesn't work for this: UniFi won't advertise or route that range, so other devices
can't reach it.

### Keeping DNS airtight on IPv6

Without matching IPv6 rules, a device could skip Pi-hole by sending DNS queries over IPv6. So the IPv4 rules
have IPv6 twins:

| Order | Rule | What it does |
|---|---|---|
| 1 | Allow Pi-hole IPv6 DNS | Lets the Pi itself reach the internet's DNS servers over IPv6, matched by the Pi's MAC address |
| 2 | Block DNS Bypass IPv6 | Rejects every other IPv6 DNS query (ports 53 and 853) headed to the internet |

The allow rule has to sit above the block rule, or the Pi would block itself.

### Unbound on IPv6

Unbound runs with `do-ip6: yes`, so it can reach DNS servers that only answer over IPv6. After turning it on,
restart Unbound once to clear any lookups it cached as failures while IPv6 was off.

### Why IoT and Cameras stay IPv4-only

Those devices don't need IPv6, and leaving it off means one less path around the DNS and firewall rules.
See [VLANs and firewall zones](02-vlans-and-firewall.md).

## Checking it

- **[test-ipv6.com](https://test-ipv6.com)** scores **10/10** from the main network.
- `scutil --dns | grep nameserver` on a Mac shows only the Pi's IPv4 and link-local IPv6 addresses.
- Pi-hole's query log shows IPv6 clients and AAAA lookups.
