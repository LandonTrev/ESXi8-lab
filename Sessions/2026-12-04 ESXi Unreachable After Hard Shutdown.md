## ESXi management unreachable after a hard shutdown (2026-12-04)

The whole lab went down hard (no clean shutdown). When everything came back up I couldn't get to the ESXi web UI at `https://10.10.99.10` from my laptop. This ended up having nothing to do with ESXi or the switch. It was my laptop sending the traffic somewhere else the entire time.

Quick refresher on the layout from the [2026-11-12 Management Network Migration](2026-11-12%20Management%20Network%20Migration.md):

```
ESXi vmk0 (vmnic3)  10.10.99.10  -> CRS310 ether2 (untagged, PVID 99)
Laptop              10.10.99.20  -> CRS310 ether4 (untagged, PVID 99)
Gateway (vlan99)    10.10.99.1
```

Same VLAN, same subnet. This should be plain layer 2. No routing, no firewall rules involved.

### Symptom
- Laptop -> `https://10.10.99.10` timed out
- Laptop -> `ping 10.10.99.10` failed

### What I checked first

**Can the switch reach ESXi?**

```
/ping 10.10.99.10
```

Replies. So ESXi was up, vmk0 had its IP, and the cable/port were fine. The switch could also reach the gateway 10.10.99.1, so VLAN 99 itself was working.

**Bridge > Hosts**

Right after boot, ESXi's MAC wasn't learned on ether2 yet. That looked like a lead, so I went to the host.

**DCUI > Restart Management Network**, then **DCUI > Test Management Network**

- Ping gateway 10.10.99.1 - OK
- Resolve hostname - FAILED

The hostname failure was a side quest. DC01 was still off (nothing autostarts yet, more on that below) so ESXi had no DNS server to ask. On top of that ESXi still had a leftover `.ftr` search suffix from my Frontier router. Not the cause of the outage, but it's going on the cleanup list.

After the restart, **Bridge > Hosts** showed ESXi's MAC on ether2, VID 99. So now the switch knew exactly where ESXi was, ESXi could reach its gateway, and the laptop still couldn't reach ESXi.

### The clue

Lets think... if the laptop and ESXi are on the same /24, the laptop should ARP for 10.10.99.10 directly. So I checked:

```
arp -a
```

No entry for 10.10.99.10. At all. The laptop wasn't failing to get an answer, it wasn't even asking the question. That means it didn't think 10.10.99.10 was on the local network.

So I asked Windows where it would send traffic for that IP:

```powershell
Find-NetRoute -RemoteIPAddress 10.10.99.10
```

The route it picked was a **10.10.99.10/32** out the **Tailscale** interface, next hop 100.100.100.100. Not Ethernet.

### Root cause

docker01 is my Tailscale subnet router, and it advertises a 10.10.99.10/32 route (on top of 10.10.99.0/24). My laptop has Tailscale installed and was accepting subnet routes, so that /32 got installed in the laptop's routing table.

docker01 was off because of the hard shutdown. So the laptop was faithfully sending everything for ESXi into a tunnel with nobody on the other end.

Why did the /32 win over my directly connected /24? Longest prefix match.

> **Longest prefix match, in plain English:** when a destination matches more than one route, the router (or PC) picks the one with the longest prefix, meaning the most specific one. A /32 describes exactly one address. A /24 describes 256 of them. Being more specific beats everything else, even a network you're physically plugged into.
>
> Analogy: one sign says "Ohio, this way" and another says "123 Main St, this way." If you're going to 123 Main St, you follow the one that names your exact address.

So for 10.10.99.10:

| Route            | Interface | Prefix length | Matches? |
| ---------------- | --------- | ------------- | -------- |
| 10.10.99.0/24    | Ethernet  | 24            | yes      |
| 10.10.99.10/32   | Tailscale | 32            | yes      |

Both match, the /32 is longer, Tailscale wins.

### Fix

Disconnected Tailscale on the laptop. The /32 route went away, the laptop ARPed for 10.10.99.10 like it should, and the web UI loaded.

### What this probably means about before

This makes me think my laptop was going through docker01 to reach ESXi the whole time since I set up the /32, not straight across VLAN 99:

```
laptop -> Tailscale -> docker01 (10.10.10.20) -> MikroTik -> ESXi
```

It "worked" because I have a firewall rule allowing docker01 to ESXi on 443/902, and docker01 SNATs the traffic so the switch only ever sees 10.10.10.20. I never noticed because it was never broken. It only showed up once docker01 wasn't there to carry it.

> **Note to remember:** if two devices on the same subnet can't talk, check `arp -a` before anything else. No ARP entry means the PC isn't even trying locally, so go look at the routing table. A VPN/overlay pushing routes is a big suspect.

### Lesson
Everything I checked on the switch and the host was healthy, and I spent most of my time there. The problem was on the client the whole time. Start with "where does the sender think this packet should go?" before blaming the destination. Also, a hard shutdown is a good test. It shows what in the lab depends on something else being up.

### Follow-ups
- [ ] Remove the redundant 10.10.99.10/32 advertisement on docker01 (the /24 already covers it)
- [ ] Stop accepting subnet routes on the laptop while I'm at home
- [ ] Turn on VM autostart in ESXi in order: DC01, then docker01, then TrueNAS
- [ ] Set ESXi's DNS to DC01 (10.10.10.10), give it a proper hostname, and get rid of the `.ftr` suffix

### See also
- [2026-11-12 Management Network Migration](2026-11-12%20Management%20Network%20Migration.md)
- [Longest-Prefix-Match](../Topics/Longest-Prefix-Match.md)
