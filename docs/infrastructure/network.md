# Home Network

The physical network follows the same **zero-trust principles** as the rest of the homelab: devices are grouped by how much they're trusted, everything between groups is denied by default, and nothing on the internet can start a connection in.

## 🧭 Principles

- **Default deny between networks.** Each VLAN is its own firewall zone, and only explicitly listed flows are allowed. Replies to allowed traffic return automatically.
- **Trust tiers, not device types.** Devices are placed by how far they're trusted. A lower VLAN ID means more trusted.
- **Nothing inbound from the internet.** Remote access uses [Tailscale](tailscale.md) and public services use [Cloudflare Tunnel](cloudflared.md). Both connect outward, so the router has no port forwards and UPnP is off.
- **Untrusted devices get nothing by default.** No internet, no DNS, and no reach into other networks. Exceptions are temporary and per device.
- **One template for every site.** Each location uses identical VLAN IDs, names and address layout; only the site number changes.
- **Standards over invention:** RFC 1918 addressing, RFC 8375 (`home.arpa`), RFC 1123 hostnames, 802.1Q VLANs, WPA3 with Protected Management Frames.

## 🏷️ Trust Tiers (VLANs)

| VLAN | Name | Trust | Purpose |
|---|---|---|---|
| 1 | MGMT | Infrastructure | Gateway, switches and access points only |
| 10 | TRUSTED | High | Owner's personal devices |
| 20 | SERVERS | High, exposed | Homelab hosts |
| 30 | FAMILY | Medium | Household members' devices |
| 40 | MEDIA | Low | TVs, speakers, streamers |
| 50 | IOT | Untrusted | Smart home devices |
| 60 | CAMERAS | Untrusted | IP cameras |
| 90 | GUEST | Untrusted | Visitors |
| 999 | PARKED | — | Unused switch ports; no gateway, goes nowhere |

VLAN 80 is reserved. The gaps in numbering leave room for new tiers without renumbering.

## 🔢 Addressing

Every subnet is `10.<site>.<VLAN ID>.0/24`. The second octet identifies the site, and the third octet always equals the VLAN ID, so any address tells you where a device is and how far it's trusted.

```mermaid
graph LR
    A["10 . 1 . 40 . 20"] --> B["10 — private (RFC 1918)"]
    A --> C["1 — site"]
    A --> D["40 — VLAN (MEDIA)"]
    A --> E["20 — host"]
```

Inside every subnet:

| Range | Use |
|---|---|
| `.1` | Gateway |
| `.2–.9` | Reserved for network services |
| `.10–.99` | Fixed reservations, in blocks by device type |
| `.100–.249` | DHCP pool |
| `.250–.254` | Reserved |

Only devices that something refers to by IP get a fixed address: infrastructure, servers, and devices the home automation controls.

Some ranges are deliberately avoided:

- `10.0.0.0/16` and `192.168.0.0/16` clash with hotel, office and ISP networks.
- `172.16.0.0/12` is left to container networking.
- `100.64.0.0/10` belongs to Tailscale.

## 🧱 Firewall Policy

Zone-based firewall: every VLAN is a zone, and anything not listed is **blocked**. Blocks from untrusted zones are logged.

| From | To | Policy |
|---|---|---|
| TRUSTED | SERVERS, MEDIA, gateway | Allowed |
| SERVERS (home automation host) | MEDIA, IOT, CAMERAS | Allowed, to control devices and pull camera streams |
| MEDIA, FAMILY | SERVERS | Only the specific service ports they need |
| FAMILY | MEDIA | Casting only |
| IOT, CAMERAS | SERVERS | Time sync (NTP) only |
| IOT, CAMERAS | Internet | **Denied**, DNS included |
| TRUSTED, SERVERS, FAMILY, MEDIA, GUEST | Internet | Allowed (GUEST speed-capped per client) |
| *anything* | TRUSTED | **Denied**: nothing may start a connection to the owner's devices |
| FAMILY ↔ GUEST | — | **Denied** |
| Internet | *anything* | **Denied**: no port forwards |

Other settings:

- **Client isolation** on IOT, CAMERAS and GUEST: devices on those networks can't see each other.
- **Per-client speed cap** on GUEST, so visitors can't saturate the line.
- **mDNS proxy** only between TRUSTED, SERVERS, FAMILY and MEDIA, so casting works without exposing untrusted zones.
- **Intrusion prevention** in block mode on all internal networks.
- **IPv6** is disabled on untrusted and management networks. Elsewhere it's enabled only once the ISP provides it, with one `/64` per VLAN and the same zone rules.

## 📶 Wireless

| Network | Security | Bands |
|---|---|---|
| Owner (TRUSTED) | WPA3-SAE, PMF required | 2.4 / 5 / 6 GHz with band steering |
| Family | WPA2/WPA3 transition | 2.4 / 5 GHz with band steering |
| Guest | WPA2/WPA3 transition, client isolation, per-client speed cap | 2.4 / 5 GHz |
| Media | WPA2/WPA3 transition | 5 GHz |
| Devices (IOT + CAMERAS) | WPA2 with per-password VLANs (PPSK), MAC allow-list | 2.4 GHz |

- **Wi-Fi names are neutral.** They contain no names, addresses or hints about purpose. Public Wi-Fi databases map network names to physical locations, so they are never published.
- **Every network has its own long random password.** A leaked guest or device password unlocks nothing else.
- **Per-password VLANs** let the IOT and CAMERAS tiers share one network name, keeping each radio at four networks or fewer. PPSK only works with WPA2, so it is used only there.
- **Guests join by QR code**, which encodes only the guest key.

## 🏷️ Naming Conventions

Hostnames follow RFC 1123: `<type>-<qualifier>-<nn>`. The qualifier is the room for fixed devices and the model or owner for servers and portable devices. The fully qualified name is `<hostname>.s<site>.home.arpa`.

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `gw` | Gateway | `tv` | TV / streamer |
| `sw` | Switch | `spk` | Speaker |
| `ap` | Access point | `lgt` | Light |
| `srv` | Server | `plg` | Plug / switch |
| `nas` | Storage | `sns` | Sensor |
| `lt` | Laptop | `cam` | Camera |
| `ph` | Phone | `app` | Appliance |
| `tab` | Tablet | | |

Examples: `spk-lr-01` (living-room speaker), `srv-nas-01`. Firewall policies are named `<SOURCE>-to-<DEST>-<purpose>`, e.g. `MEDIA-to-SERVERS-tts`.

## 🏘️ Multiple Sites

Each site runs its own gateway with the identical template, its own home-automation instance, and records its cameras locally. That way a site keeps working when its internet link is down.

```mermaid
graph LR
    subgraph S1["Site 1 (primary)"]
        HA1[Home Automation] --> IOT1[IOT / CAMERAS]
    end
    subgraph S2["Site 2"]
        HA2[Home Automation] --> IOT2[IOT / CAMERAS]
    end
    HA1 -- "Tailscale, one direction, single port" --> HA2
```

- The primary site's dashboard controls both sites. The secondary site holds no credentials for the primary, and the tailnet policy allows connections in one direction only.
- IoT and camera traffic never crosses between sites.

## 🔒 What Stays Private

This page describes the design. Implementation details live in a private repository and are never published: Wi-Fi names, device inventory and models, MAC addresses, exact host addresses and port-level exceptions. None of the security here depends on keeping the design secret. It depends on default-deny rules and on having nothing reachable from the internet.
