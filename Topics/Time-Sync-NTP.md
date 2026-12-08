# Time Sync (NTP) in the Lab

How the clocks in the lab stay correct and why Active Directory cares so much. Written after the 2026-12-07 session where I found DC01 hadn't synced its clock since Nov 12.

## Why time matters at all

AD logins use **Kerberos**. When you log in, the DC hands you a ticket with a timestamp on it. If your clock and the DC's clock are more than **5 minutes** apart, Kerberos assumes the ticket could be a replay (someone reusing an old ticket) and refuses it.

So if the clocks drift far enough, people just can't log in, GPOs don't apply, shares don't open, and none of the errors say "your clock is wrong." That's why time sync is one of the AD ports on the firewall (UDP 123) even though it seems boring.

> **Note to remember:** the 5 minute rule is about **UTC**. Time zone is only how the time gets displayed. A PC set to the wrong time zone but the right UTC time is fine. A PC that's actually 10 minutes off is not.

## What NTP is

**NTP (Network Time Protocol)** is how a device asks another device "what time is it?" and corrects its own clock.

- Runs on **UDP 123**
- One side is the **client** (asks for time), the other is the **server** (gives time). A device can be both.
- **Stratum** = how many steps away from a real reference clock (atomic clock, GPS). Stratum 1 is right next to one. Every hop adds 1. Lower is closer to the source, but anything under 16 works fine for a lab.

On Windows the NTP piece is the **Windows Time service (w32time)**. If that service isn't running, nothing syncs, period.

## The chain in my lab

```
internet NTP (pool.ntp.org)
        |
   MikroTik CRS310  (NTP client to the internet + NTP server for the lab)
        |  UDP 123
      DC01  (PDC emulator, the domain's time boss)
        |
  domain machines (CLIENT01, docker01*, TrueNAS)
```

Think of it like a family where only one person checks the real clock, and everyone else sets their watch off that person.

- **MikroTik** gets time from the internet and hands it out to the LAN.
- **DC01** gets time from the MikroTik (10.10.10.1).
- **Domain-joined Windows machines** get time from the DC automatically. I don't configure anything on CLIENT01, it just follows the domain.

\*docker01 isn't domain joined so it does its own thing (Debian's own time sync). Worth checking later.

### Why DC01 is the one that matters

In a domain, Windows machines don't each pick a time server. They follow a hierarchy that ends at the DC holding the **PDC emulator** role. In my lab that's DC01 since it's the only DC. So DC01 is the **only** machine in the domain that needs to be pointed at an outside source. If DC01 is wrong, everyone is wrong together (which honestly still works for Kerberos, but it breaks anything that talks to the outside world, like certificates and logs).

### Why use the router instead of DC01 going straight to the internet

DC01 could just point at pool.ntp.org itself. I went through the router instead because:

- Only **one** device talks NTP to the internet.
- Only **one** firewall rule is needed (DC01 to the router).
- Every internal device can use the same source, so everything matches.

## What a broken clock looks like

From `w32tm /query /status` on DC01 before the fix:

```
Source: Local CMOS Clock
```

**Local CMOS Clock / Free-running System Clock** means "I'm not syncing with anyone, I'm just trusting my own hardware clock." Hardware clocks drift, so that's how DC01 ended up a couple minutes slow over a few weeks.

And `w32tm /query /peers` showed the MikroTik as **Pending**, meaning DC01 was asking but never got an answer.

## The firewall piece

This is what actually broke it. The MikroTik already had the NTP server turned on, but DC01's request to 10.10.10.1 on UDP 123 is **input** traffic (it's going TO the router, not through it). The input chain ends with "drop everything else", so it got dropped.

Fix was one input rule, placed **above** the drop-all:

```
/ip firewall filter
add chain=input action=accept protocol=udp src-address=10.10.10.10 dst-port=123 comment="IN: NTP from DC01"
```

Only DC01 is allowed, because it's the only thing that should be asking the router for time. Full ruleset is in [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md).

## Commands I actually use

| Command | What it tells me |
|---|---|
| `w32tm /query /status` | Where this machine gets time from, stratum, last good sync |
| `w32tm /query /peers` | Who it's trying to talk to and if that's working (Active vs Pending) |
| `w32tm /query /source` | Just the source, quick check |
| `w32tm /stripchart /computer:10.10.10.1 /samples:3 /dataonly` | Asks a server for the time and shows how far off I am. Doesn't change anything |
| `w32tm /resync /rediscover` | Sync now and look for the source again |
| `net start w32time` | Start the time service if it's stopped |

Pointing a machine at a specific source (I only do this on DC01, or a non-domain PC):

```
w32tm /config /manualpeerlist:"10.10.10.1" /syncfromflags:manual /reliable:yes /update
w32tm /resync /rediscover
```

- `manualpeerlist` = who to ask
- `syncfromflags:manual` = use that list, not the domain hierarchy
- `reliable:yes` = tell the domain "I'm a good time source" (only on the PDC emulator)
- `update` = apply it

> **Note to remember:** stripchart working does **not** mean the machine is syncing. Stripchart is just a one-off question. The service still has to be running and configured. That's exactly what happened on my laptop.

## Quick troubleshooting order

1. Is w32time running?
2. `/query /source` and `/query /status`. Is it on Local CMOS Clock?
3. `/query /peers`. Active or Pending?
4. Pending = can't reach the source. Try stripchart to it. If that times out, check the firewall for UDP 123 (input chain if the source is the router).
5. `/resync /rediscover` once it can reach the source.

## How I'd explain it in an interview

"Kerberos needs clocks within 5 minutes or logins fail, so time sync matters in any AD environment. In my lab the MikroTik pulls time from public NTP and serves it to the LAN. DC01 is the PDC emulator, so it's the only machine I point at the router, and every domain member syncs from DC01 automatically. When I set it up I found DC01 on the local CMOS clock with the router showing as Pending. The router's input chain was dropping UDP 123, so I added a rule allowing NTP from DC01 only, above the drop-all, and the peer went Active."

Learned in:
- [2026-12-07 Reverse DNS, Snapshots, NTP, NPM and Glance](../Sessions/2026-12-07%20Reverse%20DNS,%20Snapshots,%20NTP,%20NPM%20and%20Glance.md)

See also:
- [AD-Ports-and-Services](AD-Ports-and-Services.md)
- [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md)
- [Firewall-Rules-Concepts](Firewall-Rules-Concepts.md)
