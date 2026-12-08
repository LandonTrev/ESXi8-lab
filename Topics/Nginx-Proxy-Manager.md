# Nginx Proxy Manager

What a reverse proxy is, how NPM is set up on docker01, and why only some things go through it. Written after the 2026-12-07 session where I set it up. Docker side is in [Docker-Basics](Docker-Basics.md).

## What a reverse proxy does

A **reverse proxy** sits in front of web apps. The browser talks to the proxy, and the proxy passes the request to the real app behind it.

Think of it like a front desk. Everyone walks in the same door and the front desk sends you to the right office based on who you asked for.

**Nginx Proxy Manager (NPM)** is nginx (a web server that's great at proxying) with a web page on top so I don't have to write nginx config files by hand.

## My setup

- Runs in Docker on **docker01 (10.10.10.20)**
- Compose file: `~/npm/compose.yaml`
- Image: `jc21/nginx-proxy-manager:latest`
- Ports:
  - **80** = HTTP traffic in
  - **443** = HTTPS traffic in (nothing uses it yet)
  - **81** = NPM's own admin page, `http://10.10.10.20:81`
- Volumes: `./data` (settings and proxy hosts), `./letsencrypt` (certificates)

### Proxy hosts

| Name | Points to | Notes |
|---|---|---|
| pihole.landon.lab | http://10.10.10.20:8080 | Block Common Exploits on |
| glance.landon.lab | http://10.10.10.20:8081 | [Glance-Dashboard](Glance-Dashboard.md) |

That's all of them, and that's on purpose (see below).

## The path of one request

What happens when I type `http://pihole.landon.lab/admin`:

1. **DNS**: my laptop asks DC01 for `pihole.landon.lab`. DC01 has an A record for it, answers **10.10.10.20**.
2. **Port**: it's `http://` with no port, so the browser uses **80**.
3. **Firewall**: laptop (VLAN 99) to docker01 (VLAN 10) gets routed by the MikroTik. Management is allowed to reach everything, so it goes through.
4. **NPM**: docker01 hands port 80 to the NPM container. NPM reads the **Host header**, sees `pihole.landon.lab`, and finds the matching proxy host.
5. **Backend**: NPM makes its own request to `10.10.10.20:8080`, which is Pi-hole's web page.
6. Pi-hole answers NPM, NPM answers my browser.

> **Note to remember:** the DNS record for a proxied name points at **NPM** (docker01), not at the app. That's what sends the traffic through the proxy.

## How NPM knows which site I want (Layer 7)

Every proxied name points at the same IP and the browser uses the same port. So at Layer 3 and 4 the requests are identical:

```
dst 10.10.10.20 : 80   (pihole.landon.lab)
dst 10.10.10.20 : 80   (some-other-app.landon.lab)
```

The difference is inside the HTTP request itself:

```
GET /admin HTTP/1.1
Host: pihole.landon.lab
```

The browser puts the name I typed in the **Host header**. NPM reads that and picks the proxy host. That's a **Layer 7** decision.

> **Note to remember:** a firewall rule or a port forward only looks at IPs and ports (L3/L4). A reverse proxy reads the application data (L7). That's how one IP and one port can serve a bunch of different sites.

## Why Pi-hole moved to 8080

Only one thing can own a host port. Pi-hole had 80 and 443 for its web page, and NPM needs them. Pi-hole only needs those for the admin page (DNS is on 53), so I moved them to `8080:80` and `8443:443`. Details in [Docker-Basics](Docker-Basics.md).

## What I didn't put behind NPM (and why)

**ESXi and TrueNAS.** I started adding them and took them back out.

- `esxi01.landon.lab` and `truenas.landon.lab` already resolve directly to the real devices. I already get a name, so NPM wouldn't add much.
- **Management shouldn't depend on docker01.** If docker01 is down or broken, I still need to get into ESXi to fix it. Same reason ESXi management has its own vSwitch and uplink.
- **One name, one IP.** If I pointed `truenas.landon.lab` at docker01 for the web page, SMB would follow the name to docker01 too. The mapped drives (H:, department shares) would break, because NPM doesn't do SMB.

**No firewall rule for clients.** VLAN 20 clients can't reach the Pi-hole page. They already use Pi-hole for DNS, but indirectly: client > DC01 > Pi-hole. They never talk to docker01 directly and they don't need the admin page. Only I do, from VLAN 99. Least privilege.

## Where NPM is worth it

- Hiding odd ports (8080, 81, whatever the next container uses)
- Future services on docker01 (Glance was the first one after Pi-hole)
- One place to do HTTPS certificates later instead of setting them up in every app

## Adding a new proxy host (checklist)

1. App is running and I know its IP and port (check `docker ps`)
2. A record on DC01: `name.landon.lab` -> `10.10.10.20` (tick PTR)
3. NPM: **Hosts > Proxy Hosts > Add Proxy Host**, domain name, scheme, IP, port, Block Common Exploits
4. Test `http://name.landon.lab`

If it doesn't load: `nslookup name.landon.lab` first (should be 10.10.10.20), then try the backend directly (`http://IP:port`). If the backend works but the name doesn't, it's the proxy host. If neither works, it's the app.

### 502 Bad Gateway

A 502 page from NPM means DNS worked and NPM is up, but NPM couldn't get a good answer from the backend. Check the proxy host's **IP, port and scheme**. I hit this with Pi-hole: the scheme was set to **https** but Pi-hole on 8080 only speaks **http**, so NPM was trying to start TLS with something that doesn't do TLS. Switched it to http and it worked.

## How I'd explain it in an interview

"I run Nginx Proxy Manager in Docker as a reverse proxy, so I can reach web apps by name instead of IP and port. The DNS record for each name points at the proxy, and the proxy uses the HTTP Host header to decide which backend to send it to. That's a Layer 7 decision, which is the big difference from a firewall or port forward that only sees Layer 3 and 4. I kept infrastructure management like ESXi and TrueNAS off the proxy on purpose, so I can still reach them if the Docker host goes down, and so SMB doesn't break by repointing a name."

Learned in:
- [2026-12-07 Reverse DNS, Snapshots, NTP, NPM and Glance](../Sessions/2026-12-07%20Reverse%20DNS,%20Snapshots,%20NTP,%20NPM%20and%20Glance.md)

See also:
- [Docker-Basics](Docker-Basics.md)
- [Glance-Dashboard](Glance-Dashboard.md)
- [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md)
- [AD-Ports-and-Services](AD-Ports-and-Services.md)
