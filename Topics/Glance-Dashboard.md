# Glance Dashboard

Glance is a self-hosted dashboard. In my lab it's one page that shows whether my main services are up. Set up on 2026-12-07 right after Nginx Proxy Manager.

## My setup

- Runs in Docker on **docker01 (10.10.10.20)**
- Compose file: `~/glance/compose.yaml`, image `glanceapp/glance`, container name `glance`
- Port: **8081:8080** (Glance uses 8080 inside, but Pi-hole already owns host 8080)
- Volume: `./config:/app/config`, which holds `glance.yml`, the file that defines the dashboard
- Reached at **http://glance.landon.lab** through NPM (A record `glance` -> 10.10.10.20, proxy host -> http 10.10.10.20:8081)

## The dashboard

One page called **Lab** with a **monitor** widget called **Lab Services**:

| Site | URL | Setting |
|---|---|---|
| Pi-hole | http://pihole.landon.lab/admin | |
| TrueNAS | https://truenas.landon.lab | allow-insecure |
| ESXi | https://esxi01.landon.lab | allow-insecure |

A monitor widget just sends a web request to each URL every so often and shows green if it gets an answer, red if it doesn't.

**allow-insecure** is there because TrueNAS and ESXi use **self-signed certificates**. Nothing trusts them, so the check would fail on the certificate even though the site is up. allow-insecure skips the certificate check only. The traffic is still encrypted.

## Where the checks come from (the important part)

My browser only loads the dashboard. The checks themselves are made by the **Glance container**, so the traffic comes **from docker01**.

```
Glance (docker01 10.10.10.20)
   |-- http  -> pihole.landon.lab (10.10.10.20, NPM) ......... stays on docker01
   |-- https -> truenas.landon.lab (10.10.30.100:443) ........ VLAN 10 -> 30, through the MikroTik
   |-- https -> esxi01.landon.lab (10.10.99.10:443) .......... VLAN 10 -> 99, through the MikroTik
```

Both cross-VLAN checks are already allowed by the rules I made for Tailscale:

- `FWD: Tailscale docker01 to TrueNAS UI` (10.10.10.20 -> 10.10.30.100, tcp 80,443)
- `FWD: Tailscale docker01 to ESXi` (10.10.10.20 -> 10.10.99.10, tcp 443,902)

So Glance didn't need any new firewall rules. If Glance ran on another server, those checks would hit "drop other 10 to 30" and "protect mgmt" and both would show **down** while being perfectly fine.

> **Note to remember:** a monitor only tells you what it can see from where it runs. Red can mean "service down" or "monitor can't reach it." Know which box the checks come from.

## Why it's useful

- One page to see if the core stuff is up before I start troubleshooting something else
- Quick sanity check after a reboot or power outage (like the Dec 4 one)
- Good thing to show when walking someone through the lab

The default look is pretty plain. Theming is possible in glance.yml but it's not a priority.

## How I'd explain it in an interview

"I run Glance in Docker as a status dashboard for the lab. It checks Pi-hole, TrueNAS and ESXi over HTTP/HTTPS. The checks come from the Docker host, not my browser, so they're subject to my inter-VLAN firewall. The rules that let docker01 reach the TrueNAS and ESXi web UIs already covered it, so I didn't have to open anything new. TrueNAS and ESXi have self-signed certs, so the monitor skips cert validation for those two."

Learned in:
- [2026-12-07 Reverse DNS, Snapshots, NTP, NPM and Glance](../Sessions/2026-12-07%20Reverse%20DNS,%20Snapshots,%20NTP,%20NPM%20and%20Glance.md)

See also:
- [Nginx-Proxy-Manager](Nginx-Proxy-Manager.md)
- [Docker-Basics](Docker-Basics.md)
- [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md)
