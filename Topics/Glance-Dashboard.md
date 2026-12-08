# Glance Dashboard

Glance is a self-hosted dashboard. In my lab it's one page that shows whether my main services are up. Set up on 2026-12-07 right after Nginx Proxy Manager.

## My setup

- Runs in Docker on **docker01 (10.10.10.20)**
- Compose file: `~/glance/compose.yaml`, image `glanceapp/glance`, container name `glance`
- Port: **8081:8080** (Glance uses 8080 inside, but Pi-hole already owns host 8080)
- Volumes:
  - `./config:/app/config` holds `glance.yml`, the file that defines the dashboard
  - `/var/run/docker.sock:/var/run/docker.sock:ro` lets the containers widget see Docker
- Reached at **http://glance.landon.lab** through NPM (A record `glance` -> 10.10.10.20, proxy host -> http 10.10.10.20:8081)

> **Note to remember:** after changing compose.yaml, run `docker compose up -d --force-recreate`. The running container doesn't pick up file changes on its own. That's why the containers widget first said "dial unix /var/run/docker.sock: no such file".

## The dashboard

One page called **Lab**, two columns.

**Small column:** clock (12 hour), bookmarks "Admin Links" (ESXi, TrueNAS, Pi-hole, NPM admin at `http://10.10.10.20:81`, this repo), calendar.

**Full column:**

Monitor **"Lab Services (checked from docker01)"**:

| Site | URL | Setting |
|---|---|---|
| Pi-hole | http://pihole.landon.lab/admin | |
| TrueNAS | https://truenas.landon.lab | allow-insecure |
| ESXi | https://esxi01.landon.lab | allow-insecure |

Docker containers **"Containers on docker01"**: every container on the host and whether it's running.

A monitor widget just sends a web request to each URL every so often and shows green if it gets an answer, red if it doesn't.

**allow-insecure** is there because TrueNAS and ESXi use **self-signed certificates**. Nothing trusts them, so the check would fail on the certificate even though the site is up. allow-insecure skips the certificate check only. The traffic is still encrypted.

**Theme** in glance.yml (HSL numbers, hue saturation lightness):

```yaml
theme:
  background-color: 220 20 12
  primary-color: 190 80 60
  contrast-multiplier: 1.2
```

Glance v0.8 has a theme picker in the browser to try colors first. RSS (r/networking, r/homelab) was tried and removed because the Reddit feeds kept failing.

## The docker socket

The containers widget works by asking **dockerd** what's running, the same way the `docker` command does. So Glance gets the socket mounted in.

`/var/run/docker.sock` **is** the Docker API. Whatever can talk to it can start, stop and create containers, including one with the host's whole disk mounted. So it's basically root on docker01. `:ro` makes the file read-only but doesn't make the API safe. Only give it to containers I trust.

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

So Glance didn't need any new firewall rules. That's why the widget title says "checked from docker01". If Glance ran on another server, those checks would hit "drop other 10 to 30" and "protect mgmt" and both would show **down** while being perfectly fine.

> **Note to remember:** a monitor only tells you what it can see from where it runs. Red can mean "service down" or "monitor can't reach it." Know which box the checks come from.

## Reaching it from my phone (Tailscale)

Tailscale on docker01 advertises 10.10.10.0/24, so my phone can reach `10.10.10.20` remotely. The name needs DNS though, and my phone's normal DNS doesn't know landon.lab. In the Tailscale admin console under **DNS** I added a custom nameserver **10.10.10.10** (DC01) **restricted to landon.lab**. That's **split DNS**: only landon.lab lookups go to DC01 over the tunnel, everything else uses normal DNS.

> **Note to remember:** if something doesn't load remotely, try the **IP first**. IP fails = routing/firewall. IP works but the name doesn't = DNS.

## Do I need NPM for this?

Not really. With just the A record, `http://glance.landon.lab:8081` works. NPM only removes the `:8081`. DNS turns a name into an IP, the reverse proxy turns a name into a service and port. When the name didn't work at all at first, it was because I'd made the proxy host but forgot the A record.

## Why it's useful

- One page to see if the core stuff is up before I start troubleshooting something else
- Quick sanity check after a reboot or power outage (like the Dec 4 one)
- Good thing to show when walking someone through the lab

## How I'd explain it in an interview

"I run Glance in Docker as a status dashboard for the lab. It checks Pi-hole, TrueNAS and ESXi over HTTP/HTTPS and lists the containers on the Docker host through a read-only Docker socket mount, which I treat as root-level access. The checks come from the Docker host, not my browser, so they're subject to my inter-VLAN firewall. The rules that let docker01 reach the TrueNAS and ESXi web UIs already covered it, so I didn't have to open anything new. TrueNAS and ESXi have self-signed certs, so the monitor skips cert validation for those two."

Learned in:
- [2026-12-07 Reverse DNS, Snapshots, NTP, NPM and Glance](../Sessions/2026-12-07%20Reverse%20DNS,%20Snapshots,%20NTP,%20NPM%20and%20Glance.md)

See also:
- [Nginx-Proxy-Manager](Nginx-Proxy-Manager.md)
- [Docker-Basics](Docker-Basics.md)
- [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md)
