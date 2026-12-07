## Reverse DNS, snapshots and NTP (2026-12-07)

## Goal

Small cleanup items before Nginx Proxy Manager: add reverse DNS zones on DC01, set up a snapshot schedule on TrueNAS, and (turned out) fix time sync.

## Reverse DNS

Every time I ran nslookup it started with this:

```
Default Server:  UnKnown
Address:  10.10.10.10
```

nslookup does a reverse lookup on its own DNS server first to get a name for it. There was no reverse zone, so it couldn't turn 10.10.10.10 back into a name and just said UnKnown. Not broken, just missing.

On DC01 in **DNS Manager > Reverse Lookup Zones > New Zone**, AD-integrated, one zone per subnet:

- 10.10.10.in-addr.arpa (servers)
- 10.10.20.in-addr.arpa (clients)
- 10.10.30.in-addr.arpa (NAS)
- 10.10.99.in-addr.arpa (management)

Then made the PTR records by opening each A record and ticking **Update associated pointer (PTR) record**:

| Name | IP |
|---|---|
| DC01 | 10.10.10.10 |
| docker01 | 10.10.10.20 |
| truenas | 10.10.30.100 |
| ESXi01 | 10.10.99.10 |

After that nslookup showed DC01.landon.lab as the default server.

> **Note to remember:** one reverse zone per subnet, not per server. The zone name is the network part written backwards.

My laptop (10.10.99.20) isn't domain joined so it doesn't get a PTR. That's fine.

While I was in there I looked at addressing. Servers and management are static starting at .10, and the client DHCP scope starts at .100. The NAS at 10.10.30.100 is the one thing that breaks that pattern, but it's static and sits alone on its own VLAN, so it isn't fighting with any client leases. Kept it.

## TrueNAS snapshots

Up to now there were no snapshots at all. In **Data Protection > Periodic Snapshot Tasks > Add**:

- Dataset: `labpool`
- Recursive: yes (covers departmentshare, Home and everything under it)
- Schedule: daily at midnight
- Keep for: 2 weeks

Took a manual snapshot to test, changed a file, then restored it from CLIENT01 with **right click > Properties > Previous Versions**. It worked. TrueNAS shows ZFS snapshots to Windows as Previous Versions, so users can get old copies back without me.

> **Note to remember:** a snapshot is not a backup. It lives on the same disks. If the pool dies, the snapshots die with it. A real backup follows 3-2-1 (3 copies, 2 kinds of media, 1 offsite).

## Time sync

This is where most of the night went. Full explainer is in [Time-Sync-NTP](../Topics/Time-Sync-NTP.md), this is just what happened.

### The laptop

Noticed my laptop clock was way off. Ran stripchart against time.windows.com:

```
w32tm /stripchart /computer:time.windows.com /samples:3 /dataonly
```

Offset was around +4321 seconds, so the laptop was about 72 minutes slow. Stripchart working means UDP 123 out to the internet was fine. But `w32tm /resync` said "no time data was available."

Lets think... if the network path works but the sync doesn't, it's the machine. The **Windows Time service wasn't running**. Started it, pointed it at a source:

```
net start w32time
w32tm /config /manualpeerlist:"time.windows.com" /syncfromflags:manual /update
```

Fixed the clock right away instead of waiting for it to slowly catch up:

```
Set-Date (Get-Date).AddSeconds(4321)
```

Peer showed Active after that.

### DC01

This one matters more because DC01 is the **PDC emulator**, the top of the time chain for the whole domain. Every domain machine syncs from it. If DC01 is off by more than 5 minutes from a client, Kerberos fails.

```
w32tm /query /status
```

- Last successful sync: Nov 12
- Source: **Local CMOS Clock** (free-running, not syncing with anything)
- About 137 seconds slow

```
w32tm /query /peers
```

Peer was 10.10.10.1 (the MikroTik) and the state was **Pending**. So DC01 was set up to use the router, it just never got an answer.

Checked the MikroTik. **System > NTP Client** was enabled with pool.ntp.org and showed synchronized. **System > NTP Server** was enabled too. So the router had the right time and was willing to share it.

Lets think... DC01 is sending UDP 123 to 10.10.10.1. That's traffic TO the router, so it's the **input** chain, not forward. My input chain ends with "IN: drop everything else" and there's nothing for NTP above it. There it is.

Added the rule in **IP > Firewall > Filter Rules**:

```
add chain=input action=accept protocol=udp src-address=10.10.10.10 dst-port=123 comment="IN: NTP from DC01"
```

Still Pending. The new rule had landed **below** the drop-all. WinBox had the list sorted descending so it looked like it was in the right spot when it wasn't. Dragged it above "IN: drop everything else", ran:

```
w32tm /resync /rediscover
```

Peer went **Active**, stratum 5. DC01 is synced again.

> **Note to remember:** rule order matters, first match wins. After adding a rule, check where it actually landed with the list sorted by #, not by whatever column it was last sorted on.

### Why the router and not straight to the internet

DC01 could point at pool.ntp.org directly. Going through the MikroTik means one device talks NTP to the internet, one tight firewall rule, and everything inside uses the same source:

```
internet NTP -> MikroTik -> DC01 -> domain machines
```

## What I learned

- nslookup "UnKnown" just means no PTR for the DNS server.
- Reverse zones are per subnet.
- Snapshots are great for "oops I deleted a file" but they aren't backups.
- Kerberos needs clocks within 5 minutes, measured in UTC. Time zone doesn't matter.
- stripchart working doesn't mean the service is syncing.
- Local CMOS Clock in `/query /status` = not syncing.
- Traffic to the router itself is input chain. Easy to forget when every other rule I write is forward.

## Follow-ups
- [ ] Set NTP on the ESXi host (point it at 10.10.10.1 or DC01)
- [ ] Check what docker01 uses for time
- [ ] Think about an actual backup target for TrueNAS (3-2-1)

### See also
- [Time-Sync-NTP](../Topics/Time-Sync-NTP.md)
- [MikroTik-Firewall-Ruleset](../Topics/MikroTik-Firewall-Ruleset.md)
- [AD-Ports-and-Services](../Topics/AD-Ports-and-Services.md)
