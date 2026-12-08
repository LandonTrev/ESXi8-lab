## Reverse DNS, snapshots, NTP, NPM and Glance (2026-12-07)

## Goal

Small cleanup items before Nginx Proxy Manager: add reverse DNS zones on DC01, set up a snapshot schedule on TrueNAS, and (turned out) fix time sync. Then in the evening, the last build item: Nginx Proxy Manager on docker01, plus a Glance dashboard behind it.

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

## Nginx Proxy Manager (evening)

Last thing on the build list. The idea is to type a name like `pihole.landon.lab` instead of remembering IPs and odd port numbers. Full explainers are in [Nginx-Proxy-Manager](../Topics/Nginx-Proxy-Manager.md) and [Docker-Basics](../Topics/Docker-Basics.md), this is just what happened.

### Port 80 was already taken

NPM needs ports 80 and 443 on docker01. First thing I checked was what was already using them:

```
docker ps
```

Pi-hole was holding host ports **80** and **443** for its web admin page (plus **53** TCP/UDP for DNS). Only one thing can listen on a host port at a time, so Pi-hole had to give up 80/443.

Lets think... Pi-hole doesn't need 80 and 443. Those are just for its web page. DNS on 53 is the part that actually matters, and that stays the same.

Pi-hole runs from a compose file on docker01. Changed the ports section from 80/443 to:

```yaml
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8080:80/tcp"
      - "8443:443/tcp"
```

`8080:80` means "host port 8080 goes to port 80 inside the container." Inside the container Pi-hole still thinks it's on port 80, it has no idea anything changed. Applied it:

```
docker compose up -d
```

Compose saw the file changed and recreated the container. Config survived because it lives in the `./etc-pihole` volume, not in the container. Pi-hole admin came up at `http://10.10.10.20:8080/admin` and DNS kept working.

> **Note to remember:** port mapping is `host:container`. Left side is what the network sees, right side is what the app inside thinks it's using. It works like port forwarding on a router, docker01 is the router and the containers sit on a private network behind it (172.17.x.x).

### Installing NPM

Made a folder for it and a compose file at `~/npm/compose.yaml`:

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    restart: unless-stopped
```

- 80 and 443 = the actual proxy, where browser traffic comes in
- 81 = NPM's own admin page
- `./data` keeps the proxy hosts and settings, `./letsencrypt` keeps certificates if I ever add them

```
cd ~/npm
docker compose up -d
```

Docker pulled the image from Docker Hub and started it. Admin page at `http://10.10.10.20:81`, set up my login.

For the pull to work docker01 has to reach the internet on 443 (that's the "LAN to internet" forward rule) and resolve `registry-1.docker.io`, which goes docker01 > DC01 > Pi-hole > internet. Didn't have to touch anything, it just worked, but it's good to know what it depends on.

### First proxy host: Pi-hole

DNS first. On DC01 in DNS Manager, added an A record in landon.lab:

- `pihole` -> `10.10.10.20`, ticked the PTR box

Same IP as docker01, which is the point. Every name that goes through NPM points at docker01.

Then in NPM, **Hosts > Proxy Hosts > Add Proxy Host**:

- Domain Names: `pihole.landon.lab`
- Scheme: `http`
- Forward Hostname / IP: `10.10.10.20`
- Forward Port: `8080`
- Block Common Exploits: on

`http://pihole.landon.lab/admin` loaded the Pi-hole page. No port typed. The browser used 80 on its own, NPM caught it, saw the name, and passed it to 8080.

### How does NPM know which site I want?

This was the part I had to think about. If ten names all point at 10.10.10.20 port 80, every request looks the same at Layer 3 and 4. Same IP, same port.

The difference is the **Host header**. When the browser asks for `pihole.landon.lab`, it puts that name inside the HTTP request itself. NPM reads it and matches it to a proxy host. So NPM is making its decision at **Layer 7**.

> **Note to remember:** a firewall or a port forward only sees IPs and ports (L3/L4). A reverse proxy reads the HTTP request (L7) and routes on the Host header. That's how one IP and one port can serve a bunch of different sites.

### What I didn't proxy (on purpose)

I started adding proxy hosts for TrueNAS and ESXi too, then took them back out.

- `esxi01.landon.lab` and `truenas.landon.lab` already resolve straight to the real devices. I already get a name, so NPM wouldn't add much.
- I don't want management access to depend on docker01. If docker01 is down, I still want to get into ESXi and TrueNAS. Same idea as giving ESXi management its own uplink.
- A DNS name points at one IP. If I repointed `truenas.landon.lab` at docker01 for the web UI, SMB would follow it to docker01 too and the mapped drives would break.

Also didn't add a firewall rule for VLAN 20 clients to reach the Pi-hole page. Clients already use Pi-hole for DNS, but indirectly through DC01. Only I need the admin page, so they don't get it. Least privilege.

### Where NPM is actually useful

- Hiding odd ports (8080, 81, whatever the next container wants)
- Any new services I add later on docker01
- One place to handle HTTPS certificates later instead of on every app

## Glance (later that night)

Glance was supposed to be optional, but NPM was up and it's small, so I added it. It's a dashboard page with a status check for each service. Notes on how it works are in [Glance-Dashboard](../Topics/Glance-Dashboard.md).

### Quick thing first: sudo

Every docker command needed `sudo` because my user isn't in the **docker** group. The docker socket only lets root and that group talk to dockerd. To fix it for good:

```
sudo usermod -aG docker $USER
```

then log out and back in. Until then, `sudo docker ...` works fine.

### Setting it up

Same pattern as NPM. Folder `~/glance`, compose file `~/glance/compose.yaml`:

```yaml
services:
  glance:
    image: glanceapp/glance
    container_name: glance
    ports:
      - "8081:8080"
    volumes:
      - ./config:/app/config
      - /var/run/docker.sock:/var/run/docker.sock:ro
    restart: unless-stopped
```

Glance listens on 8080 inside the container, but Pi-hole already owns host 8080. So host **8081** goes to container 8080. Same lesson as earlier, only one thing per host port, the container side doesn't care.

The docker.sock line came later (see the containers widget below).

```
cd ~/glance
sudo docker compose up -d
```

### Putting it behind NPM

Same steps as Pi-hole:

- DNS on DC01: A record `glance` -> `10.10.10.20` (PTR ticked)
- NPM proxy host: `glance.landon.lab` -> http `10.10.10.20:8081`

At first the name didn't work anywhere. I'd made the proxy host in NPM but forgot the **A record**. NPM never even saw the request because nothing could turn `glance.landon.lab` into an IP. Added the record and it loaded.

> **Note to remember:** DNS maps a name to an IP. The reverse proxy maps a name to a service and port. Both have to be set up. Technically NPM isn't even required here, `http://glance.landon.lab:8081` would work with just the A record. NPM is what lets me drop the port.

### Building the dashboard

The dashboard lives in `~/glance/config/glance.yml`. One page, **Lab**, two columns.

**Small column (left):**
- **Clock** (12 hour)
- **Bookmarks "Admin Links"**: ESXi, TrueNAS, Pi-hole, NPM (`http://10.10.10.20:81`), and this repo
- **Calendar**

**Full column (right):**
- **Monitor "Lab Services (checked from docker01)"**

| Site | URL | Notes |
|---|---|---|
| Pi-hole | http://pihole.landon.lab/admin | through NPM |
| TrueNAS | https://truenas.landon.lab | allow-insecure |
| ESXi | https://esxi01.landon.lab | allow-insecure |

- **Docker containers "Containers on docker01"**: shows every container and whether it's running

TrueNAS and ESXi use self-signed certificates, so the monitor fails on the cert unless I set `allow-insecure: true`. That only skips the cert check, the connection is still encrypted.

Theme, because the default looked pretty generic:

```yaml
theme:
  background-color: 220 20 12
  primary-color: 190 80 60
  contrast-multiplier: 1.2
```

Glance v0.8 also has a theme picker in the browser, handy for trying colors before putting them in the file.

I also tried RSS widgets for r/networking and r/homelab. The Reddit feeds kept failing, so I took them out.

### The containers widget and docker.sock

For Glance to list containers it has to ask **dockerd**, same as the docker command does. That means giving it the Docker socket:

```yaml
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

First try, the widget said:

```
dial unix /var/run/docker.sock: no such file or directory
```

Lets think... the line was in the compose file, so why can't it see the socket? Because I only edited the file. The running container was still the old one without that volume. Compose changes don't do anything until the container is recreated:

```
sudo docker compose up -d --force-recreate
```

After that the widget filled in.

> **Note to remember:** docker.sock **is** the Docker API. Anything that can talk to it can control Docker, and that's basically root on docker01. `:ro` helps a little, but it's still powerful. Only mount it into containers I trust.

### Cleaning up leftovers

The containers widget showed two stopped containers I didn't recognize, `modest_blackwell` and `youthful_ride`. Random names like that are what Docker gives a container when you don't name it, so these were leftovers from some old `docker run`. Removed them:

```
sudo docker rm modest_blackwell youthful_ride
```

`sudo docker image prune -a` also clears out images nothing is using anymore.

### Where do the checks come from?

Lets think... my browser just shows the page. The actual checks are made by the Glance container, so they come **from docker01 (10.10.10.20)**. That means they go through the MikroTik firewall like any other traffic from docker01.

- Pi-hole: docker01 to itself through NPM, never leaves the VM.
- TrueNAS: docker01 to 10.10.30.100 on 443. Already allowed by "FWD: Tailscale docker01 to TrueNAS UI".
- ESXi: docker01 to 10.10.99.10 on 443. Already allowed by "FWD: Tailscale docker01 to ESXi".

So no new rules. The rules I made for Tailscale happen to cover exactly what Glance needs. If I'd put Glance on some other server, ESXi and TrueNAS would show as down even though they're fine, because the firewall would drop the checks. That's why the widget title says "checked from docker01".

> **Note to remember:** a monitor is only as good as where it runs from. "Down" on the dashboard can mean the service is down, or that the monitor can't reach it.

### Glance from my phone (Tailscale split DNS)

Wanted to pull up the dashboard on my phone away from home. Tailscale already routes 10.10.10.0/24 through docker01, so `http://10.10.10.20:8081` worked right away. The name didn't, because my phone was asking its normal DNS, which has never heard of landon.lab.

Fix was **split DNS** in the Tailscale admin console, **DNS > Add nameserver > Custom**:

- Nameserver: `10.10.10.10` (DC01)
- Restrict to domain: `landon.lab`

Now when my phone is on Tailscale, only landon.lab lookups go to DC01 (over the subnet route), and everything else uses normal DNS. `http://glance.landon.lab` loads from my phone.

> **Note to remember:** troubleshoot in order. Try the **IP first**. If the IP doesn't work it's routing or firewall. If the IP works but the name doesn't, it's DNS.

### pihole.landon.lab gave a 502 Bad Gateway

At one point `http://pihole.landon.lab/admin` came back **502 Bad Gateway**.

Lets think... the 502 page came from NPM, so DNS worked and NPM was up. A 502 means the proxy got my request fine but couldn't get a good answer from the backend.

Checked the proxy host. Scheme was set to **https**, but Pi-hole on 8080 only speaks plain **http**. NPM was trying to do a TLS handshake with something that doesn't do TLS. Changed scheme back to **http**, saved, and it loaded.

> **Note to remember:** 502 = the proxy is fine, the backend isn't answering right. Check the proxy host's IP, port and scheme. Then try the backend directly (`http://10.10.10.20:8080/admin`). If that works, it's the proxy host settings.

## What I learned

- nslookup "UnKnown" just means no PTR for the DNS server.
- Reverse zones are per subnet.
- Snapshots are great for "oops I deleted a file" but they aren't backups.
- Kerberos needs clocks within 5 minutes, measured in UTC. Time zone doesn't matter.
- stripchart working doesn't mean the service is syncing.
- Local CMOS Clock in `/query /status` = not syncing.
- Traffic to the router itself is input chain. Easy to forget when every other rule I write is forward.
- Only one thing can own a host port. Docker port mapping is `host:container`, basically port forwarding.
- Volumes are why I can recreate a container without losing its config.
- A reverse proxy picks the site from the Host header (L7), not the IP or port.
- Not everything should go through the proxy. Management stays direct.
- Monitor checks come from the box running the monitor, so they hit the firewall from there.
- 502 Bad Gateway = proxy is fine, backend address/port/scheme is wrong or the backend is down.
- Editing compose does nothing until the container is recreated (`up -d --force-recreate`).
- docker.sock is the Docker API. Only give it to containers I trust.
- A proxy host without an A record goes nowhere. DNS = name to IP, proxy = name to service.
- Remote trouble: IP first (routing), then name (DNS). Split DNS sends only landon.lab to DC01.

## Follow-ups
- [ ] Set NTP on the ESXi host (point it at 10.10.10.1 or DC01)
- [ ] Check what docker01 uses for time
- [ ] Think about an actual backup target for TrueNAS (3-2-1)
- [ ] Add myself to the docker group on docker01 so I can drop sudo
- [ ] HTTPS on NPM some day (would need a cert the lab machines trust)

### See also
- [Time-Sync-NTP](../Topics/Time-Sync-NTP.md)
- [MikroTik-Firewall-Ruleset](../Topics/MikroTik-Firewall-Ruleset.md)
- [AD-Ports-and-Services](../Topics/AD-Ports-and-Services.md)
- [Nginx-Proxy-Manager](../Topics/Nginx-Proxy-Manager.md)
- [Docker-Basics](../Topics/Docker-Basics.md)
- [Glance-Dashboard](../Topics/Glance-Dashboard.md)
