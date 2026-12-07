# MikroTik Firewall - Final Ruleset

This is the firewall on the CRS310 as it stands now (applied 2026-12-06 in Safe Mode, tested, everything works). It's the full config plus why every rule is there. If I ever wipe the switch, this note should be enough to put the firewall back.

The general "how do firewall rules work" stuff lives in [Firewall-Rules-Concepts](Firewall-Rules-Concepts.md). This note is just my actual rules.

## The network it protects

| VLAN | Subnet | What lives there |
|---|---|---|
| 10 | 10.10.10.0/24 | Servers. DC01 (10.10.10.10), docker01 (10.10.10.20, Pi-hole + Tailscale) |
| 20 | 10.10.20.0/24 | Clients. CLIENT01 |
| 30 | 10.10.30.0/24 | NAS. TrueNAS on the UGREEN (10.10.30.100) |
| 99 | 10.10.99.0/24 | Management. ESXi host (10.10.99.10), my laptop |

WAN is ether1, which goes up to the apartment router. Domain is landon.lab. The gateway for each VLAN is .1 on the switch (vlan10, vlan20, vlan99 interfaces etc).

## Input vs forward

Before reading the rules, the one thing to keep straight:

- **input** = traffic going TO the switch itself. WinBox, pinging a gateway, DHCP packets the relay has to pick up.
- **forward** = traffic going THROUGH the switch from one network to another. CLIENT01 talking to DC01, the NAS hitting the internet, etc.

A packet only ever lands in one of these, so the two lists don't affect each other. Input is the one that can lock me out of WinBox, which is why I applied this in Safe Mode (if the session drops, RouterOS rolls the changes back).

## The full config

```
/ip firewall filter
remove [find]

# ===== INPUT: traffic TO the router =====
add chain=input action=accept connection-state=established,related comment="IN: allow replies"
add chain=input action=drop connection-state=invalid comment="IN: drop invalid"
add chain=input action=accept src-address=10.10.99.0/24 in-interface=vlan99 comment="IN: mgmt full access"
add chain=input action=accept protocol=tcp src-address=10.10.10.20 dst-port=8291 comment="IN: Winbox via Tailscale (docker01)"
add chain=input action=accept protocol=udp in-interface=vlan20 dst-port=67 comment="IN: DHCP requests from clients"
add chain=input action=accept protocol=udp src-address=10.10.10.10 in-interface=vlan10 dst-port=67 comment="IN: DHCP replies from DC01"
add chain=input action=accept protocol=icmp src-address=10.10.0.0/16 comment="IN: ping gateways (LAN only)"
add chain=input action=accept protocol=udp src-address=10.10.10.10 dst-port=123 comment="IN: NTP from DC01"
add chain=input action=drop comment="IN: drop everything else"

# ===== FORWARD: traffic THROUGH the router =====
add chain=forward action=accept connection-state=established,related comment="FWD: allow replies"
add chain=forward action=drop connection-state=invalid comment="FWD: drop invalid"
add chain=forward action=accept protocol=tcp src-address=10.10.10.20 dst-address=10.10.99.10 dst-port=443,902 comment="FWD: Tailscale docker01 to ESXi"
add chain=forward action=drop dst-address=10.10.99.0/24 comment="FWD: protect mgmt"
add chain=forward action=accept src-address=10.10.99.0/24 comment="FWD: mgmt to all"
add chain=forward action=accept protocol=tcp src-address=10.10.20.0/24 dst-address=10.10.10.0/24 dst-port=53,88,135,389,445,464,636,3269,49152-65535 comment="FWD: clients to DC (TCP)"
add chain=forward action=accept protocol=udp src-address=10.10.20.0/24 dst-address=10.10.10.0/24 dst-port=53,88,123,389,464 comment="FWD: clients to DC (UDP)"
add chain=forward action=accept protocol=icmp src-address=10.10.10.0/24 comment="FWD: ICMP from servers"
add chain=forward action=accept protocol=icmp src-address=10.10.20.0/24 comment="FWD: ICMP from clients"
add chain=forward action=drop src-address=10.10.20.0/24 dst-address=10.10.10.0/24 log=yes log-prefix="DROP 20-10" comment="FWD: drop other 20 to 10"
add chain=forward action=accept protocol=tcp src-address=10.10.20.0/24 dst-address=10.10.30.0/24 dst-port=445 comment="FWD: clients to NAS SMB"
add chain=forward action=drop src-address=10.10.20.0/24 dst-address=10.10.30.0/24 comment="FWD: drop other 20 to 30"
add chain=forward action=accept protocol=tcp src-address=10.10.30.0/24 dst-address=10.10.10.0/24 dst-port=53,88,135,389,445,464,49152-65535 comment="FWD: NAS to DC (TCP)"
add chain=forward action=accept protocol=udp src-address=10.10.30.0/24 dst-address=10.10.10.0/24 dst-port=53,88,123,389,464 comment="FWD: NAS to DC (UDP)"
add chain=forward action=drop src-address=10.10.30.0/24 dst-address=10.10.10.0/24 comment="FWD: drop other 30 to 10"
add chain=forward action=accept protocol=tcp src-address=10.10.10.20 dst-address=10.10.30.100 dst-port=80,443 comment="FWD: Tailscale docker01 to TrueNAS UI"
add chain=forward action=drop src-address=10.10.10.0/24 dst-address=10.10.30.0/24 comment="FWD: drop other 10 to 30"
add chain=forward action=accept src-address=10.10.0.0/16 out-interface=ether1 comment="FWD: LAN to internet"
add chain=forward action=drop log=yes log-prefix="FWD DROP" comment="FWD: drop everything else"

/ip firewall nat
add chain=srcnat action=masquerade src-address=10.10.30.0/24 out-interface=ether1 comment="NAS to internet"
```

The NAT part only adds the VLAN 30 rule. The masquerade rules for 10, 20 and 99 were already there (full NAT table is further down).

## Why established/related and invalid go first

Both chains start the same way:

1. **Accept established/related.** If the firewall already approved the start of a conversation, every packet after that (including the replies) gets waved through without checking the rest of the list. Most packets on the network are replies or ongoing traffic, so this one rule handles the bulk of it. It's also why one-way rules work at all. I only write "clients can reach the DC on 88", I never have to write "the DC can answer the client".
2. **Drop invalid.** Invalid means connection tracking can't tie the packet to any real conversation. A random ACK for a session that never existed, junk from a scan, leftovers from a connection that already timed out. Nothing legit looks like that, so it gets dropped before it can match one of the broader accepts further down.

Order matters because first match wins. If invalid sat below "mgmt to all" or "LAN to internet", some junk packets would match those accepts first and get through.

## Input chain, rule by rule

| Rule | What it does | Why |
|---|---|---|
| allow replies | Lets back in replies to things the switch itself started | DNS lookups, NTP, update checks from the switch need their answers |
| drop invalid | See above | |
| mgmt full access | Anything from 10.10.99.0/24 that actually came in on vlan99 can talk to the switch | This is how my laptop gets into WinBox. The `in-interface=vlan99` part matters. Without it, a spoofed 10.10.99.x source coming in on another VLAN would match |
| WinBox via Tailscale | docker01 can reach TCP 8291 (WinBox) | When I'm remote, Tailscale on docker01 is the way in. Traffic from Tailscale gets NATed to docker01's own IP (10.10.10.20), so that's the source the switch sees. Only port 8291, nothing else |
| DHCP requests from clients | UDP 67 coming in on vlan20 | Clients broadcast DHCP Discover with no IP yet (source 0.0.0.0), so there's nothing to filter on except the interface. The relay on the switch has to receive these to forward them |
| DHCP replies from DC01 | UDP 67 from 10.10.10.10, coming in on vlan10 | DC01 answers the relay, not the client directly. The reply is addressed to the switch, so it's input traffic too |
| ping gateways (LAN only) | ICMP from 10.10.0.0/16 | I can ping 10.10.x.1 from inside the lab for troubleshooting. Nothing on the WAN side can ping the switch |
| NTP from DC01 | UDP 123 from 10.10.10.10 | DC01 syncs its clock from the switch, and the rest of the domain syncs from DC01. Added 2026-12-07, see [Time-Sync-NTP](Time-Sync-NTP.md). Has to sit above the drop-all |
| drop everything else | The floor | Anything not listed above can't touch the switch. That includes WinBox or SSH attempts from any VLAN other than 99, and everything from the WAN that wasn't a reply |

### DHCP relay flow (why there are two rules)

```
CLIENT01 (no IP) --broadcast UDP 67--> switch on vlan20        [IN: DHCP requests from clients]
switch relay     --unicast---------->  DC01 10.10.10.10
DC01             --unicast UDP 67--->  switch relay, arrives on vlan10  [IN: DHCP replies from DC01]
switch relay     ------------------->  CLIENT01 gets its lease
```

Both legs end at the switch, so both are input. The request is matched on the interface since there's no real source IP yet. The reply is matched on DC01's IP plus vlan10, so only the actual DHCP server can feed the relay.

> **Note to remember:** DHCP relay traffic is input, not forward. The client's broadcast never crosses VLANs. The switch receives it and makes a brand new unicast packet to DC01.

## Forward chain, rule by rule

### Management (VLAN 99)

```
accept  docker01 10.10.10.20 -> ESXi 10.10.99.10  TCP 443, 902
drop    anything             -> 10.10.99.0/24
accept  10.10.99.0/24        -> anything
```

- **Tailscale to ESXi.** When I'm remote I go through docker01, so docker01 is the only box that can start a connection to the ESXi host. 443 is the web UI, 902 is the console (VM remote console). It has to sit above the drop or it never gets hit.
- **Protect mgmt.** Nothing else can start a conversation into VLAN 99. This sits above all the ICMP rules too, so clients and servers can't even ping management.
- **Mgmt to all.** My laptop and the ESXi host can reach anything. Replies coming back into VLAN 99 get through on established/related, not on any allow, so the drop above doesn't break them.

This lines up with the Tailscale side. docker01 advertises 10.10.99.10/32 and 10.10.30.100/32 instead of the whole management and NAS subnets (plus 10.10.10.0/24 for the servers), so even over Tailscale I can only reach the ESXi host and the NAS, not everything else on those VLANs. The /32 routes and these firewall rules are two separate layers saying the same thing.

### Clients to servers (20 -> 10)

```
accept  TCP 53,88,135,389,445,464,636,3269,49152-65535
accept  UDP 53,88,123,389,464
drop    (logged "DROP 20-10")
```

These are the ports a domain-joined Windows machine actually needs from the DC:

- 53 DNS, so clients can find the DC (SRV records) and everything else
- 88 Kerberos, the actual login
- 123 NTP, Kerberos breaks if clocks drift
- 135 + 49152-65535 RPC. 135 is the endpoint mapper, it hands out a random high port, so the whole dynamic range has to be open
- 389 LDAP, 636 LDAPS, 3269 global catalog over SSL
- 445 SMB, Group Policy gets pulled from SYSVOL over this
- 464 Kerberos password change

Full breakdown is in [AD-Ports-and-Services](AD-Ports-and-Services.md). The drop is logged with its own prefix, so if a login or gpupdate breaks I can check the log and see exactly which port got blocked.

### ICMP

```
accept  ICMP from 10.10.10.0/24 -> anywhere
accept  ICMP from 10.10.20.0/24 -> anywhere
```

Servers and clients can ping across VLANs for troubleshooting. These sit below "protect mgmt", so VLAN 99 still isn't pingable from them. They also sit above the 20 -> 10 drop, otherwise the drop would catch pings first.

### Clients to NAS (20 -> 30)

```
accept  TCP 445
drop    everything else
```

Clients only need SMB to get to their mapped department drives. The NAS web UI, SSH and everything else are off limits from the client VLAN.

### NAS to DC (30 -> 10)

```
accept  TCP 53,88,135,389,445,464,49152-65535
accept  UDP 53,88,123,389,464
drop    everything else
```

TrueNAS is joined to landon.lab, so it needs pretty much the same ports as a client does. DNS to find the DC, Kerberos to authenticate, LDAP to look up users and groups for share permissions, RPC, NTP. It doesn't need 636/3269 so those are left out.

### Servers to NAS (10 -> 30)

```
accept  docker01 10.10.10.20 -> TrueNAS 10.10.30.100  TCP 80, 443
drop    everything else 10 -> 30
```

Same idea as ESXi. docker01 is the Tailscale entry point, so it gets the TrueNAS web UI and nothing more. DC01 doesn't need to start anything to the NAS. The NAS talks to the DC, and the DC's answers ride established/related.

### Internet and the final drop

```
accept  10.10.0.0/16 -> out ether1
drop    everything else (logged "FWD DROP")
```

- **LAN to internet.** Any lab subnet can go out ether1. It only matches when the packet is actually leaving through the WAN port, so this can't be used to hop between VLANs.
- **Final drop.** This is the big one. Before this rule existed, MikroTik's forward chain just accepted anything that didn't match a rule. So any VLAN pair I hadn't written rules for (like 10 -> 20, or 30 -> 20) was wide open. Now if I didn't allow it, it's dropped.

It logs with the prefix "FWD DROP", so if something new breaks I check **Log** and filter on that. The log line shows the source, destination and port, which tells me exactly what rule I forgot.

Things that hit the final drop on purpose right now:
- Servers to clients (10 -> 20). DC01 can't start anything toward CLIENT01. Clients pull policy, the DC never pushes.
- NAS to clients (30 -> 20)
- Anything coming in from the WAN that isn't a reply

## NAT

```
/ip firewall nat print
0    chain=srcnat action=masquerade src-address=10.10.10.0/24 out-interface=ether1
1    chain=srcnat action=masquerade src-address=10.10.20.0/24 out-interface=ether1
2  X chain=srcnat action=masquerade src-address=192.168.88.0/24 out-interface=ether1
3    chain=srcnat action=masquerade src-address=10.10.99.0/24 out-interface=ether1
4    chain=srcnat action=masquerade src-address=10.10.30.0/24 out-interface=ether1
```

Masquerade swaps the private 10.10.x.x source for ether1's address on the way out, so the apartment router (and the internet) can send replies back. Each subnet gets its own rule. Rule 2 is the old default 192.168.88.0/24 network from before management moved to VLAN 99. It's disabled and doesn't do anything.

The VLAN 30 rule is new. Before it, the NAS had no way out, so TrueNAS couldn't check for or download updates. The filter side was already covered by "LAN to internet", it just needed NAT.

> **Note to remember:** Filter rules decide IF a packet can go. NAT decides WHAT ADDRESS it leaves with. The NAS needed both, and only had one.

## What changed from the old ruleset

The old version worked, but had some gaps once I went through it line by line:

- **No invalid drops.** Added one to each chain, right under established/related.
- **DHCP input rules were wrong.** The "from clients" rule had src 10.10.10.10 on vlan20, which can never match (DC01 doesn't live on vlan20). The "replies from DC01" rule had src `!10.10.10.10`, meaning anything EXCEPT DC01, from any interface. DHCP only worked because that second rule was accidentally letting the client requests in. Rewrote both so each one matches what its name says.
- **Ping to the switch was open to everyone**, including the WAN side. Now it's 10.10.0.0/16 only.
- **No final forward drop.** Anything without a rule was accepted by default. Added "LAN to internet" first so internet still works, then the logged drop.
- **NAS had no internet.** Added the VLAN 30 masquerade.
- Cleaned up the comments so every rule starts with IN: or FWD: and says what it does.

## How to check it

I applied it in Safe Mode so a mistake on the input chain would roll back on its own, then made sure everything still worked. If I change anything later, this is the list to run through again:

- `gpupdate /force` on CLIENT01 and log in as a domain user (DNS, Kerberos, LDAP, SMB all in one go)
- Open a mapped department drive (20 -> 30 SMB)
- `ipconfig /release` then `/renew` on CLIENT01 (DHCP relay, both input rules)
- WinBox and the ESXi web UI from my laptop on VLAN 99
- Internet from each VLAN, including the NAS checking for updates
- Watch the packet counters and the "FWD DROP" log. Accepts should climb and drops should stay low. A drop counter that keeps climbing means something needed is missing.

See also:
- [Firewall-Rules-Concepts](Firewall-Rules-Concepts.md)
- [AD-Ports-and-Services](AD-Ports-and-Services.md)
- [Longest-Prefix-Match](Longest-Prefix-Match.md) (why the Tailscale /32s matter on the laptop side)
- [2026-11-08 Default-Deny Firewall and Share Flow](../Sessions/2026-11-08%20Default-Deny%20Firewall%20and%20Share%20Flow.md)
- [2026-11-12 Management Network Migration](../Sessions/2026-11-12%20Management%20Network%20Migration.md)
- [2026-07-15 DC Rename, DHCP and VLAN 20 Relay](../Sessions/2026-07-15%20DC%20Rename,%20DHCP%20and%20VLAN%2020%20Relay.md)
