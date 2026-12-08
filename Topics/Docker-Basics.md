# Docker Basics

The Docker stuff I actually need to explain how docker01 runs Pi-hole and Nginx Proxy Manager. Written after the 2026-12-07 session where I set up NPM and had to move Pi-hole's ports.

## The pieces

- **docker01**: the Debian VM on VLAN 10 (10.10.10.20). This is the **host**. Docker is installed on it.
- **Image**: the packaged app. Think of it like an installer. It doesn't run, it just sits there.
- **Container**: a running copy of an image. Like the installed program actually running.
- **Registry**: where images get downloaded from. Docker Hub is the default one.
- **dockerd (the daemon)**: the background service that actually does the work (pulls images, starts containers, sets up networking).
- **docker (the CLI)**: the command I type. It doesn't do anything on its own, it just sends requests to dockerd.

> **Note to remember:** image = installer, container = running install. I can delete a container and make a new one from the same image any time.

## Reading an image name

```
pihole/pihole:latest
jc21/nginx-proxy-manager:latest
```

It's `publisher/app:tag`.

- `pihole` / `jc21` = who publishes it on Docker Hub
- `pihole` / `nginx-proxy-manager` = the app
- `latest` = the version tag. `latest` just means whatever the newest one is.

## What happens on `docker compose up -d`

1. The `docker` command talks to **dockerd** over a local socket (`/var/run/docker.sock`). Nothing leaves the VM yet.
2. If the image isn't on docker01 already, dockerd **pulls** it from Docker Hub over **HTTPS (443)**.
3. dockerd creates the container, hooks up the ports and volumes, and starts it.

Step 2 is where the lab network comes in. For the pull to work:

- **DNS**: docker01 has to resolve `registry-1.docker.io`. That goes docker01 > DC01 > Pi-hole (DC01's forwarder) > internet.
- **Firewall**: docker01 has to get out to the internet on 443. That's the "LAN to internet" forward rule plus NAT on the MikroTik.

If either of those is broken, the pull fails even though Docker itself is fine.

## Port mapping

Containers sit on their own private network inside docker01 (the default bridge, 172.17.x.x). Nothing on my LAN can reach that network directly. To let traffic in, I map a host port to a container port:

```yaml
ports:
  - "8080:80"
```

This is **host:container**.

- **8080** = the port on docker01 that the network sees
- **80** = the port the app is listening on inside the container

So `10.10.10.20:8080` gets forwarded to port 80 in the Pi-hole container. It's the same idea as port forwarding / NAT on a home router. docker01 is acting as the router and the containers are the devices behind it.

> **Note to remember:** only **one** thing can own a host port. Pi-hole had 80 and 443, so NPM couldn't start until I moved Pi-hole to 8080 and 8443. The container side can stay the same, the app inside never knows.

### Why 80 and 443 are the ones everyone wants

Browsers assume the port. `http://` means 80 and `https://` means 443 unless you type something else. Whatever owns 80/443 on docker01 is what you get when you type a name with no port. That's why NPM gets them.

## Volumes

Containers are throwaway. If I recreate one (change a port, update the image), everything inside it is gone. Volumes fix that by keeping a folder on docker01 and mounting it inside the container:

```yaml
volumes:
  - ./etc-pihole:/etc/pihole
```

Also **host:container**. `./etc-pihole` on docker01 shows up as `/etc/pihole` inside the container. Pi-hole writes its settings there, so they're really on docker01's disk.

That's why changing Pi-hole's ports and recreating the container didn't wipe my blocklists or settings.

## Compose files

A compose file (`compose.yaml`) is the recipe for a container: which image, which ports, which volumes, restart policy, settings. Instead of one giant `docker run` command I don't remember, it's written down in a file.

My two:

| App | File | Ports (host:container) | Volumes |
|---|---|---|---|
| Pi-hole | Pi-hole's compose.yaml on docker01 | 53:53 tcp/udp, 8080:80, 8443:443 | ./etc-pihole:/etc/pihole |
| NPM | ~/npm/compose.yaml | 80:80, 443:443, 81:81 | ./data:/data, ./letsencrypt:/etc/letsencrypt |
| Glance | ~/glance/compose.yaml | 8081:8080 | ./config:/app/config, docker.sock (read-only) |

Other lines in the Pi-hole one:

- `TZ: America/New_York` = time zone for logs
- `FTLCONF_dns_listeningMode: ALL` = answer DNS from any network, not just the local one. Needed because DC01 is the one asking.
- `cap_add: SYS_NICE` = lets Pi-hole bump its own process priority
- `restart: unless-stopped` = start it again after a reboot or crash, unless I stopped it on purpose

## Why I need sudo

The docker command talks to dockerd through `/var/run/docker.sock`, and only root and the **docker** group can use that socket. My user isn't in the group yet, so every command needs `sudo`. Fix:

```
sudo usermod -aG docker $USER
```

Then log out and back in so the new group applies. Worth knowing that being in the docker group is basically root on that box, since you can start a container with the whole filesystem mounted. Same reason mounting `/var/run/docker.sock` into a container (like Glance) is a big deal.

## Commands I actually use

Changing a compose file doesn't touch the running container. `docker compose up -d` usually notices and recreates it, but if it doesn't, `docker compose up -d --force-recreate` makes it.

Containers with random names like `modest_blackwell` are ones started without a name (usually an old `docker run`). If they're stopped and I don't need them, `docker rm` them.

```
docker ps                  # what's running and what ports it has
docker ps -a               # include stopped containers
docker compose up -d       # create/update and start, in the background (run in the folder with compose.yaml)
docker compose down        # stop and remove the container (volumes stay)
docker compose pull        # grab a newer image, then up -d to use it
docker logs <name>         # see what a container is complaining about
docker rm <name>           # delete a stopped container
docker image prune -a      # delete images nothing is using
```

## How I'd explain it in an interview

"docker01 is a Debian VM that runs my containers. An image is the packaged app, a container is a running copy of it. I define each one in a compose file so the setup is written down. Containers live on a private bridge network inside the host, so I publish ports host:container, which works like port forwarding. Only one container can own a host port, which is why I moved Pi-hole's web page to 8080 when I added Nginx Proxy Manager. Volumes keep the config on the host so I can recreate a container without losing anything."

Learned in:
- [2026-12-07 Reverse DNS, Snapshots, NTP, NPM and Glance](../Sessions/2026-12-07%20Reverse%20DNS,%20Snapshots,%20NTP,%20NPM%20and%20Glance.md)

See also:
- [Nginx-Proxy-Manager](Nginx-Proxy-Manager.md)
- [Glance-Dashboard](Glance-Dashboard.md)
- [MikroTik-Firewall-Ruleset](MikroTik-Firewall-Ruleset.md)
