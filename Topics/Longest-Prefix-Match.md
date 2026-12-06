# Longest Prefix Match - Core Concepts

How a router (or any PC) chooses between routes when more than one matches the destination. CCNA topic, but it bit me in the lab too.

## The rule

When a packet's destination matches multiple routes in the table, the most specific route wins. "Most specific" = the longest prefix (biggest number after the slash).

- /32 = one exact host
- /24 = 256 addresses
- /0  = everything (default route)

Analogy: "Ohio, this way" vs "123 Main St, this way." Both are true if you're going to 123 Main St, but the one that names your exact address is the one you follow.

## Order of operations

1. Find every route that matches the destination
2. Pick the longest prefix
3. Only if two routes have the same prefix length do AD and metric matter

Prefix length is checked first. A static or VPN /32 will beat a connected /24, even though connected routes have the best administrative distance (0). AD only breaks ties between routes for the exact same prefix.

## Example

Destination: 10.10.99.10

| Route           | Matches? | Prefix |        |
| --------------- | -------- | ------ | ------ |
| 0.0.0.0/0       | yes      | 0      |        |
| 10.10.99.0/24   | yes      | 24     |        |
| 10.10.99.10/32  | yes      | 32     | wins   |
| 10.10.10.0/24   | no       | -      |        |

## Why it matters on a PC

Your laptop has a routing table too. VPN and overlay clients (Tailscale, WireGuard, corporate VPNs) add routes to it. If one of them installs a more specific route for something on your local network, your PC sends that traffic into the tunnel instead of out the NIC, and it won't even ARP for the device sitting next to it.

Windows: `Find-NetRoute -RemoteIPAddress <ip>` shows which route it actually picks. `route print` shows the whole table.

## Learned in
- [2026-12-04 ESXi Unreachable After Hard Shutdown](../Sessions/2026-12-04%20ESXi%20Unreachable%20After%20Hard%20Shutdown.md)
